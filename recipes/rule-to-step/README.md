# Recipe: rule-to-step (JS rule effect → a pure Java Step)

The base recipe of the whole migration. It lowers **one legacy rule's *effect***
(a single `WRITES` under a guard) into a **pure Java `Step`** —
`Context → Context`, no I/O, no shared state — that drops into the deterministic
pipeline (`architecture/target-architecture.md` §3). The rule's *guard* does
**not** become an `if` inside the step; it is **lifted to routing**
(`guard-to-router`), so the step runs only for segments where it applies.

This is the deterministic default for a **singleton** rule (one not folded into a
cluster). Clusters of near-duplicates go to `cluster-to-decision-table` instead.

## What it transforms

A `RawRule` (L0) with its `Effect` (L1) — e.g.

```js
// R_10472, guard already lifted to routing
if (ctx.market=='SG' && ctx.product=='CreditCardGold') { ctx.lateFee = ctx.balance * 0.05; }
```

into

```java
// com.acme.billing.segments.sg.creditcardgold.SgGoldLateFeeStep  (or common/ if common)
final class SgGoldLateFeeStep implements Step {           // @FunctionalInterface Step
    public BillingContext apply(BillingContext ctx) {     // pure: no I/O, no shared state
        return ctx.with(b -> b.lateFee(ctx.balance().multiply(new BigDecimal("0.05"))));
    }
}
```

The copy-on-write `ctx.with(...)` keeps the context immutable; the typed
`BillingContext` comes from `context-to-type`.

## Inputs

- The `RawRule` + its `Effect` node (`writes`, `expr`, `kind`, `deterministic`).
- The inferred `ContextSchema` (so `balance`/`lateFee` are typed, not `Object`).
- The rule's `PARTITIONED_AS` (common → `common/`; specific → `segments/<mkt>/<product>/`)
  and `APPLIES_TO` facts — the guard goes to the router, never into the step.
- The L1 `PRECEDES` DAG — fixes the step's position in the pipeline order.

## The deterministic transform

1. **Strip the guard.** The applicability predicate is already a routing fact
   (`guard-to-router`); remove it from the body. An *intra-segment* condition (one
   over a non-axis key, e.g. `balance > 1000`) stays as an `if` inside the step —
   only cross-segment guards are lifted.
2. **Map the effect kind** (`node-types.md` `Effect.kind`):
   - `assign` → `b.<key>(expr)`
   - `accumulate` → `b.<key>(ctx.<key>().add(expr))`
   - `delete` → clear/null the field
3. **Translate the expression AST** over typed fields: JS `*`/`+`/`-` on numerics →
   `BigDecimal.multiply/add/subtract` (never `double` — preserves decimal exactness
   for the parity gate); JS string/enum compares → typed equals.
4. **Order it** by the `PRECEDES` DAG (topological sort at PLAN); forward-only data
   flow — a step never reads a key written later (back-edges were flagged as findings).
5. **Emit the `Step`** in the package its `PARTITIONED_AS` dictates and register it in
   the segment module / common core chain (`pipeline-assembly`).

The transform is pure and reproducible: same rule + schema + recipe version → same Java.

## When it falls back to llm

Hand off to `llm-fallback` (always validated by the oracle) when:

- the expression uses **dynamic JS** the AST translator can't cover deterministically
  (`eval`, computed member access, runtime-built keys) — the rule is `dynamic` + a Gap;
- the effect has a `sideEffect` kind / a `CALLS_EXTERNAL` edge — needs a mocked seam,
  not a pure step (stays blocked on the Gap until resolved);
- the expression references a **field still typed `Object`** (unresolved `ContextSchema`
  → a Gap) so no typed translation is safe.

A parse failure marks the rule `dynamic` + Gap (state-machine §5) and treats it
conservatively rather than emitting a wrong step.
