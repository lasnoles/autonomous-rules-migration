# Applicability & Segmentation

This is the contract for the **SEGMENT** stage (`segmentation-analyzer`, L2). It
answers: *for which `(market, product)` does each rule actually do something, what
is common vs specific, and which rules are dead?* This is where the central
problem — "every request runs every irrelevant check" — is actually solved.

## 1. Applicability is decided by guards, not tags

The DB's `marketTag`/`productTag` are hints and are frequently wrong. The truth is
the rule's **guard** (the `GUARDED_BY` predicate from L1). For each rule we compute
the set of segments for which the guard is **satisfiable**:

```
applicable(rule) = { (m,p) ∈ Catalog | SAT( guard(rule) | market=m, product=p ) }
```

- `guard ≡ true` (or references neither axis) → applies to **all** segments → the
  rule is a **common-core** candidate.
- `guard` pins specific values (`market=='SG' && product=='CreditCardGold'`) →
  applies to that one segment → **specific**.
- `guard` pins a partial axis (`market=='SG'`) → applies to all products in SG →
  specific to a *market band* (modeled as applying to each `(SG, *)` segment).

The catalog of live `(market, product)` pairs comes from the Target Spec and is
cross-checked against the segments actually seen in production traces.

## 2. Guard analysis

Guards are extracted from the JS AST as a boolean expression over context keys.
The analyzer:

1. **Normalizes** the predicate to DNF over the segment axes + other context keys.
2. **Partial-evaluates** it for each candidate `(m,p)`, holding market/product
   fixed, leaving non-axis conditions symbolic.
3. Decides satisfiability with a lightweight SMT/interval check over the remaining
   symbolic conditions (ranges, equalities, set membership).
4. Marks the result `static` (fully resolved) or `dynamic` (guard depends on a key
   computed at runtime / an external call) → `dynamic` ⇒ **Gap**, the rule is
   conservatively treated as applicable to all candidate segments until resolved.

## 3. Common vs specific partition

```
PARTITIONED_AS(rule) =
   common    if applicable(rule) == AllSegments      (axis-independent guard)
   specific  otherwise                                (→ assigned to each applicable segment)
```

A rule applicable to *most but not all* segments is still **common with an internal
guard** if extracting it per-segment would duplicate it widely; the extractor (L3)
makes the final call (parameterize vs duplicate) — segmentation only proposes.

Output per segment: `ruleCountApplicable` vs the global total — this is the headline
metric (e.g. *96 of 5,180 rules apply to (SG, CreditCardGold)*), and it directly
sizes the win.

## 4. Dead-rule detection

A rule is **dead** (writes nothing that can affect any output) if any of:

| Kind | Test | Evidence |
|------|------|----------|
| `unreachable` | guard unsatisfiable for **every** live segment (e.g. references a retired market) | empty `applicable` set + catalog |
| `shadowed` | every key it writes is unconditionally overwritten by a later rule under the same/superset guard, before any read | `CONFLICTS_WITH` + `PRECEDES` analysis |
| `no-reader` | the only keys it writes are never read by any rule **and** are not engine outputs | `READS`/`WRITES` closure + output-key set |
| `disabled` | `enabled=false` or outside `[activeFrom, activeTo]` | DB metadata |
| `expired` | 0 observed fires across the full trace window **and** guard pins a value absent from live traffic | trace `lastFiredObserved` |

Each dead rule gets a `DeadRule` node with `verdict: drop | keep-uncertain`. A
`drop` verdict requires **convergent evidence** (static + trace) and passes the
`requireHumanFor: dead-rule-prune` gate. `keep-uncertain` rules are migrated as-is
and flagged — never silently removed. Trace-only evidence (low fires) without a
static reason is `keep-uncertain` by default: absence in traces ≠ unreachable.

## 5. Output key set (what "an output" means)

A key is an **engine output** if it is returned in the result HashMap to the caller
(observed in traces) or is read by a known downstream consumer. The output set is
derived from traces + the boundary contract; everything else is `intermediate`. A
rule that writes only intermediates that feed no output chain is `no-reader` dead.

## 6. Tag-vs-guard mismatch (a deliverable, not just a check)

Where `marketTag/productTag` disagree with the computed `applicable` set, emit a
`TAG_MISMATCH` finding. These are common and valuable: a rule tagged `GLOBAL` but
guarded to `SG`, or tagged `SG` but with no market guard (so actually global). The
report lists them — they explain a lot of the legacy confusion.

## 7. Outputs (L2)

- `Segment` nodes for every live `(market, product)` + the synthetic `*/COMMON`.
- `APPLIES_TO` edges (with `always` flag), `PARTITIONED_AS` assignments.
- `DeadRule` nodes + `DEAD` edges with verdicts and evidence.
- `TAG_MISMATCH` findings.
- Per-segment applicable-rule counts and traffic shares (cutover ordering input).
