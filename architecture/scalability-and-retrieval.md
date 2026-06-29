# Scalability & the Retrieval Contract (tens of thousands of rules without re-reading)

A production rule set is tens of thousands of rows of embedded JavaScript, far more
than any single context window holds. The governing idea mirrors the sibling
modernization autopilot: **read the rules once, at HARVEST; thereafter read the
*graph*, and when you do need a rule's JS text, fetch only that one rule by GID —
never re-scan the rule DB.** This document makes that a hard contract and adds the
mechanisms that keep cost bounded as the rule count grows.

Foundations already in place: the graph is the index, layered L0→L5
(`graph/ontology.md`); every node carries a stable `gid` and the `ruleSnapshotHash`
it was derived under; skills "query rather than re-parse JavaScript"
(`system-design.md` principle 5). This doc generalizes that into a uniform retrieval
discipline for the rule corpus and its trace corpora.

## 1. The Retrieval Contract (binds every skill)

1. **HARVEST is the only full read of the rule DB.** `rule-harvester` streams the
   rule rows once into **L0** (`RawRule`, `RuleSet`, `ContextKey`) against a
   read-only snapshot and records the `ruleSnapshotHash`. Every later stage is
   forbidden from re-querying the rule DB.
2. **Resolve, then fetch one rule's JS by GID.** To inspect a rule's source, a skill
   resolves `gid → RawRule.js` and reads **only that rule's text** (e.g.
   `billing-rules::RawRule::R_10472`), not a table scan and not a batch of rows it
   does not need.
3. **Query the graph for structure.** Reads/writes, guards, dependencies, conflicts,
   segments, clusters, dead-rule verdicts, plan, risk — all come from graph queries
   (`graph/cypher-queries.md`), never from re-walking the rule rows.
4. **Hash-gated, cached fetches.** A rule's JS is fetched only if its
   `ruleSnapshotHash` is unchanged; cache by `(gid, ruleSnapshotHash)`, so an
   unchanged rule's text is never fetched twice in a run.
5. **Declare a read budget.** Each stage runs under a `maxRules` / `maxBytes` budget
   (run config). Exceeding it is a signal to **shard** the work (per RuleSet/market),
   not to slurp more — and the overrun is logged (no silent truncation).

A skill that wants to "just re-query the DB" is doing it wrong: it asks the graph
which rules matter and fetches only those by GID.

## 2. HARVEST at scale — shard, parallelize, snapshot

- **Shard by RuleSet / market.** L0 is built (and queried) per `RuleSet`, and within
  a large set the harvest fans out by `marketTag` band so a 50k-rule DB becomes N
  bounded harvest jobs, not one giant pass. Tags are untrusted for *applicability*
  (segmentation decides that from guards) but are a fine **partitioning hint** for
  parallel ingest.
- **One snapshot, recorded once.** The whole harvest runs against a single read-only
  rule-DB snapshot; `ruleSnapshotHash` is recorded on the `RuleSet` and stamped on
  every derived node so analysis is reproducible and drift is detectable (§7).
- **Per-shard graph exports.** Portable `nodes.ndjson` / `edges.ndjson` are written
  per shard so subgraphs load, cache, and diff independently.

## 3. Sharded analysis per RuleSet / market

ANALYZE, SEGMENT, and DECOMPOSE run **per shard**, not over the whole corpus at once.
Guard analysis, the `PRECEDES` DAG, conflict detection, and clustering are computed
within a RuleSet/market band and only **stitched** where cross-shard edges exist
(e.g. a `PRECEDES` between a common-core writer and a market-specific reader). The
common-core (`*/COMMON`) rules form a small shared shard every market shard depends
on, so each market band reasons over `commonCore ∪ thisMarket` — never the full set.

## 4. Lazy, scoped subgraph loading per segment

No stage loads "the graph." Each stage issues a **scoped query** and receives only
the subgraph it needs (`graph/cypher-queries.md`):

- `segmentation-analyzer` loads one `(market, product)` candidate's guard set at a
  time to compute `APPLIES_TO`.
- A `DecompositionUnit`'s code-generator/validator loads only its `COVERS` rules +
  their 1–2-hop `PRECEDES`/`CONFLICTS_WITH` neighborhood (the unit's blast-radius
  subgraph), not the run graph.
- `planner` / `risk-assessment` read aggregate rollups (per-segment applicable
  counts, traffic shares), not leaf `Effect` nodes.

For a live Neo4j backend this is ordinary parameterized Cypher; for the portable
NDJSON form the graph client streams and filters rather than loading all rows.

## 5. Each stage runs as a bounded subagent over a subgraph

Each stage/skill runs as its **own subagent with a bounded context**: its SKILL.md +
the specific contracts it cites + only its scoped subgraph + only the rule JS it
fetches by GID. The orchestrator never holds the whole rule set in one context — it
dispatches bounded units (a shard, a segment, a `DecompositionUnit`) and keeps only
their structured results and the events they emit
(`orchestration-state-machine.md` §4). This is what makes both *huge rule sets* and
*many segments* tractable: a 5,180-rule set where only 96 rules apply to
`(SG, CreditCardGold)` means that segment's subagent reasons over ~96 rules plus the
common core, never the other ~5,000.

## 6. Trace corpora are streamed and sampled, never loaded whole

Production traces (`equivalence-and-replay.md` §3) can dwarf the rule corpus. They
are **never** loaded into a context window:

- Traces are stored keyed by `(market, product)` and **streamed** per segment during
  golden-replay; the validator iterates batches, comparing `compareKeys`, and retains
  only counters + minimal diverging inputs (shrunk), not the corpus.
- `minTraceCorpusPerSegment` (default 1000) gates coverage, but a segment may have
  millions of traces — the validator **samples** to the coverage target (boundary
  values, every fired branch) and fills untested branches with **differential**
  generation, rather than replaying everything.
- A diverging input is reduced to a minimal failing case and stored by reference; the
  raw stream is not kept.

## 7. The ruleSnapshotHash gates cache validity and detects DB drift

`ruleSnapshotHash` is the cache key and the drift detector for the whole run:

- Every L0+ node records the snapshot it was derived under; a cached rule-JS fetch,
  graph query result, or parity verdict is reused **only** while the hash matches.
- On re-harvest, a changed snapshot hash means the rule DB drifted under the run; the
  harvester diffs the new snapshot and **invalidates only the affected rules' derived
  facts** (via provenance back-links), so steady-state cost tracks the size of the
  rule *diff*, not the corpus. Equivalence proofs pin the same hash
  (`equivalence-and-replay.md` §7), so a parity claim is invalid the moment the
  underlying rules change — no stale "proven" segment can cut over against a moved DB.

## 8. Invariants

- The rule DB is fully read **only at HARVEST**; every later rule-source read is a
  hash-gated fetch of one rule by GID. No stage re-scans the DB.
- No stage loads more of the graph or rule corpus than its scoped query + read budget
  allow; budget overruns shard the work and are logged.
- Re-running a stage on an unchanged subgraph (same `ruleSnapshotHash`) fetches zero
  rule source — all served from cache.
- Trace corpora are streamed/sampled; the validator's resident state is counters +
  minimal diverging inputs, never the corpus.
- A `ruleSnapshotHash` mismatch invalidates dependent caches and parity verdicts
  before any cutover decision.
