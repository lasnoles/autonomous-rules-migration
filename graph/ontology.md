# Rule Semantic Graph — Ontology

The rule graph is the single shared memory of a migration run. Every skill reads
and writes it instead of re-parsing JavaScript. It is **layered** L0→L5; each
stage adds a layer and never mutates a lower one in place (it supersedes with
provenance).

## Layers

| Layer | Name | Produced by | Contains |
|-------|------|-------------|----------|
| **L0** | Raw rules | `rule-harvester` | `RawRule` (verbatim JS + DB metadata), `RuleSet`, `ContextKey` (declared) |
| **L1** | Rule semantics | `rule-analyzer` | `READS`/`WRITES`/`GUARDED_BY`, `Effect`, `Dependency`, determinism/conflict findings, inferred `ContextSchema`/`ContextField` |
| **L2** | Segmentation | `segmentation-analyzer` | `Segment` (market×product), `APPLIES_TO`, `common` vs `specific` partition, `DeadRule` (unreachable / always-overwritten) |
| **L3** | Decomposition facts | `commonality-extractor` | `Cluster` (near-duplicate rules), `DecisionTable`, parameterization, finalized dead-rule register |
| **L4** | Plan | `planner` | `DecompositionUnit`, `Wave`, `Seam`, equivalence plans, gates (= the Decomposition IR) |
| **L5** | Risk | `risk-assessment` | `RiskScore` per unit, with calibrated factors and the auto/pause/block decision |

## Identity (GID)

Every node has a stable global id so source and traces can be fetched by reference,
never by re-reading:

```
<ruleSet>::<NodeType>::<localKey>
billing-rules::RawRule::R_10472
billing-rules::ContextKey::customer.tier
billing-rules::Segment::SG/CreditCardGold
billing-rules::Cluster::late-fee-calc
billing-rules::DecompositionUnit::DU-021
```

`localKey` is stable across runs (the DB primary key for rules; the dotted path for
context keys; `market/product` for segments). A node also records the
`ruleSnapshotHash` it was derived under, so a re-harvest can detect drift.

## Core principle: the graph is the spec

The legacy system has **no authoritative documentation** — the rules *are* the
spec, and what the engine *does* with them is the only ground truth. Therefore:

- L1 facts (reads/writes/guards) are derived by **static analysis** of the JS AST
  and must be marked `static` or `dynamic` (e.g. a key computed at runtime).
  Anything `dynamic`/unresolved becomes a **Gap**, not a guess.
- The **observed behavior** of the old engine on real traces outranks the static
  graph when they disagree (see `SOURCES_OF_TRUTH.md`): the graph guides
  decomposition; the oracle proves it.

See `node-types.md` and `edge-types.md` for the full schema, and
`cypher-queries.md` for the reusable traversals each skill depends on.
