# Commonality Extraction

This is the contract for the **DECOMPOSE** stage (`commonality-extractor`, L3). It
answers: *of the rules that survived dead-rule pruning, which are near-duplicates
that should collapse into one parameterized algorithm, and what is the per-segment
difference?* This is "extract the common part, specialize the difference" made
concrete.

## 1. Why this stage exists

Legacy rule sets grow by **copy-paste-tweak**: the SG late-fee rule is duplicated
for MY with a different rate, for ID with a different rate and a rounding tweak,
etc. Naively migrating yields N nearly-identical Java steps. Instead we detect the
shared shape, lift it to one algorithm, and push the differences into data
(decision tables) or strategies. Adding a market then becomes a table row, not new
code — directly attacking the "rules accumulate forever" failure mode.

## 2. Structural clustering

Rules are clustered by the **shape of their effect**, not their text:

1. **Normalize** each rule's effect AST: strip the segment guard (already lifted to
   routing), canonicalize variable names, fold constants to holes (`?`), normalize
   commutative ops.
2. **Hash** the normalized shape (a tree fingerprint). Identical fingerprints →
   exact clones. Near fingerprints (tree edit distance ≤ k) → near-duplicates.
3. **Cluster** by fingerprint similarity. Each `Cluster` records `commonShape` (the
   algorithm with holes) and `varyingParams` (what fills the holes, keyed by
   segment).

```
R_10472: lateFee = balance * 0.05    (SG/Gold)
R_10473: lateFee = balance * 0.03    (MY/Gold)   →  cluster "late-fee-calc"
R_10588: lateFee = balance * 0.04    (ID/Gold)      shape: lateFee = balance * ?RATE
```

## 3. Three extraction outcomes

For each cluster the extractor decides `extractAs`:

| Outcome | When | Generates |
|---------|------|-----------|
| `decision-table` | members differ only by **constant values** (rates, thresholds, flags) | one common Step + a `DecisionTable` keyed by `(market,product)` |
| `parameterized-step` | members differ by a **small bounded set of params** but share control flow | one Step taking a params record, fed from a table |
| `strategy` | members differ in **control flow / structure** (not just data) | a strategy interface + one impl per segment (or sub-group) |

A singleton rule (no cluster) that is common → a plain common Step; if specific →
a step in that segment's module.

## 4. Decision-table synthesis

When `decision-table`:

- **Inputs** = the segment axes the param varies by (subset of `market,product`) +
  any non-axis discriminator found in the guard (e.g. `balance > 1000`).
- **Output** = the hole(s).
- **Rows** = one per observed `(input → param)` mapping across members.
- **Default** = a value only if a member's guard is the catch-all; otherwise `null`
  (and a missing lookup is a generation-time error, surfaced as a Gap — never a
  silent default).
- **Completeness check:** every live segment must resolve to a row or an explicit
  default. A live segment with no row is a coverage Gap (a rule was missed).

## 5. Conflict-aware merging

Before collapsing a cluster, consult the L1 `CONFLICTS_WITH`/`PRECEDES` facts:
if two members write the same key with overlapping applicability, the legacy
evaluation order decided the winner. The extractor must preserve that order in the
merged algorithm (or split the cluster). It never merges across an unresolved
conflict — that blocks until `determinism-and-conflict.md` pins the order.

## 6. Confidence & the human gate

Clustering is heuristic. Each cluster carries a `confidence`. Low-confidence merges
(structurally similar but semantically uncertain) are proposed but flagged; a
`strategy` extraction (most code) and any merge that changes rule count materially
surface for review per `gates.review`. The differential oracle is the backstop:
even a wrong merge cannot reach CUTOVER unless its outputs match the old engine —
so clustering optimizes *code quality*, while equivalence guarantees *correctness*.

## 7. Outputs (L3)

- `Cluster` nodes + `MEMBER_OF` edges; `VARIES_BY` to the differing axis.
- `DecisionTable` nodes + `PARAMETERIZES` edges.
- The finalized dead-rule register (from L2, confirmed against clusters).
- For each cluster, the chosen `extractAs` + a generation hint for the
  code-generator (which recipe to apply).
- Coverage assertion: every non-dead rule is a member of exactly one cluster or a
  declared singleton — feeds the IR `COVERS` invariant.
