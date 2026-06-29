# Recipe: cluster-to-decision-table (a near-duplicate Cluster → one Step + a DecisionTable)

This is "extract the common, specialize the difference" made into code. A
`Cluster` of near-duplicate rules that differ **only by constant values** (rates,
thresholds, flags) collapses into **one common Java `Step` + a `DecisionTable`
keyed by `(market, product)`** (`architecture/target-architecture.md` §5,
`commonality-extraction.md` §4). Adding a market then becomes a **table row, not a
new rule** — directly killing the "rules accumulate forever" failure mode.

Selected for a cluster whose `extractAs ∈ {decision-table, parameterized-step}`
(the `table-collapse` playbook).

## What it transforms

A `Cluster` (L3) with its `commonShape` (algorithm with holes) and `varyingParams`
(what fills each hole, per segment):

```
R_10472: lateFee = balance * 0.05   (SG/Gold)
R_10473: lateFee = balance * 0.03   (MY/Gold)   commonShape: lateFee = balance * ?RATE
R_10588: lateFee = balance * 0.04   (ID/Gold)
```

into one step + one table:

```java
// the ONE common step (replaces all N near-duplicate rules)
BigDecimal rate = LateFeeRates.lookup(ctx.market(), ctx.product());   // the DecisionTable
return ctx.with(b -> b.lateFee(ctx.balance().multiply(rate)));
```

```csv
# tables/late-fee-rates.csv  — data, versioned with the code, diff-able
market,product,rate
SG,CreditCardGold,0.05
MY,CreditCardGold,0.03
ID,CreditCardGold,0.04
```

## Inputs

- The `Cluster` node: `commonShape`, `varyingParams.bySegment`, `extractAs`,
  `MEMBER_OF` rules, `VARIES_BY` axis.
- The `DecisionTable` synthesized at DECOMPOSE (`PARAMETERIZES` edge): `inputs`,
  `output`, `rows`, `default`.
- The live `(market, product)` catalog (for the completeness check).
- The typed `ContextSchema` (so the lookup key and the hole are typed).

## The deterministic transform

1. **Emit the common Step** from `commonShape` with the hole(s) replaced by a table
   `lookup(...)` call — exactly the `rule-to-step` lowering, but the constant becomes
   a parameter. For `parameterized-step`, the lookup returns a small params record.
2. **Generate the `DecisionTable`** as an enum-keyed map / CSV resource: one row per
   observed `(input → param)` mapping across the cluster members. Inputs are the axes
   the param actually varies by (a subset of `market,product`) plus any non-axis
   discriminator found in the guard (e.g. `balance > 1000` → a banded input).
3. **Completeness check** (`commonality-extraction.md` §4): every live segment must
   resolve to a row **or** an explicit default. A default is emitted **only** if a
   member's guard was the catch-all; otherwise the table default is `null` and a
   missing lookup is a **generation-time error surfaced as a Gap** — never a silent
   default that would diverge from the oracle.
4. **Conflict order preserved**: if members write the same key under overlapping
   applicability, the legacy precedence (priority then insertion) is baked into the
   merged step's order, per the L1 `CONFLICTS_WITH`/`PRECEDES` facts.
5. **Wire** the one step into the pipeline (common core or each applicable segment
   module) and replace all N member rules' `COVERS` with this single unit.

Tables are data: adding/repricing a market is a row edit, trivially reviewable and
diff-able, with no code change.

## When it falls back to llm

- The cluster's `confidence` is below the floor (structurally similar but semantically
  uncertain merge) — surfaced for review; if approved, the *shape* may still need
  `llm-fallback` to render an unusual `commonShape`.
- Members differ in **control flow / structure**, not just constants — that is a
  `strategy` extraction, not a table: route to `guard-to-router` + per-segment
  strategies, not this recipe.
- A varying param is itself computed by dynamic JS — the hole can't be reduced to a
  table cell; the member stays a `dynamic` Gap.

Per `commonality-extraction.md` §6, the merge is only about code quality — the
differential oracle still proves correctness key-by-key before CUTOVER, so a wrong
collapse cannot ship.
