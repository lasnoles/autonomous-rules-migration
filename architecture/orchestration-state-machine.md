# Orchestration State Machine

The orchestrator drives **two nested machines**: a **run machine** that advances the
analysis stages once per rule set, and a **unit machine** that advances each
`DecompositionUnit` through generation, validation, risk, and cutover. Every
transition emits one event, writes one checkpoint, and updates the OKF wiki.

## 1. Run machine (once per rule set)

```
INTAKE → HARVEST → ANALYZE → SEGMENT → DECOMPOSE → PLAN → [approach gate] → EXECUTE → INTEGRATE → COMPLETE
```

| State | Skill | Reads | Writes | Guard to advance |
|-------|-------|-------|--------|------------------|
| INTAKE | (orchestrator) | Target Spec, `tooling/manifest.yaml` | run config, `toolchainHash` | preflight green; rule-DB snapshot + oracle reachable |
| HARVEST | `rule-harvester` | rule DB (read-only) | L0 (`RawRule`, `RuleSet`, `ContextKey`) | `ruleSnapshotHash` recorded; rule count > 0 |
| ANALYZE | `rule-analyzer` | L0 source | L1 (reads/writes/guards, deps, conflicts, `ContextSchema`) | every rule parsed or marked `dynamic`+Gap |
| SEGMENT | `segmentation-analyzer` | L0,L1 | L2 (`Segment`, `APPLIES_TO`, `DeadRule`) | every rule partitioned; segments cross-checked vs traces |
| DECOMPOSE | `commonality-extractor` | L1,L2 | L3 (`Cluster`, `DecisionTable`, dead register) | every non-dead rule in exactly one cluster/singleton |
| PLAN | `planner` | L0–L3 | L4 + Decomposition IR | coverage invariant holds; IR validates |
| EXECUTE | roles + code-gen pipeline | IR | generated Java, parity reports | all units terminal |
| INTEGRATE | `integration-verifier` | applied system | E2E parity report, env manifest | §6 exit criteria |
| COMPLETE | (orchestrator) | all | run report, audit manifest | INTEGRATE certified |

The **approach gate** sits between PLAN and EXECUTE (see `execution-playbooks.md`):
if any non-default playbook was selected and `gates.approach.approachGate=review`,
surface the proposal and wait for approval before EXECUTE.

## 2. Unit machine (per DecompositionUnit, inside EXECUTE)

```
PLANNED → GENERATED → VALIDATED → RISK_SCORED → SHADOWING → CUTOVER
                                       │
              (PAUSED | BLOCKED) ◀──────┤
              FAILED ◀──── generate/validate failure
              ROLLED_BACK ◀──── divergence after cutover
```

| Transition | Skill(s) | Guard |
|------------|----------|-------|
| → GENERATED | `code-generator` (+ `developer`) | compiles; covers its rules; recipe or fallback succeeded |
| → VALIDATED | `validation` (+ `replay`) | green build AND parity over corpus AND coverage ≥ floor |
| → RISK_SCORED | `risk-assessment` | score computed with factors + Gaps |
| → SHADOWING | (orchestrator) | risk ≤ ceiling AND not in `requireHumanFor`; lands behind seam, segment flag = `shadow` |
| → CUTOVER | (orchestrator) | shadow green ≥ `requireShadowGreenHours` at `maxDivergenceRate`=0 |
| → PAUSED | (orchestrator) | ceiling < risk < block, or `kind ∈ requireHumanFor`, or open blocking Question |
| → BLOCKED | (orchestrator) | risk ≥ blockAbove, or unresolved `CONFLICTS_WITH` |
| → FAILED | (orchestrator) | generate fails after fallback, or validation can't reach parity |
| → ROLLED_BACK | (orchestrator) | post-cutover divergence → flip segment flag to `old` |

## 3. Wave scheduling

EXECUTE runs waves in order (`decomposition-ir.md` §3). Within a wave, units whose
`dependsOn` are all CUTOVER (or VALIDATED, for non-cutover units like
`context-model`) run concurrently up to `maxUnitsConcurrent`. The `*/COMMON` units
and `context-model` are W0/W1 and gate every `segment-module`.

Cutover order across segments follows **ascending `trafficShare`** — smallest blast
radius first — so the riskiest (highest-traffic) segments cut over last, after the
machinery is proven on quiet ones.

## 4. Events

Every transition emits `{runId, ruleSet, unit?, segment?, from, to, at, tokens,
provenance, payloadRef}`. The event stream is the single source of truth;
`status.json`, `STATUS.md`, and the OKF wiki are projections of it
(`run-state-observability.md`). One transition = one event = one checkpoint = one
wiki update.

## 5. Failure & recovery

| Situation | Action |
|-----------|--------|
| Transient stage error | retry w/ backoff (≤3) |
| Parse failure on a rule | mark `dynamic` + Gap; continue; rule treated conservatively |
| Generation fails | switch to `strategy.fallback` (recipe→llm); else FAILED → re-plan |
| Validation can't reach parity | FAILED; diff the divergence; feed back to planner/extractor |
| Shadow divergence | stay SHADOWING; surface diverging inputs; never cut over |
| Post-cutover divergence | ROLLED_BACK (flip to old engine, O(1)); mark unit for re-plan |
| Unresolved write-conflict | BLOCKED until `determinism-and-conflict.md` pins order |
| Open blocking Question | PAUSE that scope; keep other segments moving |

## 6. INTEGRATE exit criteria

- Full topology healthy under Podman (Java engine + old-engine oracle + deps).
- End-to-end **production-journey replay** green: for a held-out trace set spanning
  all cutover segments, Java outputs equal the oracle key-by-key.
- No segment left in a non-terminal state; no `drop` dead-rule without sign-off.
- No dangling `CALLS_EXTERNAL` placeholder; no open blocking Question or Gap on a
  cutover segment.
- Monitoring shows no divergence alerts in the trailing shadow window.

Never advance to COMPLETE with a red E2E or an open blocking question on a
cut-over segment.

## 7. Resume

On restart with a `runId`, reload the latest checkpoint (or rebuild by replaying
events) and continue each unit from its position. Re-entering a state reuses cached
hash-valid outputs (no recompute); cutover uses per-segment idempotency so a flag is
never double-flipped. A run can be killed anytime and resumed with no duplicate
side effects.
