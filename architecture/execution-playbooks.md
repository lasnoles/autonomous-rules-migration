# Execution Playbooks & the Post-Discovery Approach Gate (L2 bounded adaptivity)

The macro pipeline `INTAKE → HARVEST → ANALYZE → SEGMENT → DECOMPOSE → PLAN →
EXECUTE → INTEGRATE → COMPLETE` is fixed for safety/audit/resume. But a legacy rule
set is **heterogeneous**: one segment is 96 clean near-duplicate rules that collapse
to a table; another has a dozen unresolved write-conflicts on `discount` that demand
the legacy order be *pinned by observation* before any code is generated; a third is
a retired market full of dead rows. The right *execution method* genuinely differs
per unit/segment.

This document makes that adaptivity **first-class but bounded**: the planner *selects
and composes vetted playbooks* (it never invents control flow), and surfaces the
chosen approach for review **after DECOMPOSE/PLAN discovery, before GENERATE**.

This is "L2" — adapt the *plan*, not the control plane. It changes nothing in the
run/unit state machines, the gates, or the per-unit
`generate → validate → risk → shadow → cutover` core.

## 1. What a playbook is

A **playbook** is a named, pre-validated execution sub-workflow for a unit/segment,
composed of phases that are themselves existing gated steps (the unit-machine
transitions in `orchestration-state-machine.md` §2, plus replay/shadow phases from
`equivalence-and-replay.md`). The planner picks one per `DecompositionUnit`/segment;
EXECUTE runs the unit through its playbook's phases. Playbooks are recorded on the IR
(`decomposition-ir.md`: `DecompositionUnit.playbook` and the `approach` block §4b)
and are the *only* execution shapes allowed — a situation no playbook covers becomes
a `manual` path + a `Question`, never improvised control flow.

The `shadow-then-cutover` workflow **is** the default playbook — it is the seam's
three phases (`cutover-and-seams.md` §4) in IR form.

## 2. The catalog

| Playbook | Use when (the triggering discovery fact) | Phases (each = gated steps) | Gate |
|----------|-------------------------------------------|------------------------------|------|
| `shadow-then-cutover` *(default)* | normal segment/common unit; clean trace coverage; no unresolved conflict | generate → validate (golden-replay + differential) → risk → **shadow** → cutover → trailing-shadow | `auto` under ceiling; flag-flip rollback |
| `characterize-first` | unresolved `CONFLICTS_WITH` on a covered key, OR trace coverage < `minTraceCorpusPerSegment` (thin corpus) | **pin behavior first: golden-replay record + differential generation to capture the legacy order/branch** → then `shadow-then-cutover` | inherits inner gate |
| `dead-rule-prune` | a `DeadRule` with `verdict: drop` (convergent static + trace evidence) | record drop + evidence on the unit (no code) → human sign-off → exclude from generation | **always human** (`requireHumanFor: dead-rule-prune`) |
| `strategy-split` | a `Cluster` whose `extractAs = strategy` — segments diverge in **control flow**, not just constants | split cluster → generate a strategy interface + per-segment impls → `shadow-then-cutover` per impl | review (`requireHumanFor: segment-strategy`) |
| `table-collapse` | a `Cluster` whose `extractAs = decision-table` — members differ only by **constant values** | synthesize `DecisionTable` + one common Step → completeness check → `shadow-then-cutover` | `auto` under ceiling |
| `big-bang-segment` | a tiny, low-`trafficShare` segment where a long shadow window isn't worth it | generate → validate by **golden-replay over the full trace corpus** → cutover (skip the long shadow soak) | review; flag-flip rollback |

Playbooks **compose**: `characterize-first` is a *prefix* phase that runs before an
inner playbook (almost always `shadow-then-cutover`). `table-collapse` and
`strategy-split` are the two decomposition shapes of an inner generate phase.

## 3. Selection (the planner, from discovery facts)

After L0–L3 are written, the planner selects a playbook per unit/segment by querying
the rule graph — deterministic, evidence-based, never guessed:

```
for each DecompositionUnit / segment scope:
  if covered rule has CONFLICTS_WITH(resolution:"unresolved")    → characterize-first (+ inner)
  else if segment traceCorpus < minTraceCorpusPerSegment          → characterize-first (+ inner)
  else if unit is dead-rule-prune (DeadRule verdict == "drop")     → dead-rule-prune
  else if cluster.extractAs == "strategy"                          → strategy-split
  else if cluster.extractAs == "decision-table"                   → table-collapse
  else if segment tiny & low trafficShare (below soakWorthwhile)   → big-bang-segment
  else                                                             → shadow-then-cutover (default)
```

Thresholds (`minTraceCorpusPerSegment` from `gates.validation`, the
`soakWorthwhile` traffic floor, conflict density) live in run config and are
calibratable. The selection + its trigger + rationale are recorded on the IR
(`decomposition-ir.md` §4b `approach.selections[]`) and on the graph
(`DecompositionUnit.playbook`).

## 4. The approach block & the approach gate

PLAN emits — alongside the units — an **approach proposal** (`decomposition-ir.md`
§4b): which playbook governs which scope and *why* (the discovery fact that
triggered it).

```jsonc
{
  "status": "proposed",                // proposed | approved | redirected
  "selections": [
    { "scope": "*/COMMON", "playbook": "shadow-then-cutover", "trigger": "default",
      "rationale": "prove the shared core before any segment cuts over" },
    { "scope": "SG/CreditCardGold", "playbook": "table-collapse",
      "trigger": "cluster late-fee-calc extractAs=decision-table (members differ only by RATE)" },
    { "scope": "R_4xxx (discount cluster)", "playbook": "characterize-first",
      "trigger": "12 unresolved CONFLICTS_WITH on `discount`",
      "rationale": "pin legacy precedence via golden replay before generating" },
    { "scope": "ZZ/* (retired market)", "playbook": "dead-rule-prune",
      "trigger": "41 DeadRule verdict=drop, guard unsatisfiable for live catalog" },
    { "scope": "ID/CreditCardWorld", "playbook": "big-bang-segment",
      "trigger": "trafficShare 0.006 below soakWorthwhile; full trace corpus available" }
  ],
  "gate": { "policy": "review", "requireApproval": true, "approvedBy": null, "approvedAt": null }
}
```

Between PLAN and EXECUTE the orchestrator applies the **approach gate**
(`orchestration-state-machine.md` §1, `decomposition-ir.md` §5
`gates.approach.approachGate`):

```
gates.approach.approachGate:
  auto     → proceed with the selection (logged, not surfaced)
  review   → (default) if any NON-default playbook was selected, surface the
             proposal as a Question and WAIT for approval; all-default → proceed
  always   → always surface and wait, even for an all-default approach
```

When surfaced, it uses the existing question/wait machinery (`RAISES_QUESTION` /
`BLOCKS` from `edge-types.md`): the proposal appears in `STATUS.md` / `status.json`
and the OKF `decisions/` (and `questions/`) pages, EXECUTE waits, and you **approve
or redirect the method once** — before it spends tokens generating Java. Redirect →
`status: "redirected"` and the planner re-selects (e.g. "characterize this discount
cluster too, don't table-collapse it").

This is the concrete answer to "the real method depends on what the scan finds": you
see and approve the *method* the rule-set's shape implies — as one reviewable
decision — instead of it emerging unit-by-unit. `dead-rule-prune` and
`strategy-split` selections additionally carry their own per-unit human gate from
`gates.review.requireHumanFor`, so dropping a rule or shipping a strategy is never
silent even if the approach was auto-approved.

## 5. How a playbook maps onto EXECUTE

EXECUTE dispatches each unit through its `playbook`'s phases. Every phase is an
existing gated transition (`→ GENERATED`, `→ VALIDATED`, `→ RISK_SCORED`,
`→ SHADOWING`, `→ CUTOVER`) or a replay/characterization phase from
`equivalence-and-replay.md`. A playbook only *orders and bundles* them:

- `characterize-first` inserts a **golden-replay record + differential generation**
  phase *before* `→ GENERATED`, so the legacy order/branch is captured as the
  equivalence corpus the generated Java must match.
- `table-collapse` / `strategy-split` shape the `→ GENERATED` phase (emit a
  `DecisionTable` + one Step, vs. a strategy interface + impls).
- `big-bang-segment` proves parity at `→ VALIDATED` by full-corpus golden-replay and
  shortens the `SHADOWING` soak — it does **not** skip validation, only the long
  shadow window.

The risk gate, validation gate, the seam (`cutover-and-seams.md`), rollback, and
resume all behave exactly as before. A playbook cannot relax a gate; it can only
choose which vetted phases run and in what order.

## 6. Why this helps a heterogeneous rule set (and when it doesn't)

- **Right method per scope:** pin-conflicts-first instead of discovering them as a
  FAILED unit at validate time; collapse near-duplicates to a table instead of
  N hand-written steps; drop dead markets with evidence instead of porting them.
- **One approval point for "how":** review the approach after the rule set is
  decomposed, not as each segment unfolds.
- **Reusable, auditable patterns:** "we used `characterize-first` here because
  discovery found 12 unresolved `discount` conflicts" is recorded on the IR and the
  wiki, repeatable and reviewable.
- **Not worth it for a clean, well-traced rule set:** every unit is the default
  `shadow-then-cutover` (or a trivial `table-collapse`), the gate auto-approves under
  `review`, and nothing changes. The cost is borne only when the rule set's
  messiness warrants it.

## 7. Invariants (the "bounded" in bounded adaptivity)

- The planner selects **only from the catalog**; it never authors new control flow.
- A scope no playbook fits → `manual` + a `Question`, logged — never improvised.
- Every selection records its **trigger + rationale** on the IR and the wiki.
- The run/unit state machines, the gates, the seam, and the per-unit core are
  unchanged; a playbook only composes existing gated phases and never relaxes a gate.
- A `dead-rule-prune` or `strategy-split` always carries its `requireHumanFor` gate,
  regardless of the approach-gate policy.
- A run never enters GENERATE with an **unapproved** approach when
  `approachGate` requires approval.
