# Rule Semantic Graph — Edge Types

Every edge carries `provenance` (same shape as nodes) and a direction. Edges are
never silently overwritten; a re-analysis supersedes with a new `derivedAt`.

## L1 — semantics

| Edge | From → To | Meaning |
|------|-----------|---------|
| `READS` | `RawRule → ContextKey` | rule consumes this key; `{guarded: bool, asType}` |
| `WRITES` | `RawRule → ContextKey` | rule produces this key; `{kind: assign\|accumulate\|delete, underGuard}` |
| `GUARDED_BY` | `RawRule → Predicate` | the applicability condition gating the rule's effects |
| `CALLS_EXTERNAL` | `RawRule → Placeholder` | rule invokes something outside the context (DB, service, fn) → forces a **Gap** |
| `PRECEDES` | `RawRule → RawRule` | ordering constraint: target reads a key source writes (`{key, basis: "data-dep"\|"engine-order"}`) |
| `CONFLICTS_WITH` | `RawRule → RawRule` | both write the same key under overlapping guards (`{key, resolution: "last-writer"\|"unresolved"}`) |
| `HAS_FIELD` | `ContextSchema → ContextField` | the inferred typed model owns this field |
| `TYPED_AS` | `ContextKey → ContextField` | raw key resolves to a typed field |

## L2 — segmentation

| Edge | From → To | Meaning |
|------|-----------|---------|
| `APPLIES_TO` | `RawRule → Segment` | rule's guard is satisfiable for this segment (`{always: bool}`; `always:true` on `*/COMMON` ⇒ common-core) |
| `PARTITIONED_AS` | `RawRule → {common\|specific}` | the decomposition assignment |
| `DEAD` | `RawRule → DeadRule` | rule proven inert; carries the verdict |
| `TAG_MISMATCH` | `RawRule → Segment` | DB tag claims this segment but the guard contradicts it (a finding) |

## L3 — decomposition

| Edge | From → To | Meaning |
|------|-----------|---------|
| `MEMBER_OF` | `RawRule → Cluster` | rule belongs to a near-duplicate cluster |
| `PARAMETERIZES` | `Cluster → DecisionTable` | the cluster collapses into this table |
| `VARIES_BY` | `Cluster → ContextField` | the axis along which members differ (usually market/product) |

## L4 — plan

| Edge | From → To | Meaning |
|------|-----------|---------|
| `COVERS` | `DecompositionUnit → RawRule` | the unit migrates these rules (every non-dead rule MUST be covered by exactly one unit) |
| `EMITS` | `DecompositionUnit → DecisionTable` | unit generates this table |
| `TARGETS_SEGMENT` | `DecompositionUnit → Segment` | unit produces this segment's module (or `*/COMMON`) |
| `GUARDED_BY_SEAM` | `DecompositionUnit → Seam` | unit lands behind this routing seam |
| `DEPENDS_ON` | `DecompositionUnit → DecompositionUnit` | must land first (e.g. common core before any segment module) |
| `PROVES` | `DecompositionUnit → EquivalencePlan` | how this unit's parity is demonstrated |

## L5 — risk

| Edge | From → To | Meaning |
|------|-----------|---------|
| `SCORED` | `DecompositionUnit → RiskScore` | the calibrated risk verdict |
| `RAISES_RISK` | `Gap → DecompositionUnit` | an open Gap adds `gapRisk` to every unit that depends on it |

## Cross-cutting

| Edge | From → To | Meaning |
|------|-----------|---------|
| `RAISES_QUESTION` | any node → `Question` | analysis hit something unsafe to assume → blocking question |
| `BLOCKS` | `Question → {Segment\|DecompositionUnit}` | scope cannot proceed until answered |
| `ANSWERED_BY` | `Question → Answer` | resolution, with `answeredBy`/`answeredAt` |
| `SUPERSEDES` | node → node | a re-derived fact replaces an older one (keeps history) |

## Invariants

- Every non-`DEAD` `RawRule` has **exactly one** `PARTITIONED_AS` and is `COVERS`-ed
  by **exactly one** `DecompositionUnit`. A rule that is neither dead nor covered is
  a planning Gap (loud failure).
- A `RawRule` with a `CALLS_EXTERNAL` edge cannot be marked parity-proven until its
  placeholder is resolved or explicitly mocked in the equivalence plan.
- A segment module unit `DEPENDS_ON` the `*/COMMON` unit; cutover order respects it.
- Any `CONFLICTS_WITH` with `resolution: "unresolved"` blocks its units until the
  determinism analysis pins an order (see `determinism-and-conflict.md`).
