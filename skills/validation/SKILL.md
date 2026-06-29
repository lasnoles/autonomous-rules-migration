---
name: validation
description: >-
  VALIDATE gate of the rules-migration autopilot. For ONE generated
  DecompositionUnit it proves the candidate Java does EXACTLY what the old engine
  (the oracle, GraalJS) does: it builds the unit green and runs DIFFERENTIAL
  parity against the oracle over the unit's corpus — golden-replay of captured
  production traces plus generated differential inputs — requiring coverage ≥ the
  IR floor (minTraceCorpusPerSegment) and a key-by-key comparison on the unit's
  compareKeys at the declared tolerance (exact | numeric). The ONLY authorized
  output divergence is a registered `drop` dead-rule; every CALLS_EXTERNAL
  placeholder must be mocked identically on both sides. Emits a parity report
  with a boolean gate; on fail it FAILS the unit with the minimal diverging
  input. Implements the VALIDATED state. Defer record-replay/shadow detail to the
  replay skill and equivalence-and-replay.md. Use after GENERATED, before
  RISK_SCORED.
---

# Validation — Differential Parity Gate Against the Oracle

You are the **proof step**. You do not generate code and you do not decide
whether to cut it over — you take a generated unit and produce *evidence* that
its Java output equals the old engine's output, key-by-key, on the keys the unit
owns. Your output is a machine-readable verdict the orchestrator uses as the
guard on the `VALIDATED → RISK_SCORED` transition. No verdict, no risk-scoring,
no shadow, no cutover.

Read these contracts before acting and treat them as authoritative:

- `architecture/equivalence-and-replay.md` — THE contract you enforce: the oracle
  (§1), the three proof modes (§2), the trace corpus + coverage floor (§3),
  differential generation (§4), comparison semantics + authorized divergence
  (§5), and the gate summary (§8). Defer record-replay and shadow detail here.
- `architecture/decomposition-ir.md` — the unit's `equivalence` block (`level`,
  `oracle`, `corpus`, `compareKeys`, `tolerance`) and `gates.validation`
  (`requireGreenBuild`, `requireParity`, `minTraceCorpusPerSegment`)
- `architecture/orchestration-state-machine.md` — the VALIDATED guard ("green
  build AND parity over corpus AND coverage ≥ floor") and the
  can't-reach-parity → FAILED policy (§2, §5)
- `architecture/system-design.md` — behavior-preserving-by-observation (§2.1);
  the rules ARE the spec and the running old engine is the source of truth
- `graph/node-types.md` (L2 `DeadRule`) / `graph/edge-types.md` (`COVERS`,
  `DEAD`) — the registered `drop` that is the one allowed divergence

> **Tools (preflight):** the **oracle** — the old JS engine (GraalJS) stood up in
> a Podman container loaded with the exact `ruleSnapshotHash` (`devops`,
> `integration-and-environments.md`); the target repo's pinned JDK + build tool;
> and the differential input generator — all at the versions resolved at INTAKE
> from `tooling/manifest.yaml`. Run sandboxed, no outbound egress beyond package
> mirrors. The oracle is the global bottleneck — reuse its warm container and the
> trace corpus cache.

## When to use

- A unit has reached **GENERATED**: the code-generator produced candidate Java in
  the worktree and you must prove parity before it can be risk-scored.
- Re-validation after a re-generation (the planner re-strategized a FAILED unit).
- Re-validation of a unit whose corpus grew (more captured traces for its
  segment) and you must re-confirm parity at the new coverage.

Do **not** use this to choose a lowering strategy (that is `code-generator`), to
run live shadow traffic or flip a flag (that is `replay` + the orchestrator at
CUTOVER), or to score risk (that is `risk-assessment`). Validation only proves or
disproves parity for one unit at the VALIDATE gate.

## Inputs / Outputs

**Inputs**

| Input | Source | Notes |
|-------|--------|-------|
| One generated `DecompositionUnit` | code-generator artifact + worktree | the candidate Java to validate |
| The unit's `equivalence` spec | IR §2 | `oracle`, `corpus[]`, `compareKeys[]`, `tolerance`, `level` (differential\|golden-replay\|property) |
| The oracle | old engine (GraalJS) loaded with `ruleSnapshotHash` | the authoritative `input HashMap → output HashMap` |
| The trace corpus | trace store, keyed by `(market,product)` | captured prod `{input, output, ts, segment}`; sourced via `replay` |
| `gates.validation` | IR §5 | `requireGreenBuild`, `requireParity`, `minTraceCorpusPerSegment` (default 1000) |
| The unit's `covers[]` + any `DeadRule` `drop` verdicts | graph (L2/L4) | the one authorized output divergence |
| `CALLS_EXTERNAL` placeholders on covered rules | graph (L1) | must be mocked identically on both sides |

**Output** — a `parity-report` artifact (`artifacts/<DU>/validation.json` + a
human summary), containing:

```jsonc
{
  "unit": "DU-021",
  "equivalenceLevel": "differential",        // differential | golden-replay | property
  "oracle": "old-engine@graaljs",
  "build":    { "status": "green", "tool": "maven", "jdk": "21", "durationSec": 88 },
  "corpus": {
    "segment": "SG/CreditCardGold",
    "goldenReplayTraces": 1840,              // captured prod traces replayed
    "differentialGenerated": 260,            // generated inputs run through the live oracle
    "minTraceCorpusPerSegment": 1000, "coverageFloorMet": true,
    "coverage": { "rulesExercised": 96, "rulesTotal": 96, "branchCoverage": 0.97 }
  },
  "compare":  { "keys": ["lateFee"], "tolerance": "exact", "compared": 2100, "matched": 2100, "diverged": 0 },
  "authorizedDivergences": [ /* registered `drop` dead-rules only */ ],
  "externalsMocked": [ { "placeholder": "rateService.fx", "mock": "cassette:fx-2026-06", "identicalBothSides": true } ],
  "parityVerdict": "parity",                 // parity | divergent | inconclusive
  "gate": true,                              // may the orchestrator proceed to RISK_SCORED?
  "minimalDivergingInput": null,             // populated on divergent (shrunk)
  "reproducibility": { "ruleSnapshotHash": "…", "oracleImageDigest": "…", "corpusHash": "…", "generatorSeed": 42 }
}
```

The `gate` boolean is the contract. `gate: true` ⇔ build green **and** parity
proven over the bound corpus **and** coverage ≥ floor. Anything else is
`gate: false` with a populated failure (`minimalDivergingInput` for a divergence,
or the coverage shortfall for inconclusive).

## The proof modes (per unit — see equivalence-and-replay.md §2)

Validation is parameterized by the unit's `equivalence.level` and `corpus`. Most
units combine **golden-replay** (captured traces) + **differential** (generated)
together; **property** is a last resort always paired with one of the others.

| Mode | What you do | Used for |
|------|-------------|----------|
| **golden-replay** | Replay captured production traces through the Java; assert each output equals the recorded oracle output (delegated to `replay`) | the primary proof — every unit with a trace corpus |
| **differential** | Generate inputs, run BOTH the live oracle and the Java, compare | filling coverage gaps the traces miss; conflict/order-sensitive units |
| **property** | Assert invariants the rule text implies when neither traces nor oracle cover a path | last resort; never the sole proof |

## Procedure

1. **Build the unit green.** Build the candidate Java in the worktree with the
   pinned JDK + build tool against the unit's `dependsOn` (context-model,
   `*/COMMON`). If `requireGreenBuild` and the build is **not green** → stop,
   verdict `divergent`, `gate: false`, attach the first compiler errors.

2. **Stand up / attach the oracle.** Ensure the old engine (GraalJS) is running
   with the **exact** `ruleSnapshotHash` being migrated (reuse the warm
   container). The oracle, given an input HashMap, returns the authoritative
   output HashMap. Record its `oracleImageDigest` for reproducibility.

3. **Mock every external identically on both sides.** For each covered rule with
   an open `CALLS_EXTERNAL` placeholder, install the **same** deterministic mock
   (recorded cassette / stub) in *both* the oracle and the Java — same input →
   same canned output, byte-identical. An unmocked external call cannot be parity-
   proven; the unit stays blocked on the Gap (`equivalence-and-replay.md` §8).
   A live external call during validation is a hard failure, never a silent
   passthrough — it would make the diff a lie.

4. **Assemble the corpus and check the coverage floor.** Pull the captured traces
   for the unit's segment from the trace store (via `replay`) and confirm the
   count ≥ `minTraceCorpusPerSegment`. Measure which of the unit's rules/branches
   the traces actually exercise. Where coverage is short — rules the traces never
   fire — fill with **differential** generation (step 6); do not assume
   untested = correct. If the floor cannot be met even with generation →
   `inconclusive`, `gate: false`, report exactly which rules remain unexercised.

5. **Golden-replay the traces.** For each captured trace, decode its input
   through the `BoundaryAdapter`, run the Java pipeline for the unit, encode the
   output, and assert it equals the **recorded** oracle output on `compareKeys`
   (the replay skill performs the run; you incorporate its diff). Any mismatch is
   a candidate divergence (step 7).

6. **Differential-generate where traces are thin.** Generate inputs that exercise
   the unit (`equivalence-and-replay.md` §4): hold `(market,product)` to the
   unit's segment, vary the keys the unit reads across boundary values (guard
   thresholds, null, zero, max), and property-fuzz the inferred field domains.
   Run **both** the live oracle and the Java on each generated input — generation
   never invents expected values; the oracle supplies them. Compare on
   `compareKeys`.

7. **Compare key-by-key with tolerance (equivalence-and-replay.md §5).** Compare
   ONLY the unit's `compareKeys` (ignore intermediates unless they are themselves
   outputs). Use `tolerance`: `exact` for strings/enums/booleans, `numeric:1e-9`
   (configurable) for decimals — but a *systematic* numeric drift is a divergence,
   not noise. A **key-set mismatch** (Java writes a key the oracle didn't, or
   omits one) is always a divergence. On any divergence, **shrink** the failing
   input to the minimal diverging case and record it.

8. **Apply the authorized-divergence rule.** The *only* legitimate output
   difference is a consciously **dropped dead rule** whose verdict is `drop`: such
   a divergence must match a registered `DeadRule` covered by this unit's plan.
   Any unexplained divergence — including one matching a `keep-uncertain`
   dead-rule — fails the gate. Record matched authorized divergences explicitly.

9. **Assemble the verdict.** `parity` ⇔ every compared key matched (within
   tolerance) except registered `drop`s, AND coverage ≥ floor, AND build green.
   Any unexplained divergence → `divergent`. Coverage unreachable / a placeholder
   un-mockable → `inconclusive`. Compute the `gate` boolean and write the
   reproducibility snapshot (`ruleSnapshotHash`, `oracleImageDigest`, `corpusHash`,
   `generatorSeed`).

10. **Emit the report and event.** Write `validation.json` + summary to the
    artifact store; return the `gate` boolean. On `gate: false`, populate the
    `minimalDivergingInput` (or coverage shortfall) so the planner/extractor can
    re-strategize. One validation run = one report = one event.

## Comparison semantics (the heart of the gate)

- **Compare keys, not intermediates.** Only `compareKeys`. A unit owns a defined
  set of output keys; intermediates are off-limits unless declared outputs.
- **Tolerance is per the IR.** `exact` for discrete values; `numeric:<eps>` for
  decimals to absorb representation differences — but systematic drift across many
  inputs is a real divergence, not float noise.
- **Key-set equality is mandatory.** Extra or missing keys are divergences even
  when present keys match.
- **One authorized divergence only.** A registered `drop` dead-rule. Everything
  else that differs fails. This is what keeps "behavior-preserving" honest: we do
  not get to wave away an inconvenient mismatch as "probably fine".
- **Externals identical or blocked.** A `CALLS_EXTERNAL` is mocked the same on
  both sides, or the unit cannot be proven and stays blocked on the Gap.

## Reporting failures so the planner can re-strategize

A `gate: false` is feedback that routes the unit to **FAILED → re-plan/re-generate**
(state-machine §5). Make the failure actionable:

```jsonc
"failure": {
  "phase": "build" | "coverage" | "golden-replay" | "differential" | "external" | "compare",
  "verdict": "divergent" | "inconclusive",
  "summary": "lateFee diverged on 1 trace: Java 12.50 vs oracle 12.55 (systematic 0.4% drift)",
  "minimalDivergingInput": { "market": "SG", "product": "CreditCardGold", "balance": 250.00 },
  "expected": { "lateFee": 12.55 }, "actual": { "lateFee": 12.50 },
  "suggestedRestrategy": "wrong rate row in late-fee-rates table (extractor mis-mapped MY rate to SG)"
                       | "split unit — two clusters merged that the oracle distinguishes"
                       | "unresolved CONFLICTS_WITH: legacy order not preserved in the merged step"
                       | "coverage floor unreachable with traces — widen differential generation"
}
```

Guidance the planner relies on:
- **Systematic numeric drift** → a wrong table value or a rounding/precision
  mismatch in the generated Step — not tolerance noise; fix the data/algorithm.
- **A divergence only on a subset of inputs** → the unit likely merged a cluster
  the oracle distinguishes; suggest splitting it (`commonality-extraction.md` §6).
- **Order-dependent divergence** → an unresolved `CONFLICTS_WITH`; the unit stays
  BLOCKED until `determinism-and-conflict.md` pins the legacy order.
- **Coverage inconclusive** → widen differential generation or capture more
  traces before claiming parity.

Always attach the shrunk minimal diverging input + expected/actual — that single
case is the most useful thing the planner can act on.

## Quality / invariants

- **No risk-scoring without an explicit parity verdict.** `gate: true` ⇔ build
  green **and** `parityVerdict: "parity"` over the bound corpus **and** coverage ≥
  floor. "The traces happened to match" is not enough if coverage is below floor.
- **The oracle is the only source of expected values.** Never hand-author an
  expected output; every expected value comes from the old engine on that input.
- **Coverage ≥ floor is mandatory.** A segment below `minTraceCorpusPerSegment`,
  even at 100% trace match, is `inconclusive` — untested ≠ correct.
- **Exactly one authorized divergence class.** A registered `drop` dead-rule.
  Anything else divergent fails the gate; never down-grade a real mismatch to
  "benign".
- **Externals mocked identically or blocked.** No live external call during
  validation; an unmockable placeholder blocks the unit on its Gap.
- **Reproducible verdict.** Record `{ruleSnapshotHash, oracleImageDigest,
  corpusHash, generatorSeed}`; re-running the same inputs reproduces the same
  verdict, so a paused run resumes without re-proving (`equivalence-and-replay.md`
  §7).
- **Conservative on uncertainty.** Missing/ambiguous evidence → `inconclusive`,
  never a silent pass.
- **Idempotent & read-only on code.** Re-validating an unchanged unit + corpus
  reuses the cached verdict (keyed by source + corpus + oracle digest); validation
  never edits the candidate.

## Definition of done

The generated unit has been built green under the pinned toolchain and proven
against the oracle: golden-replay over the captured trace corpus plus differential
generation over the gaps, coverage ≥ `minTraceCorpusPerSegment`, every
`CALLS_EXTERNAL` mocked identically on both sides, a key-by-key comparison on the
unit's `compareKeys` at the declared `tolerance` with the **only** allowed
divergence being a registered `drop` dead-rule; a `validation.json` parity report
exists with a build status, corpus + coverage figures, the comparison result, the
reproducibility snapshot, an explicit `parityVerdict`, and a boolean `gate` —
`true` only when parity is proven over a floor-meeting corpus, `false` with the
**minimal diverging input** (expected vs actual) and a suggested re-strategy
otherwise. The orchestrator can now transition the unit to `RISK_SCORED` or
`FAILED`.
