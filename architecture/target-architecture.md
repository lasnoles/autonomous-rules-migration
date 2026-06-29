# Target Architecture — Deterministic Java

This is the shape the generated code takes. It is what makes the result
**deterministic, segment-routed, and reasoned-about** rather than a soup of DB rows
evaluated in some order.

## 1. The five layers of the target

```
            Map<String,Object>  (legacy HashMap — unchanged at the edge)
                     │  BoundaryAdapter (decode → typed, encode → map)
                     ▼
   ┌─────────────────────────────────────────────────────────────┐
   │ 1. Typed Context            BillingContext (immutable record +│
   │                              builder; enums for market/product)│
   ├─────────────────────────────────────────────────────────────┤
   │ 2. Segment Router           (market,product) → Pipeline        │
   ├─────────────────────────────────────────────────────────────┤
   │ 3. Common Core Pipeline     ordered List<Step>, shared by all  │
   ├─────────────────────────────────────────────────────────────┤
   │ 4. Segment Module           ordered List<Step> for one segment │
   │    + Decision Tables        parameter lookups by (market,product)│
   ├─────────────────────────────────────────────────────────────┤
   │ 5. Strategy plugins         genuinely divergent per-segment impl│
   └─────────────────────────────────────────────────────────────┘
```

## 2. Typed Context replaces the HashMap

The `HashMap<String,Object>` in/out is preserved **only at the boundary**. Inside,
behavior runs on a typed, immutable `Context` inferred by the analyzer
(`context-schema-inference.md`):

```java
public record BillingContext(Market market, Product product, BigDecimal balance,
                             /* … inferred fields … */ BigDecimal lateFee) {
    public BillingContext with(Consumer<Builder> mut) { /* copy-on-write */ }
}
// At the edge only:
BillingContext ctx = BoundaryAdapter.decode(legacyMap);
Map<String,Object> out = BoundaryAdapter.encode(result);
```

Why: the untyped map is the root smell — no compile-time safety, every key
optional, every value `Object`. The typed model makes missing/mistyped keys
*compile errors*, and the boundary adapter keeps existing callers working
unchanged. Unresolved fields stay `Object`-typed and carry a Gap.

## 3. A rule becomes a pure Step

```java
@FunctionalInterface
interface Step { BillingContext apply(BillingContext ctx); }   // pure: no I/O, no shared state
```

Each legacy rule's *effect* lowers to a `Step` (or folds into a decision-table
lookup). Steps are **pure functions** `Context → Context` — this is what makes the
pipeline deterministic and unit-testable. A rule's *guard* does **not** become an
`if` inside the step; it becomes **routing** (§4). Steps that genuinely need an
internal condition (intra-segment) keep it, but cross-segment guards are lifted out.

## 4. Guards become routing, not per-request branches

The core fix for "every request runs every check": the `(market, product)` guard is
evaluated **once**, at the router, to select the chain — instead of being
re-checked inside thousands of rules per request.

```java
Pipeline pipeline = router.resolve(ctx.market(), ctx.product());
//   = CommonCore.STEPS  ++  segmentModule(market,product).STEPS
BillingContext result = pipeline.run(ctx);   // runs ~the applicable steps only
```

`router.resolve` is a static dispatch table built at GENERATE from the L2
`APPLIES_TO` facts. A request for `(SG, CreditCardGold)` executes the common core
(~N shared steps) + its ~96 applicable steps — never the other 5,000.

## 5. Decision tables for parameterized clusters

A cluster of near-duplicate rules differing only by a constant collapses to a table
+ one algorithm (`commonality-extraction.md`):

```java
// generated from cluster "late-fee-calc"
BigDecimal rate = LateFeeRates.lookup(ctx.market(), ctx.product());   // the decision table
ctx = ctx.with(b -> b.lateFee(ctx.balance().multiply(rate)));          // the one common step
```

Tables are data (CSV/enum-keyed map), versioned with the code, and trivially
diff-able — adding a market is a row, not a rule.

## 6. Strategy plugins for genuine divergence

When segments do something *structurally* different (not just a different
constant), the common step delegates to a per-segment strategy resolved by the
router:

```java
interface LateFeeStrategy { BigDecimal compute(BillingContext ctx); }
// SgGoldLateFee implements LateFeeStrategy { … }  ← only loaded for that segment
```

## 7. Determinism guarantees

- Steps are pure and ordered by the L1 `PRECEDES` DAG (topologically sorted at
  PLAN); the order is fixed in code, not by DB row priority.
- Legacy write-conflicts (two rules writing one key) are resolved at PLAN into a
  single deterministic step with the legacy precedence baked in and documented
  (`determinism-and-conflict.md`). No last-writer-wins-by-accident.
- No rule reads a key written later in the pipeline (forward-only data flow);
  back-edges are flagged as findings before generation.

## 8. Package layout (generated)

```
com.acme.billing
 ├─ context/        BillingContext, Market, Product, BoundaryAdapter
 ├─ engine/         Pipeline, Step, SegmentRouter, RuleEngineFacade
 ├─ common/         shared Steps (the common core)
 ├─ segments/<mkt>/<product>/   per-segment Steps + Strategies
 ├─ tables/         DecisionTable lookups (+ data resources)
 └─ legacy/         RuleEngineFacade routing seam (old engine ⇄ java)
```

`RuleEngineFacade` is the seam (`decomposition-ir.md` §4): it routes each call to
the old engine, a shadow comparison, or Java, per segment flag.
