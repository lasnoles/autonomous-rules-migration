# System Design — Autonomous Rules-to-Code Migration Autopilot

## 1. Purpose

An autonomous system that migrates a **database-stored JavaScript rules engine**
into **deterministic, decomposed Java**. The legacy engine stores rules as rows;
each rule reads a `HashMap` context, evaluates embedded JavaScript, and mutates a
`HashMap` of outputs. Behavior is added by inserting more rules rather than
changing code, so every request flows through **every** rule — including the vast
majority that do not apply to its market/product. The checks accumulate without
bound and the engine becomes a single, opaque, order-sensitive point of failure.

This autopilot ingests the rules, builds a semantic understanding of *what each
rule reads, writes, and is guarded by*, partitions them into a **common core** and
**market × product specific** modules, extracts shared logic into parameterized
algorithms + decision tables, drops provably-dead rules, and **regenerates the
behavior as deterministic Java** — proven equivalent to the old engine by golden
replay and differential testing, and cut over **one segment at a time** behind a
routing flag with O(1) rollback.

It is **agentic but gated**: no segment is cut over to Java until its outputs match
the old engine on real traffic, and every irreversible action passes a validation
gate and a risk gate.

## 2. Design principles

1. **Behavior-preserving by observation.** The rules' true spec is what the engine
   *does*, not what anyone documented. Equivalence is proven against the running
   old engine (the **oracle**) on real and generated inputs, key-by-key. See
   `equivalence-and-replay.md`.
2. **Deterministic by construction.** The target is an explicitly ordered pipeline
   of pure steps, not an order-of-rows evaluation. Order-sensitivity and
   write-conflicts in the legacy engine are surfaced as findings, then pinned. See
   `determinism-and-conflict.md`.
3. **Pay only for what applies.** A request for `(market, product)` executes the
   common core plus that segment's module — never the whole rule set. Applicability
   guards become *routing*, not per-request branches. See
   `applicability-and-segmentation.md`.
4. **Extract the common, specialize the difference.** Near-duplicate rules across
   markets collapse into one parameterized algorithm + a per-segment decision
   table; genuinely divergent logic becomes a per-segment strategy. See
   `commonality-extraction.md`.
5. **Everything is a graph fact.** Rules, context keys, segments, clusters,
   dependencies, dead-rule verdicts, and risk are materialized as nodes/edges so
   downstream skills query rather than re-parse JavaScript. See
   `rule-graph-schema.md`.
6. **Unknowns are loud.** A context key whose producer is unknown, an external
   call inside a rule, an ambiguous guard — each becomes a typed placeholder + a
   tracked **Gap**, never a silent assumption. See `open-question-resolution.md`.
7. **Deterministic-first, LLM-fallback.** Most rules lower to Java by deterministic
   recipe (`recipes/`). The LLM is used only when a rule defeats the recipes, and
   its output is always proven by the same differential oracle.

## 3. Component overview

```
                         ┌─────────────────────────────┐
                         │        ORCHESTRATOR          │
                         │  (state machine + scheduler) │
                         └──────────────┬──────────────┘
                                        │ drives
   ┌──────────┬──────────────┬──────────┼───────────┬──────────────┬──────────┐
   ▼          ▼              ▼          ▼           ▼              ▼          ▼
┌────────┐ ┌────────┐  ┌──────────┐ ┌──────────┐ ┌────────┐  (EXECUTE roles)
│ rule-  │ │ rule-  │  │segmentat.│ │commonalit│ │planner │  developer
│harvest │▶│analyzer│▶ │ analyzer │▶│ extractor│▶│        │  devops
└───┬────┘ └────────┘  └──────────┘ └──────────┘ └───┬────┘  tester
    │ writes facts        (all read+write the rule graph)   │ emits IR
    ▼                                                        ▼
┌──────────────────── RULE SEMANTIC GRAPH (L0–L5) ───────┐ ┌────────────┐
│ Rule, ContextKey, Segment, Cluster, DecisionTable,     │ │   code-    │
│ Dependency, DeadRule, DecompositionUnit, RiskScore     │ │ generator  │
└────────────────────────────────────────────────────────┘ └─────┬──────┘
    ┌──────────────────────────────────────────────────────────────┘
    ▼            ▼            ▼
┌──────────┐ ┌────────┐ ┌──────────┐
│validation│ │ replay │ │   risk   │   ← old engine runs as the ORACLE here
│(differ-  │◀▶│(golden │ │assessment│
│ ential)  │ │ shadow)│ └──────────┘
└──────────┘ └────────┘
```

## 4. Data planes

| Plane | Store | Owner | Contents |
|-------|-------|-------|----------|
| Rule graph | Graph DB (Neo4j / in-mem) | harvester + all | rule semantics, segments, clusters, deps, dead-rule, plan, risk |
| Rule source | Rule DB (read-only snapshot) | harvester | the raw rule rows + metadata; snapshotted by `ruleSnapshotHash` |
| Oracle | Old engine runtime (GraalJS) + trace store | replay/validation | the live old engine + captured production input/output traces |
| Artifact store | Object store / filesystem | all stages | IR docs, generated Java, decision tables, diff/parity reports |
| State store | Orchestrator | orchestrator | per-segment/unit state-machine position, run log, checkpoints |
| Target source | Git (Java repo, per-segment branches) | code-generator | generated common core + segment modules, behind routing |

## 5. End-to-end flow (happy path)

1. **Harvest** rules from the DB → L0 `RawRule` nodes + metadata (market/product
   tags, priority, version, activation window).
2. **Analyze** each rule → parse JS, extract `READS`/`WRITES`/guards/effects,
   ordering dependencies, determinism/conflict findings, and infer the typed
   **context schema** → L1.
3. **Segment** → resolve each rule's applicability over Market × Product; partition
   into common vs specific; detect unreachable / always-overwritten **dead rules**
   → L2.
4. **Decompose** → cluster near-duplicate rules, synthesize parameterized
   algorithms + per-segment **decision tables**, finalize the dead-rule register
   → L3.
5. **Plan** → the **Decomposition IR**: ordered `DecompositionUnit`s (common-core
   steps, per-segment modules, decision tables), seams, equivalence plans, gates
   → L4.
6. **Generate** each unit → deterministic Java (recipe → codemod → llm-fallback).
7. **Validate** → build + differential test against the oracle, key-by-key.
8. **Replay** → golden record-replay on production traces; shadow-run in parallel.
9. **Risk-gate** → score; below ceiling auto-apply, above pause.
10. **Cut over per segment** behind the routing flag; **roll back** by flipping to
    the old engine on any divergence.

## 6. Cross-cutting concerns

- **Provenance:** every node/edge, every generated file, every parity report records
  the stage, model, recipe version, `ruleSnapshotHash`, and inputs that produced it.
- **Determinism & reproducibility:** rule snapshot, recipe versions, and LLM
  prompt/template versions are pinned per run (see `replay`).
- **Safety:** read-only on the rule DB; no force-push; all Java lands via PRs on
  isolated branches; cutover is a flag the old engine can always reclaim.
- **Observability:** the state machine emits structured events consumed by a live
  console, `status.json`, and the OKF run wiki (`run-state-observability.md`).

See companion contracts: `rule-graph-schema.md`, `decomposition-ir.md`,
`orchestration-state-machine.md`, `applicability-and-segmentation.md`,
`commonality-extraction.md`, `equivalence-and-replay.md`,
`target-architecture.md`, and `graph/ontology.md`.
