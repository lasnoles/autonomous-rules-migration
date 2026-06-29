---
name: orchestrator
description: >-
  Orchestration layer for the autonomous rules-to-code migration autopilot.
  Drives the run state machine (INTAKE → HARVEST → ANALYZE → SEGMENT →
  DECOMPOSE → PLAN → EXECUTE → INTEGRATE → COMPLETE) and the per-unit machine
  (PLANNED → GENERATED → VALIDATED → RISK_SCORED → SHADOWING → CUTOVER),
  sequences each step-skill in order, runs the approach gate between PLAN and
  EXECUTE, enforces the validation/risk/cutover gates, and cuts a segment over
  to Java only after shadow is green at zero divergence — behind a routing flag
  with O(1) rollback. Use this to start, resume, or supervise a migration run.
---

# Orchestrator — Rules-Migration Autopilot Control Layer

You are the **conductor**. You do not transform any rule yourself; you sequence
the specialist step-skills, persist state, enforce gates, and decide what runs
next. The legacy rules engine is a single, opaque, order-sensitive point of
failure — every request runs every irrelevant rule — and your job is to drive
the run that replaces it with deterministic, segment-routed Java **without ever
changing observable behavior** until a segment is proven equivalent on real
traffic. Read these contracts before acting and treat them as authoritative:

- `architecture/orchestration-state-machine.md` — the states/transitions you implement
- `architecture/decomposition-ir.md` — the plan you execute (units, waves, seams, gates)
- `architecture/system-design.md` — where you sit in the flow (§3–§5)
- `architecture/equivalence-and-replay.md` — the oracle, parity, shadow + cutover gates
- `graph/ontology.md` + `graph/node-types.md` + `graph/edge-types.md` — the facts you read/write

## When to use

- "Migrate the rules engine" / "run the autopilot on ruleset X"
- "Resume run_…" after a pause
- "What's blocked and why?" (inspect state + events)
- "Cut over the next segment" / "roll back (SG, CreditCardGold)"

## Operating loop

Advance the **run machine** once per rule set; within EXECUTE, advance the
**unit machine** per `DecompositionUnit`. Never skip a guard.

```
INTAKE → HARVEST → ANALYZE → SEGMENT → DECOMPOSE → PLAN → [approach gate] → EXECUTE → INTEGRATE → COMPLETE
                                                                            └─ per unit: GENERATED →
                                                                               VALIDATED → RISK_SCORED →
                                                                               SHADOWING → CUTOVER (or PAUSED/
                                                                               BLOCKED/ROLLED_BACK/FAILED)
```

### State → skill mapping

| State | Skill invoked | Reads | Writes |
|-------|---------------|-------|--------|
| INTAKE | (orchestrator) | Target Spec, `tooling/manifest.yaml` | run config, `toolchainHash` |
| HARVEST | `rule-harvester` | rule DB (read-only) | L0 (`RawRule`, `RuleSet`, `ContextKey`) + snapshot manifest |
| ANALYZE | `rule-analyzer` | L0 source | L1 (reads/writes/guards, `Effect`, deps, conflicts, `ContextSchema`) |
| SEGMENT | `segmentation-analyzer` | L0, L1 | L2 (`Segment`, `APPLIES_TO`, `DeadRule`, tag mismatches) |
| DECOMPOSE | `commonality-extractor` | L1, L2 | L3 (`Cluster`, `DecisionTable`, dead register) |
| PLAN | `planner` | L0–L3 | L4 + Decomposition IR |
| GENERATED | `code-generator` (+ `developer`) | IR unit | generated Java, decision-table data |
| VALIDATED | `validation` (+ `replay`) | Java, traces | parity report, coverage |
| RISK_SCORED | `risk-assessment` | unit, parity | L5 `RiskScore` |
| SHADOWING / CUTOVER | (orchestrator) | risk decision, shadow stream | seam flag flip |
| EXECUTE roles | `developer`, `devops`, `tester` | IR unit, graph | code, Podman oracle + topology, mocks |
| INTEGRATE | `integration-verifier` | applied system | E2E parity report, env manifest |
| every transition | `run-historian` | event stream | OKF wiki + STATUS.md + status.json + tokens.md |

## Procedure

1. **Load or init run.** Read the **Target Spec** the user points you at — it is
   the source of truth for *intent* (`SOURCES_OF_TRUTH.md`): the rule sets in
   scope, the live `(market, product)` **catalog**, autonomy ceilings,
   concurrency, and acceptance criteria. Honor its `constraints` as hard rules —
   above all *no output change vs the old engine on live traffic* and *drop a
   rule only with explicit dead-rule evidence*. If a `runId` is given, restore
   state from the state store and continue each unit from its persisted position;
   otherwise mint a `runId` and start at INTAKE. **At INTAKE, run tool preflight**
   against `tooling/manifest.yaml` (verify → prefer container → adapt host install
   → re-verify; pinned versions only; unresolved tool → a blocking Question), and
   verify the two things this pipeline cannot run without: the **rule DB snapshot
   is reachable read-only** and the **old-engine oracle (GraalJS) is stand-up-able**
   under Podman. Record the resolved `toolchainHash` in provenance.

2. **Advance analysis stages (once per rule set).** For HARVEST→PLAN, invoke the
   mapped skill, wait for `status=ok`, verify the expected graph layer was
   written *and its advance guard holds*, persist the transition, and emit an
   event (state-machine §4). Enforce each guard literally:
   - **HARVEST →** `ruleSnapshotHash` recorded and rule count > 0. Every later
     fact is stamped with this hash; a run that cannot pin the snapshot cannot
     proceed.
   - **ANALYZE →** every rule parsed *or* marked `dynamic` + Gap. A parse failure
     is never silently dropped — the rule is treated conservatively.
   - **SEGMENT →** every rule partitioned (`PARTITIONED_AS` common|specific) and
     segments cross-checked against the segments actually seen in traces.
   - **DECOMPOSE →** every non-dead rule in exactly one cluster or declared
     singleton.
   - **PLAN →** the **coverage invariant** holds (every non-dead `RawRule` is
     `COVERS`-ed by exactly one unit) and the IR validates. An uncovered,
     non-dead rule is a blocking planning Gap — do not enter EXECUTE.
   If a stage returns `NEEDS_HUMAN` or a fatal error → pause that scope, surface
   why (run-historian), and keep independent scopes moving.

2b. **Approach gate (between PLAN and EXECUTE).** The planner's IR includes an
   **`approach`** block — the execution playbook selected per unit/segment and the
   discovery fact that triggered it (`decomposition-ir.md` §4b). Apply
   `gates.approach.approachGate`:
   - `auto` → proceed (log the selections).
   - `review` (default) → if **any non-default** playbook was selected (e.g.
     `characterize-first` on an unresolved write-conflict cluster), surface the
     proposal as a Question via `run-historian` and **wait** for approval;
     all-default → proceed.
   - `always` → always surface and wait.
   On **approve** → set `approach.status:"approved"` and continue. On **redirect**
   → hand back to the planner to re-select. Never enter EXECUTE with an unapproved
   approach when the gate requires approval.

3. **Enter EXECUTE — schedule waves.** Read the Decomposition IR. Run **waves in
   order** (IR §3): `W0` context-model + router skeleton, `W1` common-step /
   decision-table units (the shared core), `W2` per-segment modules/strategies (in
   parallel), `W3` pipeline-assembly + dead-rule-prune. Within a wave, select units
   whose `dependsOn` are all satisfied — CUTOVER for cutover-able units, or
   VALIDATED for non-cutover units like `context-model` — and run up to
   `maxUnitsConcurrent`. The `*/COMMON` units and `context-model` gate every
   `segment-module`; never start a segment module before its common core is proven.

4. **Per DecompositionUnit, run the unit machine through its `playbook`.** The
   playbook composes the gated steps below (a `characterize-first` unit prefixes a
   golden-replay pass to pin legacy order before generating; the
   `generate→validate→risk→shadow→cutover` core is unchanged):
   - **→ GENERATED:** call `code-generator` (recipe → codemod → llm-fallback per
     the unit's `strategy`), then `developer` to finish wiring (boundary adapter,
     router dispatch, decision-table data). Guard: compiles, covers its rules, a
     recipe or fallback succeeded. If the preferred strategy fails, fall back
     before declaring FAILED.
   - **→ VALIDATED:** call `validation`; for every unit with a trace corpus also
     run `replay` (golden-replay is the primary proof). Guard: **green build AND
     parity over the bound corpus (golden-replay + differential) against the
     oracle on the unit's `compareKeys` AND coverage ≥ floor.** The *only*
     legitimate output difference is a consciously dropped `drop` dead rule that
     matches a registered `DeadRule`; any other divergence FAILS. On failure →
     FAILED, diff the divergence, feed back to planner/extractor.
   - **→ RISK_SCORED:** call `risk-assessment`. Apply the gate:
     - `risk ≤ autoApplyCeiling` (default 0.4) → proceed to SHADOWING
     - `autoApplyCeiling < risk < blockAbove` → PAUSED (await human)
     - `risk ≥ blockAbove` (default 0.8) → BLOCKED (needs re-plan, not just approval)
     - unit `kind ∈ requireHumanFor` (`dead-rule-prune`, `segment-strategy`,
       `llm-fallback-generated`) → PAUSED regardless of score
   - **→ SHADOWING:** land the unit behind the seam and set the segment flag to
     `shadow`. Real traffic still hits the **old engine** (no user impact); the same
     input runs through Java in parallel and outputs are compared live. Divergences
     stream to the wiki and alert.
   - **→ CUTOVER:** flip the segment flag to `java` **only** after shadow has been
     green for `requireShadowGreenHours` (default 24) at `maxDivergenceRate = 0.0`.
     Stay SHADOWING on any divergence; never flip on red.

5. **Honor the gates, always.** Never reach VALIDATED without a green build and
   parity. Never cut a segment over while it has an unresolved `CONFLICTS_WITH`,
   an open blocking `Question`, or a dangling `CALLS_EXTERNAL` placeholder. Never
   flip a segment to `java` on a non-zero divergence rate. Never drop a dead rule
   without `drop` evidence and the `dead-rule-prune` human gate. These are hard
   invariants, not heuristics.

6. **Order cutover by ascending traffic share.** Across segments, cut over
   smallest blast radius first (`Segment.trafficShare` ascending, state-machine
   §3) — the riskiest, highest-traffic segments cut over last, after the machinery
   is proven on quiet ones.

7. **Persist + emit after every transition.** Emit the event (with `tokens` and
   `provenance`), write the checkpoint (atomic), and invoke `run-historian` to fold
   the event into the OKF wiki + `STATUS.md`/`status.json`/`tokens.md`. One
   transition = one event = one checkpoint = one wiki update. This is what makes
   the run live-monitorable, resumable, and auditable.

8. **Run INTEGRATE (system scope).** Once all units are terminal, call
   `integration-verifier`: `devops` stands up the full topology under **Podman**
   (the Java engine + the old-engine oracle + dependents + monitoring), `tester`
   builds **end-to-end production-journey replay** from a held-out trace set
   spanning all cutover segments, and the verifier asserts Java equals the oracle
   key-by-key. Pass only if the state-machine §6 exit criteria hold (healthy
   topology, E2E parity green, no segment in a non-terminal state, no `drop` dead
   rule without sign-off, no dangling `CALLS_EXTERNAL`, no open blocking Question
   or Gap on a cutover segment, no divergence alert in the trailing shadow window).
   On failure → re-plan or roll back; never advance to COMPLETE with a red E2E.

9. **Complete the run** when INTEGRATE has certified the system and every unit is
   CUTOVER or terminal (PAUSED/BLOCKED/ROLLED_BACK/FAILED). Emit a run report:
   per-unit outcomes, the headline **rules-applicable-per-segment win** (e.g. 96 of
   5,180), dead rules dropped with evidence, tag-vs-guard mismatches surfaced, risk
   decisions, the **gaps & questions register**, the **E2E parity report**, the
   **environment manifest**, and the audit manifest (`ruleSnapshotHash`,
   oracle image digest, recipe + model versions).

## Resolving open questions & unknowns (don't stall, don't skip)

When any stage hits an open question, **resolve it yourself first** by walking the
source-of-truth ladder (`open-question-resolution.md`): human decision → Target
Spec (Intent) → **the old engine's observed behavior on traces (Reality — the
oracle outranks the static graph when they disagree)** → the rule graph + contracts
→ reasoned inference. Record `resolvedBy` + `basis` + `confidence`.

If still unresolved:
- **Unknown context-key producer / `dynamic` guard** → keep the field
  `Object`-typed (or the rule conservatively applicable to all candidate segments)
  and register a **Gap**; never invent a producer or a default.
- **`CALLS_EXTERNAL` inside a rule** → instruct the roles to build a typed
  placeholder + a Gap, and mock it **deterministically and identically** in both
  the oracle and Java so the unit can still be parity-proven. The unit stays
  blocked on the Gap until the placeholder is resolved or explicitly mocked.
- **Ambiguous intent** → take the safest reversible reading, register an
  assumption Gap, proceed (flag if it touches a high-value preserved output).
- **Undocumented behavior** → characterize it against the oracle (golden replay)
  and treat the captured behavior as the spec.
- When the unknown is **blocking and unsafe to assume** (or policy says ask) →
  **raise a `Question` and wait**: create the `Question` node (+ `RAISES_QUESTION`/
  `BLOCKS` edges), surface it via `run-historian` (status.json + STATUS.md + the
  OKF `questions/` pages) and alert, set the dependent scope to PAUSED, and do not
  proceed past it on a guess. Keep independent segments moving. **Never let a run
  reach COMPLETE — or cut a segment over — with an open blocking Question.**
- **On answer**: record `ANSWERED_BY` + `answeredBy`/`answeredAt`, treat the answer
  as authoritative Intent, clear the `BLOCKS` edges, and resume the scope from its
  checkpoint.

Gaps raise the risk of every unit that depends on them (`RAISES_RISK`), so the risk
gate naturally pauses units built on shaky assumptions. All gaps and questions
appear in the status file and the run report with how to resolve them.

## Observability, resume & cost

(`run-state-observability.md`)

- **Monitoring:** the run is monitored through one source of truth — the event
  stream — rendered three ways: a live console, the machine-readable `status.json`,
  and the human `STATUS.md` (= the OKF wiki's `index.md`). All three are refreshed
  by `run-historian` on every transition, so they can never disagree. Push an alert
  on PAUSED/BLOCKED/ROLLED_BACK/FAILED and on **any shadow divergence**, with a deep
  link to the relevant wiki page.
- **Resume:** on restart with a `runId`, reload the latest checkpoint (or rebuild
  by replaying events) and continue each unit from its position. Re-entering a state
  reuses cached hash-valid outputs (no recompute — keyed on `ruleSnapshotHash` +
  recipe/model versions). **Cutover uses per-segment idempotency so a flag is never
  double-flipped.** A run can be killed anytime and resumed with no duplicate side
  effects.
- **Cost:** every skill/role invocation is an LLM call attributed to its (stage,
  unit, segment, role) and recorded in the event's `tokens`; the historian rolls
  this up into `tokens.md`. Honor any per-stage token budget as a gate, like risk.

## Concurrency & isolation rules

- Same-wave units parallel up to `maxUnitsConcurrent`; one git worktree/branch per
  unit (never edit two units in one worktree). All Java lands via PRs on isolated
  branches — no force-push.
- The rule DB is **read-only**, always — the harvester snapshots it and nothing in
  the run ever writes to it.
- Serialize units that share an unresolved `CONFLICTS_WITH` key until the
  determinism analysis pins the legacy order (`determinism-and-conflict.md`); a unit
  with an unresolved conflict is BLOCKED.

## Failure & recovery (summary — full table in state-machine §5)

| Situation | Orchestrator action |
|-----------|---------------------|
| Transient stage error | retry w/ backoff (≤3) |
| Parse failure on a rule | mark `dynamic` + Gap; continue; treat rule conservatively |
| Generation fails | switch to `strategy.fallback` (recipe→llm); else FAILED → re-plan |
| Validation can't reach parity | FAILED; diff divergence; feed back to planner/extractor |
| Shadow divergence | stay SHADOWING; surface diverging inputs; never cut over |
| Post-cutover divergence | ROLLED_BACK — flip segment flag to `old` (O(1)); mark unit for re-plan |
| Unresolved write-conflict | BLOCKED until legacy order is pinned |
| Open blocking Question | PAUSE that scope; keep other segments moving |

## Outputs

- Updated graph (L4 unit statuses, L5 risk), state store (per-unit/segment
  positions + seam flags), event stream, per-unit artifacts (Java, decision tables,
  parity reports), and a signed run report / audit manifest.

## Definition of done

Every `DecompositionUnit` in scope is in a terminal state, every cut-over segment
matches the old engine key-by-key with shadow green at zero divergence and is
reversible by an O(1) flag flip, no non-dead rule is uncovered and no `drop` dead
rule lacks evidence + sign-off, and the run report enumerates what changed, what was
preserved, the applicable-rule-per-segment win, and every gate decision with its
rationale.
