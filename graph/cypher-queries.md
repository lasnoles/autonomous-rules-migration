# Reusable Cypher Queries

Canonical, reviewed queries skills should reuse instead of re-parsing JavaScript.
Parameters are `$snake_case`. Neo4j/openCypher syntax; the portable NDJSON form
supports the same traversals via the graph client. Node/edge schema is in
`node-types.md` and `edge-types.md`; layers L0–L5 in `ontology.md`.

## Applicability & segmentation (L2)

**Applicable rules per segment** — the rules a `(market,product)` request must run
(the whole point: pay only for what applies):
```cypher
MATCH (r:RawRule)-[a:APPLIES_TO]->(s:Segment {gid:$segment_gid})
WHERE NOT (r)-[:DEAD]->(:DeadRule {verdict:'drop'})
RETURN r.gid, r.ruleId, r.name, a.always
ORDER BY r.priority
```

**Common-core rules** — rules that `APPLIES_TO */COMMON` with `always:true` (they
run for every segment and become the shared pipeline):
```cypher
MATCH (r:RawRule)-[a:APPLIES_TO]->(s:Segment {gid:$rule_set + '::Segment::*/COMMON'})
WHERE a.always = true
  AND NOT (r)-[:DEAD]->(:DeadRule {verdict:'drop'})
RETURN r.gid, r.ruleId, r.name
ORDER BY r.priority
```

**Tag-vs-guard mismatches** — DB tag claims a segment the guard contradicts (a
finding, not truth):
```cypher
MATCH (r:RawRule)-[:TAG_MISMATCH]->(s:Segment)
RETURN r.gid, r.marketTag, r.productTag, s.gid AS contradictsSegment
ORDER BY r.gid
```

## Dead rules (L2)

**Dead rules with a drop verdict + evidence** (feeds the `dead-rule-prune` unit and
its human sign-off):
```cypher
MATCH (r:RawRule)-[:DEAD]->(d:DeadRule {verdict:'drop'})
RETURN r.gid, r.ruleId, d.kind, d.reason, d.evidence, d.confidence
ORDER BY d.confidence DESC
```

**Rules tagged but never observed firing** (dead-rule candidates from traces):
```cypher
MATCH (r:RawRule)
WHERE r.lastFiredObserved IS NULL OR r.lastFiredObserved < $stale_before
RETURN r.gid, r.ruleId, r.lastFiredObserved
ORDER BY r.lastFiredObserved
```

## Commonality extraction (L3)

**Near-duplicate clusters and their varying params** (what collapses into a
decision table, and the axis it varies on):
```cypher
MATCH (r:RawRule)-[:MEMBER_OF]->(c:Cluster)
OPTIONAL MATCH (c)-[:VARIES_BY]->(f:ContextField)
OPTIONAL MATCH (c)-[:PARAMETERIZES]->(t:DecisionTable)
RETURN c.name, c.commonShape, c.varyingParams,
       collect(DISTINCT f.field) AS variesBy,
       collect(DISTINCT r.gid) AS members,
       t.name AS emitsTable
ORDER BY size(collect(DISTINCT r.gid)) DESC
```

## Determinism & conflict (L1)

**Unresolved write-conflicts** (these BLOCK their covering units until order is
pinned):
```cypher
MATCH (a:RawRule)-[c:CONFLICTS_WITH {resolution:'unresolved'}]->(b:RawRule)
RETURN a.gid, b.gid, c.key
ORDER BY c.key
```

**PRECEDES DAG / topological order for a segment** (the deterministic step order
for the rules applicable to one segment):
```cypher
MATCH (r:RawRule)-[:APPLIES_TO]->(:Segment {gid:$segment_gid})
WITH collect(r) AS rules
UNWIND rules AS r
OPTIONAL MATCH (r)-[p:PRECEDES]->(r2:RawRule)
WHERE r2 IN rules
RETURN r.gid AS rule, r.priority AS priority,
       collect({after:r2.gid, key:p.key, basis:p.basis}) AS mustPrecede
ORDER BY r.priority
// caller folds this into a topological sort; a cycle ⇒ order-sensitivity finding
```

## Coverage (L4 — the planning safety net)

**Rules not covered by any DecompositionUnit** (coverage gap — a loud planning
failure; every non-dead rule MUST be covered by exactly one unit):
```cypher
MATCH (r:RawRule)
WHERE NOT (r)-[:DEAD]->(:DeadRule {verdict:'drop'})
  AND NOT (:DecompositionUnit)-[:COVERS]->(r)
RETURN r.gid, r.ruleId, r.name
```

**Rules covered by more than one unit** (coverage must be 1:1 — a violation):
```cypher
MATCH (u:DecompositionUnit)-[:COVERS]->(r:RawRule)
WITH r, collect(u.gid) AS units
WHERE size(units) > 1
RETURN r.gid, units
```

## Plan ordering & cutover (L4)

**Units ready to execute** (their dependencies are all CUTOVER — or VALIDATED for
non-cutover foundation units like `context-model`):
```cypher
MATCH (u:DecompositionUnit {status:'PLANNED'})
WHERE NONE(dep IN [(u)-[:DEPENDS_ON]->(d) | d]
           WHERE NOT dep.status IN ['CUTOVER','VALIDATED'])
RETURN u.gid, u.kind, u.title
ORDER BY u.kind   // context-model/router first, then common-step, then segment-module
```

**Segments by ascending trafficShare for cutover order** (smallest blast radius
first):
```cypher
MATCH (s:Segment)
WHERE s.market <> '*'                       // exclude */COMMON
RETURN s.gid, s.market, s.product, s.trafficShare, s.ruleCountApplicable, s.status
ORDER BY s.trafficShare ASC
```

**Segment-module units blocked on their `*/COMMON` dependency** (must wait for the
shared core to land):
```cypher
MATCH (u:DecompositionUnit {kind:'segment-module'})-[:DEPENDS_ON]->(d:DecompositionUnit)
WHERE d.targetsSegment = '*/COMMON' AND d.status <> 'CUTOVER'
RETURN u.gid, u.targetsSegment, d.gid AS waitingOn, d.status
```

## Gaps, questions & risk (L5)

**Open Gaps or Questions blocking a unit** (why a unit is PAUSED/BLOCKED):
```cypher
MATCH (u:DecompositionUnit {gid:$unit_gid})
OPTIONAL MATCH (g:Gap)-[:RAISES_RISK]->(u) WHERE g.status <> 'resolved'
OPTIONAL MATCH (q:Question {status:'open'})-[:BLOCKS]->(u)
RETURN u.gid,
       collect(DISTINCT {gap:g.gid, category:g.category, blocking:g.blocking, raisesRiskBy:g.raisesRiskBy}) AS gaps,
       collect(DISTINCT {question:q.gid, prompt:q.prompt}) AS questions
```

**Units carrying an open external-call placeholder** (cannot be parity-proven until
mocked identically in oracle + Java):
```cypher
MATCH (u:DecompositionUnit)-[:COVERS]->(r:RawRule)-[:CALLS_EXTERNAL]->(p:Placeholder)
WHERE p.placeholder = true
RETURN u.gid, collect(DISTINCT {rule:r.gid, contract:p.gid}) AS externals
```

**Cutover-blocking conditions for a unit** (everything that must clear before
CUTOVER):
```cypher
MATCH (u:DecompositionUnit {gid:$unit_gid})
OPTIONAL MATCH (u)-[:COVERS]->(r:RawRule)-[c:CONFLICTS_WITH {resolution:'unresolved'}]->()
OPTIONAL MATCH (q:Question {status:'open'})-[:BLOCKS]->(u)
OPTIONAL MATCH (u)-[:SCORED]->(rs:RiskScore)
RETURN u.gid, u.status,
       count(DISTINCT c) AS unresolvedConflicts,
       count(DISTINCT q) AS openQuestions,
       rs.score AS risk, rs.decision AS riskDecision
```

## Conventions

- Always `RETURN` GIDs (stable) plus a human label (`ruleId`, `name`, `field`).
- Parameterize ruleSet/segment/scope; never inline GIDs.
- Exclude `drop`-verdict dead rules from "applicable"/"covered" queries; they are
  the only authorized output difference vs the oracle (`equivalence-and-replay.md`
  §5).
- Promote any query reused by ≥2 skills into this file with a heading.
