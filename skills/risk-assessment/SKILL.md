---
name: risk-assessment
description: >-
  Risk gate of the rules-migration autopilot (graph layer L5). For ONE
  already-validated DecompositionUnit, compute a calibrated risk score in [0,1]
  from explicit factors — blastRadius, parityConfidence, gapRisk, trafficShare,
  conflictDensity, llmGenerated — aggregate them with a documented weighting plus
  hard safety overrides, and apply the IR risk gate to decide auto | pause |
  block against `gates.risk` (autoApplyCeiling, blockAbove). Units whose `kind`
  is in `gates.review.requireHumanFor` are forced to PAUSE; open Gaps add
  gapRisk. Writes a RiskScore node (factors + decision + explanation) via SCORED,
  with RAISES_RISK edges from the Gaps that dominate. This is the gate between
  VALIDATED and SHADOWING — it must be conservative and every score must be
  explainable in plain language. Use when a unit reaches RISK_SCORED (build
  green, parity proven over the corpus) and the orchestrator needs a
  go/pause/stop decision before shadowing.
---

# Risk Assessment — Gate Between Parity and Shadow

You are the **gate before traffic sees the new engine**. A `DecompositionUnit`
reaches you only after `validation` (and `replay`'s golden-replay) has proven it
builds and matches the oracle key-by-key over a floor-meeting corpus. Your job is
*not* to re-prove parity — it is to decide **how dangerous it is to start
shadowing and then cut this segment over**, turn that into a single calibrated
number, map it to a decision through the IR gate, and leave behind an audit trail
a human can read.

You implement the `RISK_SCORED` state of the unit machine and you own graph layer
**L5 (Risk)**. Read these contracts before acting and treat them as
authoritative:

- `architecture/orchestration-state-machine.md` §2 — the `RISK_SCORED` state and
  the `→ SHADOWING` / `→ PAUSED` / `→ BLOCKED` gate you apply
- `architecture/decomposition-ir.md` §5 — `gates.risk` (`autoApplyCeiling`,
  `pauseAboveCeiling`, `blockAbove`) and `gates.review.requireHumanFor`
- `graph/node-types.md` (L5 `RiskScore`) and `graph/edge-types.md` (`SCORED`,
  `RAISES_RISK`)
- `architecture/equivalence-and-replay.md` — the parity verdict + reproducibility
  you consume as `parityConfidence`
- `architecture/open-question-resolution.md` — how open Gaps contribute `gapRisk`

**Bias:** you exist to prevent a bad auto-shadow/cutover. When evidence is thin
or conflicting, round **up**, not down. A false-positive PAUSE costs a human a
glance; a false-negative auto-advance risks a divergence reaching real traffic.
Prefer caution.

## When to use

- A unit has transitioned `VALIDATED → RISK_SCORED` and the orchestrator needs a
  go/pause/stop decision before it lands behind the seam at `shadow`.
- Re-scoring a unit after its inputs changed (new parity report, more traces, a
  resolved Gap, a re-plan) — the skill is idempotent and overwrites the prior L5.
- Explaining *why* a PAUSED or BLOCKED unit was held: read its `RiskScore` +
  `RAISES_RISK` edges.

Do **not** use this to gate analysis stages, to run shadow or flip the cutover
flag, or to prove parity — those are other skills' jobs. You consume the parity
verdict; you do not recompute it.

## Inputs / Outputs

**Inputs (one unit at a time):**

| Input | Source |
|-------|--------|
| The validated `DecompositionUnit` (L4) | graph — `kind`, `strategy`, `equivalence`, `covers[]`, `targetsSegment`, `COVERS`/`DEPENDS_ON` edges |
| The parity report (+ replay/shadow diff) | artifact store — build/parity verdict, coverage of the corpus, the reproducibility snapshot |
| The segment | graph (L2 `Segment`) — `trafficShare`, `ruleCountApplicable` |
| `CONFLICTS_WITH` findings over the covered rules | graph (L1) — for `conflictDensity` |
| Open Gaps on the unit / its dependencies | graph — via `RAISES_RISK` candidates, each Gap's `raisesRiskBy` |
| `gates.risk` + `gates.review.requireHumanFor` | Decomposition IR §5 |

**Outputs (graph layer L5):**

| Output | Shape |
|--------|-------|
| `RiskScore` node | `score` (0–1), `factors{blastRadius,parityConfidence,gapRisk,trafficShare,conflictDensity,llmGenerated}` each in [0,1], `decision` (auto\|pause\|block), `explanation` (plain-language, required) |
| `SCORED` edge | `DecompositionUnit → RiskScore` |
| `RAISES_RISK` edges | `Gap → DecompositionUnit` for each Gap contributing `gapRisk`, with the amount |
| `risk.json` artifact + a `RISK_SCORED` event | `artifacts/<DU>/risk.json` (state-machine §4) |

The orchestrator reads only `score` + `decision` to drive the transition; the
rest exists so a human (and the audit) can understand the call.

## The scoring model (concrete, calibratable)

**Five weighted factors** plus an **additive gap term** (`gapRisk`), each
**normalized to [0,1] where 1 = most risky**. The five are combined by a weighted
sum; `gapRisk` is then *added on top* (it represents extra risk from building on
unknown/placeholdered dependencies — an open `CALLS_EXTERNAL`, a `dynamic` guard —
so it raises an otherwise-confident score rather than diluting the others).
Finally a small set of **hard overrides** apply. The weights below are the
documented defaults; they live in run config and are **calibratable** — tune them
against post-cutover rollback data, but never silently.

### Factors

1. **blastRadius** — how much traffic/behavior a wrong cutover of this unit can
   break. Combine the segment's reach and the unit's footprint: a `*/COMMON` unit
   (every segment depends on it) is near-max; a single quiet segment module is
   low. Use the covered rule count and the number of segments that `DEPENDS_ON`
   the unit. Normalize on a log scale so a common-core unit ≈ 1.0 and a lone
   segment unit is small.

2. **parityConfidence** — *inverse* confidence that behavior is truly preserved.
   This is the factor your position gives you cheaply: you run **after**
   `validation`/`replay`, so consume their verdict directly.
   - Start from the parity verdict's confidence (a function of corpus coverage vs
     `minTraceCorpusPerSegment`, golden-replay match, and differential breadth).
   - Penalize weak proofs: a unit proven only at `equivalence.level: property`
     (no traces, no live oracle) caps confidence low; coverage near the floor caps
     it; golden-replay + differential over a rich corpus may reach ~0.95.
   - Normalize: `1 - parityConfidence`.

3. **gapRisk** *(additive, not weighted)* — extra risk from building on unknowns.
   Follow `RAISES_RISK` from the unit (and from any `Placeholder`/dependency it
   rests on) and sum each `Gap.raisesRiskBy`:
   `gapRisk = min(GAP_CAP, Σ Gap.raisesRiskBy)` with `GAP_CAP = 0.3`. A unit
   resting on an unresolved `CALLS_EXTERNAL` placeholder or a `dynamic` guard thus
   carries measurable risk even if its diff looks clean. Stored in `factors` for
   transparency; **added** to the weighted sum, not weighted.

4. **trafficShare** — the live exposure of the unit's segment. From the L2
   `Segment.trafficShare`. A high-traffic segment cut over wrongly affects more
   users, so it scores higher. (This mirrors the cutover order: ascending
   `trafficShare` first, so the riskiest segments go last.) For a `*/COMMON` unit,
   use the aggregate share of the segments it serves. Normalize directly to [0,1].

5. **conflictDensity** — how order-sensitive / write-conflict-laden the covered
   rules are. From the L1 `CONFLICTS_WITH`/`PRECEDES` findings over `covers[]`:
   the fraction of covered rules involved in a write-conflict, weighted up sharply
   for any **`resolution: unresolved`** conflict (which should have BLOCKED the
   unit upstream, but defensively dominates here). A dense, order-sensitive merge
   is fragile; normalize toward 1.0 as conflict involvement rises.

6. **llmGenerated** — was this unit's code produced by `llm-fallback` rather than
   a deterministic recipe? From the generation report's strategy rung.
   Deterministic recipe → 0.0; `llm-fallback` → high (LLM code is non-reproducible
   and only as trustworthy as the oracle proof behind it). A partially-LLM unit
   scores by the share of its Steps generated by fallback.

### Default weights (the five weighted factors)

```
w_blastRadius        = 0.25
w_parityConfidence   = 0.30
w_trafficShare       = 0.15
w_conflictDensity    = 0.15
w_llmGenerated       = 0.15
                       ----
                       1.00
```

`baseScore = Σ (w_i · factor_i)` over the five weighted factors → [0,1].
`preScore = min(1, baseScore + gapRisk)` — add the additive gap term.
(`gapRisk` is recorded in `factors{}` for transparency but is not in the weighted
sum; capping at `GAP_CAP = 0.3` keeps one noisy Gap from dominating.)

### Hard overrides (applied AFTER the weighted sum)

Overrides exist because some factor *combinations* are dangerous in ways a linear
sum understates. Each override **raises** the score (never lowers it) and must be
recorded in the explanation:

- **O1 — High traffic + shaky parity:** if `trafficShare ≥ 0.2` **and**
  `parityConfidence factor ≥ 0.3` (confidence < 0.7) → force
  `score = max(score, autoApplyCeiling + ε)` → **at least PAUSE**. A
  high-exposure segment we cannot strongly prove never auto-shadows toward
  cutover.
- **O2 — LLM-generated on a high-blast unit:** if `llmGenerated factor ≥ 0.7` and
  `blastRadius factor ≥ 0.7` and parity is not golden-replay-backed →
  `score = max(score, blockAbove)` → **BLOCK**. We do not auto-advance an
  unproven LLM-generated common-core unit; it needs a plan change.
- **O3 — Unresolved conflict leaked through:** if any covered rule has a
  `CONFLICTS_WITH` with `resolution: unresolved` → BLOCK (it should have blocked
  upstream; defensively force it here — `determinism-and-conflict.md` must pin the
  order first).
- **O4 — Parity unknown:** if the report could not prove parity
  (`parityVerdict != parity` — should not reach you, but defensively) → BLOCK.

After overrides, `score` is final. Round to 2 decimals for storage.

## Decision mapping (exactly the state-machine gate)

Apply the IR `gates.risk` thresholds, then the `requireHumanFor` override:

```
risk ≤ autoApplyCeiling                         → decision = auto   → SHADOWING
autoApplyCeiling < risk < blockAbove            → decision = pause  → PAUSED
risk ≥ blockAbove                               → decision = block  → BLOCKED
unit.kind ∈ gates.review.requireHumanFor        → decision = pause  → PAUSED  (override; never below PAUSE)
```

With the example IR gates (`autoApplyCeiling 0.4`, `blockAbove 0.8`,
`requireHumanFor [dead-rule-prune, segment-strategy, llm-fallback-generated]`):

- `score ≤ 0.4` → **auto** → the unit lands behind the seam at `shadow`
- `0.4 < score < 0.8` → **pause / PAUSED**
- `score ≥ 0.8` → **block / BLOCKED**
- `kind` is `dead-rule-prune` or `segment-strategy`, or the unit was
  `llm-fallback`-generated → **at least pause**, even if `score ≤ 0.4`. (It can
  still escalate to BLOCK if `score ≥ blockAbove`.)

`decision` and `score` MUST be mutually consistent: the orchestrator re-derives
the transition from the gate math, so a `decision` that contradicts the
thresholds is an invariant violation (see Quality).

## Procedure

1. **Load the unit + reports.** Read the `DecompositionUnit`, its parity report,
   and the replay/shadow diff if present. Confirm status is `VALIDATED` (if not,
   refuse — you are not the validator). Resolve `gates.risk` and
   `gates.review.requireHumanFor` from the IR.

2. **Gather factor inputs from the graph & reports** (reuse canonical facts — do
   not re-parse rule JS):
   - **blastRadius:** covered rule count + segments that `DEPENDS_ON` the unit;
     `*/COMMON` ≈ max. Normalize (log scale).
   - **parityConfidence:** the parity verdict's confidence (corpus coverage vs
     floor, golden-replay match, differential breadth); apply the level penalties
     → `1 - parityConfidence`.
   - **gapRisk:** follow `RAISES_RISK` (unit + depended-on placeholders) →
     `min(0.3, Σ Gap.raisesRiskBy)`.
   - **trafficShare:** L2 `Segment.trafficShare` (aggregate for `*/COMMON`).
   - **conflictDensity:** fraction of `covers[]` in a `CONFLICTS_WITH`, weighted up
     for any `unresolved`.
   - **llmGenerated:** the generation report's strategy rung / share of Steps from
     `llm-fallback`.

3. **Combine.** `baseScore = Σ w_i·factor_i` over the five weighted factors;
   `preScore = min(1, baseScore + gapRisk)`. Record each factor value and its
   contribution (weighted, or additive for `gapRisk`).

4. **Apply hard overrides** O1–O4 in order on `preScore`; record any that fired.
   Result = final `score`.

5. **Identify the dominant factor(s).** Rank factors by weighted contribution
   (`w_i·factor_i`); the dominant set is the top contributors plus any factor that
   triggered an override. These anchor the explanation and the `RAISES_RISK`
   edges (for the gap-driven part).

6. **Apply the gate** → `decision` (auto|pause|block), including the
   `requireHumanFor` override. Verify `decision` matches the threshold math.

7. **Write L5 + explanation.**
   - Create the `RiskScore` node: `score`, full `factors{}`, `decision`,
     `explanation`.
   - Create `SCORED`: `DecompositionUnit → RiskScore`.
   - For each Gap contributing `gapRisk`, create/confirm `RAISES_RISK`:
     `Gap → DecompositionUnit` with the amount.
   - Write the **explanation** in plain language: what the score is, which factors
     drove it, which overrides fired, and what a human must check if PAUSED/
     BLOCKED. This field is **required** — never empty.
   - Emit `risk.json` + the `RISK_SCORED` event with `result.risk`.

## Explainability (non-negotiable)

A human reviewing a PAUSED or BLOCKED unit must understand *why* from the graph
alone. Therefore:

- Every `RiskScore` MUST carry a non-empty `explanation` naming the dominant
  factors in plain English (not just numbers).
- Every Gap that raised the score MUST have a `RAISES_RISK` edge to the unit with
  its amount — so "why is this risky?" resolves to "because it rests on *this*
  unresolved external-call placeholder", not to an opaque 0.62.
- Every fired override MUST be stated in the explanation ("forced to PAUSE: a
  high-traffic segment whose parity we could not strongly prove").

If you cannot explain a score, you do not get to emit it.

## Worked example

DU-021 "Late-fee calculation — common algorithm + rate table"
(`kind: decision-table`, `strategy.preferred: recipe`), gates
`autoApplyCeiling 0.4 / blockAbove 0.8`.

| Factor | Raw evidence | Normalized | × weight |
|--------|--------------|-----------:|---------:|
| blastRadius | common-core late-fee step, 9 rules, serves many segments | 0.55 | 0.25 → 0.138 |
| parityConfidence | golden-replay 1840 traces + 260 differential, 0 diverged, coverage 97% → conf 0.92 → `1-0.92` | 0.08 | 0.30 → 0.024 |
| trafficShare | first cutover is SG/CreditCardGold at 0.04 | 0.04 | 0.15 → 0.006 |
| conflictDensity | no `CONFLICTS_WITH` among the 9 rules | 0.00 | 0.15 → 0.000 |
| llmGenerated | deterministic `cluster-to-decision-table` recipe | 0.00 | 0.15 → 0.000 |
| gapRisk *(additive)* | one open Gap on `customer.tier` source, `raisesRiskBy 0.10` | 0.10 | + 0.100 |

`baseScore = 0.138 + 0.024 + 0.006 + 0 + 0 = 0.168`;
`preScore = 0.168 + gapRisk(0.10) = 0.27`.

Overrides: O1 no (traffic 0.04). O2 no (not llm). O3 no. O4 no. Final
`score = 0.27`.

Gate: `0.27 ≤ autoApplyCeiling(0.4)` → **auto** → the unit lands behind the seam
at `shadow`. `kind: decision-table` is not in `requireHumanFor`, so no override.
Dominant factor: **blastRadius** (0.138), then the additive **gapRisk** (0.10) on
`customer.tier`.

Explanation: *"Low risk (0.27, auto → shadow). A deterministic
cluster-to-decision-table recipe with clean golden-replay parity (0.92, 97%
coverage, zero divergence) on a quiet first-cutover segment (4% traffic). It is a
common-core unit so blast radius is moderate, and one open Gap on the source of
`customer.tier` adds 0.10. No overrides fired. Proceeds to shadow; would PAUSE on
re-score if the Gap deepened or traffic share rose."*

Contrast — **DU-058** (a `segment-strategy` produced by `llm-fallback` for a
divergent high-traffic segment): `llmGenerated` 0.9 and `blastRadius` low, but
`kind ∈ requireHumanFor` forces **PAUSE** regardless of score; and if it also
served a `trafficShare ≥ 0.2` segment with parity confidence < 0.7, **O1** would
push it to PAUSE on the number alone.

## Quality / invariants

- **No orphan RiskScore.** Every `RiskScore` is reachable via exactly one `SCORED`
  edge from its unit; gap-driven risk is backed by `RAISES_RISK` edges.
- **Decision matches the gate math.** `decision` is recomputed from `score`,
  `gates.risk`, and `requireHumanFor` — a stored `decision` inconsistent with the
  thresholds is a hard failure.
- **Explanation required & factor-grounded.** Non-empty, names the dominant
  factors and any overrides; consistent with the `RAISES_RISK` edges.
- **Factors and score in [0,1];** each `factor_i` and final `score` clamped.
- **Conservative on uncertainty.** Missing/ambiguous evidence rounds risk **up**;
  unknown parity → BLOCK; an unresolved conflict → BLOCK. Never down-rank risk to
  clear the gate.
- **requireHumanFor is a floor, not a ceiling.** A `dead-rule-prune`,
  `segment-strategy`, or `llm-fallback`-generated unit is **at least** PAUSE — it
  can still escalate to BLOCK.
- **Idempotent.** Re-scoring replaces the prior L5 for the unit (no duplicate
  RiskScore nodes); same inputs → same score.
- **Read-only on source & on L0–L4.** This skill only writes L5; it never edits
  code, the generated Java, the parity verdict, or upstream layers.

## Definition of done

The validated `DecompositionUnit` has a single `RiskScore` (L5) with all six
factors (`blastRadius`, `parityConfidence`, `gapRisk`, `trafficShare`,
`conflictDensity`, `llmGenerated`), a final `score`, and a `decision` that provably
matches the IR gate (including the `requireHumanFor` floor for `dead-rule-prune` /
`segment-strategy` / `llm-fallback`-generated units); a `SCORED` edge and
`RAISES_RISK` edges from the Gaps that raised it; a required, plain-language
explanation that names the drivers and any fired overrides; and a persisted
`risk.json` artifact + a `RISK_SCORED` event carrying `result.risk`. The
orchestrator can now transition the unit to `SHADOWING`, `PAUSED`, or `BLOCKED`
with a fully auditable rationale.
