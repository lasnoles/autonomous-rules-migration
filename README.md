# Autonomous Rules-to-Code Migration Autopilot

An agentic system that migrates a **database-stored JavaScript rules engine** into
**deterministic, decomposed Java** — autonomously, but **gated**. The legacy engine
stores rules as DB rows; each reads a `HashMap` context, evaluates embedded JS, and
mutates a `HashMap` of outputs. Behavior was added by inserting more rows, so every
request flows through **every** rule — including the vast majority that do not apply
to its market/product. The result is a single, opaque, order-sensitive point of
failure. This autopilot infers a typed context, partitions the rules into a **common
core + market×product modules**, collapses near-duplicates into one parameterized
algorithm + per-segment decision tables, drops provably-dead rules with evidence,
regenerates the behavior as a deterministic pipeline of pure steps, **proves it
equivalent to the old engine** (the oracle), and cuts over **one segment at a time**
behind a routing flag with O(1) rollback.

> Core stance: **the old engine is the spec — behavior-preserving by observation;
> pay only for what applies; deterministic-first, LLM-fallback; no segment cuts over
> until it matches the oracle on real traffic, and every irreversible action passes a
> validation gate and a risk gate.**

## How it fits together

```
orchestrator (state machine)
  └─ per rule set:  INTAKE → HARVEST → ANALYZE → SEGMENT → DECOMPOSE → PLAN
                                                                        │
                            ┌───────────────────────────────────────────┘
                            ▼ [approach gate]
                          EXECUTE → INTEGRATE → COMPLETE
                            │          └─ stand up BOTH engines (Podman):
                            │             Java + the GraalJS ORACLE, replay
                            │             production journeys across cutover
                            │             segments, certify Java == oracle
                            └─ per DecompositionUnit (roles: developer+devops+tester),
                               per segment:
                               GENERATED → VALIDATED → RISK_SCORED → SHADOWING → CUTOVER
                                                                       (flag: old→shadow→java)
   HARVEST   ANALYZE    SEGMENT    DECOMPOSE   PLAN ──emits──▶ Decomposition IR
   rule-     rule-      segmentat. commonalit. planner          (units, waves, seams,
   harvester analyzer   analyzer   extractor                     equivalence plans, gates)
      │         │          │           │          │
      └──── all read/write the RULE SEMANTIC GRAPH (L0–L5) ──────┘
            L0 raw rules → L1 semantics → L2 segmentation → L3 decomposition → L4 plan → L5 risk
                                            ▲
                       the OLD ENGINE runs as the ORACLE — validation/replay prove
                       every unit's output HashMap == the oracle's, key-by-key
```

Everything the skills know is materialized as facts in a layered **rule semantic
graph** (L0 raw rules → L1 semantics → L2 segmentation → L3 decomposition → L4 plan →
L5 risk), so each stage queries the graph rather than re-parsing JavaScript.

## Repository layout

| Path | What it holds |
|------|---------------|
| `input/` | **Where you drive a run.** `target-spec.md` is the fill-in template for your migration intent (rule source + JS engine, the Market×Product catalog, trace corpus, oracle, output keys to preserve, autonomy). Copy it per run. |
| `architecture/` | The authoritative contracts: system design, **Decomposition IR**, **orchestration state machine**, applicability/segmentation, commonality extraction, **equivalence & replay**, target architecture, determinism/conflict, execution playbooks, observability, OKF wiki, tooling. Read these first. |
| `graph/` | The rule semantic graph: ontology, node types, edge types, reusable Cypher queries. |
| `skills/` | The agent skills — `orchestrator` (the control layer) plus one per pipeline step/role. Each has a `SKILL.md`. |
| `prompts/` | LLM prompt templates (architect, planner, codegen, reviewer, test-generator). |
| `workflows/` | Declarative pipelines binding the state machine to skills (decomposition, commonality-extraction, differential-replay, per-segment-cutover, dead-rule-pruning, rollback). |
| `recipes/` | The deterministic lowering catalog the code-generator draws from (`rule-to-step`, `context-to-type`, `guard-to-router`, `cluster-to-decision-table`, `llm-fallback`). |
| `tooling/` | `manifest.yaml` — the pinned tools each stage needs + how to verify them. Resolved at INTAKE by preflight; portable across environments, never floating versions. |
| `examples/` | A worked run rendered as real output (the OKF run wiki, `status.json`, `checkpoint.json`, the Podman `environment.yaml`). *(Scaffolded — see Status.)* |
| `SOURCES_OF_TRUTH.md` | The authority hierarchy — which artifact wins when two disagree (**Intent > Behavior(oracle) > Reality(DB) > Contracts > Derived**). Read before trusting any output. |
| `OPERATOR-GUIDE.md` | **For whoever runs the autopilot** — start/watch/answer/approve/resume/rollback, the `migrate` commands, the cutover scoreboard, and a daily-session walkthrough. |

## The skills

| Skill | Stage | Graph layer | Role |
|-------|-------|-------------|------|
| `orchestrator` | all | — | Drives both state machines, runs the approach gate, enforces the validation/risk/cutover gates, sequences the rest. |
| `rule-harvester` | HARVEST | L0 | Read-only DB snapshot → `RawRule` rows + metadata (tags as *untrusted hints*); pins `ruleSnapshotHash`. |
| `rule-analyzer` | ANALYZE | L1 | Parse JS → READS/WRITES/guards/effects per rule, the `PRECEDES` DAG, conflicts, and the typed `ContextSchema`. |
| `segmentation-analyzer` | SEGMENT | L2 | Applicability from the *guards*: `Segment` nodes, `APPLIES_TO`, common-vs-specific split, `DeadRule`, `TAG_MISMATCH`. |
| `commonality-extractor` | DECOMPOSE | L3 | Cluster near-duplicates → `DecisionTable` / parameterized step / strategy; the dead register; coverage invariant feed. |
| `planner` | PLAN | L4 | Emits the **Decomposition IR**: ordered DecompositionUnits, waves, per-segment seams, equivalence plans, gates, approach. |
| `code-generator` | EXECUTE (GENERATE) | — | Lowers ONE unit into candidate Java (recipe → codemod → llm-fallback); deterministic recipes first. |
| `validation` | EXECUTE (VALIDATE) | — | Differential parity gate: green build + output HashMap == oracle key-by-key over the unit's corpus. |
| `replay` | EXECUTE (VALIDATE/CUTOVER) | — | Golden record-replay of traces, **shadow** execution before cutover, and the reproducibility snapshot. |
| `risk-assessment` | EXECUTE (RISK) | L5 | Calibrated risk score + auto/pause/block decision with explanation; the gate between VALIDATED and SHADOWING. |
| `developer` | EXECUTE | — | Finishes the candidate into working, integrated code behind the seam (incl. against placeholder interfaces). |
| `devops` | EXECUTE / INTEGRATE | — | Stands up **both engines** under Podman (Java + GraalJS oracle on the same snapshot) + monitoring + shadow harness. |
| `tester` | EXECUTE / INTEGRATE | — | Interface mocks (wired identically into both engines) + **prod-trace differential** end-to-end scenarios. |
| `integration-verifier` | INTEGRATE | — | Runs the whole system E2E across all cutover segments, asserts Java == oracle, certifies against §6 exit criteria. |
| `run-historian` | every transition | — | Folds the event stream into the OKF run wiki + live STATUS + the **segment cutover scoreboard** + token rollup. |

## Scale

- **Tools, portably.** Tools are *declared* with pinned versions in
  `tooling/manifest.yaml`; an INTAKE **preflight** verifies them, prefers
  containers, and adapts the host install to whatever environment you're on — then
  re-verifies. Same pinned toolchain everywhere, no fixed setup script.
- **Thousands of rules without re-parsing.** Rules are read once, at HARVEST/ANALYZE;
  thereafter every skill reads the *graph* and fetches only the exact rule body by
  GID (hash-gated, cached) — never re-parses the whole rule set. Each stage runs as a
  bounded subagent; segments and units are processed in scheduled waves.
- **The win, measured.** Segmentation reports each segment's *applicable* rule count
  vs the global total (e.g. *96 of 5,180 rules apply to (SG, CreditCardGold)*) — this
  directly sizes the reduction from "every request runs every rule" to "common core +
  the one dispatched module." See `architecture/applicability-and-segmentation.md`.

## Determinism & equivalence (the oracle)

- **No trustworthy spec — the engine *is* the spec.** Behavior is proven against the
  running old engine (GraalJS, loaded with the exact `ruleSnapshotHash`) as a live
  **oracle**: the Java is correct for an input *iff* its output HashMap equals the
  oracle's, key-by-key, on the keys a unit owns. See `architecture/equivalence-and-replay.md`.
- **Three proof modes.** *Golden-replay* of captured production traces (the primary
  proof), *differential* generation where traces are thin (every generated input's
  expected output comes from the live oracle — never invented), and *property* checks
  as a last resort. A unit cannot reach VALIDATED without a green build, parity over
  its corpus, and coverage ≥ the floor.
- **Deterministic by construction.** The target is an explicitly ordered chain of
  *pure* `Step`s (`Context → Context`), topologically sorted by the L1 `PRECEDES`
  DAG — not order-of-rows evaluation. Legacy write-conflicts are pinned at PLAN with
  the legacy precedence baked in and documented (`architecture/determinism-and-conflict.md`),
  never resolved by last-writer-wins-by-accident.

## Segmentation: pay only for what applies

- **Applicability is decided by guards, not tags.** The DB's `marketTag`/`productTag`
  are untrusted hints (frequently wrong); the truth is the rule's guard. For each
  rule, segmentation computes the `(market, product)` set for which the guard is
  *satisfiable* (DNF over the axes → partial-eval → SAT), splits rules **common vs
  specific**, and emits `TAG_MISMATCH` findings where tags contradict reality.
- **Guards become routing, not per-request branches.** The `(market, product)` guard
  is evaluated **once**, at the `SegmentRouter`, to select the chain — instead of
  being re-checked inside thousands of rules per request. This is the core fix.
- **Extract the common, specialize the difference.** Near-duplicate rules differing
  only by a constant collapse into one algorithm + a per-segment **decision table**
  (data, diffable — adding a market is a row, not a rule); genuinely divergent logic
  becomes a per-segment **strategy** behind an interface.

## Cutover & rollback

- **One segment at a time, behind a flag.** The seam (`RuleEngineFacade.evaluate`)
  routes each call per `(market, product)` to `old` | `shadow` | `java`. Cutover is
  incremental by **ascending `trafficShare`** — smallest blast radius first — so the
  highest-traffic segments move last, after the machinery is proven on quiet ones.
- **Shadow before cutover.** A segment runs in `shadow` (old engine serves; Java runs
  in parallel; outputs compared live) and must be green for `requireShadowGreenHours`
  at `maxDivergenceRate=0.0` before its flag flips to `java`.
- **O(1) rollback.** Rollback is a flag flip, never a code revert. A post-cutover
  divergence flips the segment back to `old` before the next request and alerts. The
  *only* authorized output difference is a consciously dropped dead rule with a
  registered `drop` verdict.

## Observability & the OKF run wiki

- **One source of truth.** Every state transition emits one event; `migrate watch`
  (live console), `status.json` (CI), `STATUS.md` (human), and the OKF wiki are all
  projections of it, refreshed every transition so they never disagree.
- **The scoreboard is the headline.** The first thing you see is **how many segments
  are off the old engine and whether anything is diverging** — each segment with its
  flag, parity %, traffic share, shadow-green clock, and any open divergence.
- **The run wiki = an OKF bundle.** The run continuously emits an Open Knowledge
  Format bundle (indexed Markdown, cross-linked, `log.md` = the state machine) — both
  the live monitor *and* the permanent "what happened" record. See
  `architecture/okf-run-wiki.md` and `architecture/run-state-observability.md`.

## Autonomy: open questions, placeholders, dead-rule pruning

- **It resolves its own open questions** down the source-of-truth ladder (Intent →
  Behavior(oracle) → Reality(DB) → inference) before asking a human — recording how
  each was answered. A `dynamic` guard or an unknown context-key source becomes a
  typed **placeholder + tracked Gap**, never a silent assumption.
- **It never skips an integration.** Every `CALLS_EXTERNAL` inside a rule becomes a
  typed placeholder `InterfaceContract`, mocked **identically** into the oracle and
  the Java so parity is measurable; a dangling placeholder blocks cutover.
- **It never drops a rule on inference alone.** A rule is dropped only with
  *convergent* evidence (static *and* trace) and a `drop` verdict that passes the
  `requireHumanFor: dead-rule-prune` gate. `keep-uncertain` rules are migrated as-is
  and flagged — absence in traces ≠ unreachable.

## Read order for a new contributor

0. `input/target-spec.md` — how you express what to migrate, and `SOURCES_OF_TRUTH.md`
   — which artifact wins when two disagree (the oracle vs the rule text vs the tags).
1. `architecture/system-design.md` — the big picture.
2. `architecture/orchestration-state-machine.md` — how a run flows (the run machine,
   the per-unit machine, roles, the approach gate, INTEGRATE).
3. `architecture/decomposition-ir.md` — the plan format everything revolves around
   (units, kinds, waves, seams, equivalence plans, gates).
4. `architecture/applicability-and-segmentation.md` + `architecture/commonality-extraction.md`
   — how rules are partitioned (guards, not tags), dead rules detected, and
   near-duplicates collapsed into tables/strategies.
5. `architecture/equivalence-and-replay.md` + `architecture/target-architecture.md`
   — how the oracle proves parity, and the shape the generated Java takes.
6. `architecture/context-schema-inference.md`, `determinism-and-conflict.md`,
   `cutover-and-seams.md`, `execution-playbooks.md` — typed context, write-conflict
   pinning, the seam, and how the planner fits the *method* to what the scan found.
7. `architecture/run-state-observability.md` + `architecture/okf-run-wiki.md` —
   monitoring/resume/tokens and the OKF run wiki (the cutover scoreboard).
8. `graph/ontology.md` + `graph/*` — the shared L0–L5 data model.
9. `skills/orchestrator/SKILL.md`, then the step/role skills in pipeline order.

## Running a migration (conceptually)

1. **Write your intent** — copy `input/target-spec.md` to `input/<run>.md` and fill
   in the rule source + JS engine, the Market×Product **catalog** (the segment
   universe), the trace corpus + oracle, the **output keys to preserve** (each unit's
   `compareKeys`), the authorized dead-rule drops, and the autonomy ceilings. This is
   the source of truth for *what you want*.
2. **Point the `orchestrator` at it** — `migrate start input/<run>.md`. It parses the
   machine-readable block into the run config + Decomposition IR `scope`/`gates` and
   feeds the design narrative to the planner/architect.
3. **Run `environment: dry-run` first** — the autopilot harvests, segments,
   decomposes, plans, generates, and validates against the oracle **without touching
   the routing seam or any segment flag**, so you review the decomposition and parity
   evidence before anything is shadowed.
4. **Then `shadow`** — land the Java behind the seam at `flag=shadow` and compare it
   against the oracle on live traffic, watching the divergence stream.
5. **Then per-segment `cutover`** — flip segments to `java` one at a time by ascending
   traffic share, each only after it has held shadow-green for the required window.
   Roll back any segment with one flag flip.

See `input/target-spec.md` for the full, annotated template and `SOURCES_OF_TRUTH.md`
for how intent, the oracle, the DB, and contracts rank.

## Status

This repository is the **design + skill specification** for the autopilot. The
`architecture/` and `graph/` docs are the contracts; the `skills/*/SKILL.md` files
are the executable instructions for each agent; `workflows/`, `recipes/`, and
`prompts/` are scaffolded with the contracts and starter catalogs.
