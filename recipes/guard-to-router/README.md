# Recipe: guard-to-router (applicability guards → SegmentRouter dispatch + RuleEngineFacade seam)

This recipe fixes the central failure mode: *every request runs every irrelevant
rule*. Instead of re-checking each rule's `(market, product)` guard inside the body
on every request, the guards are evaluated **once, at a router**, to select the
applicable pipeline. It generates the **`SegmentRouter`** dispatch table and the
**`RuleEngineFacade`** seam (`architecture/target-architecture.md` §4,
`cutover-and-seams.md` §1, §8). This is the `router` DecompositionUnit — emitted in
**W0**, the foundation wave, alongside `context-to-type`.

## What it transforms

The L2 `APPLIES_TO` facts (each rule's guard, made satisfiable per segment) into a
**static dispatch table** `(market, product) → Pipeline`:

```java
// com.acme.billing.engine.SegmentRouter  — built at GENERATE from APPLIES_TO facts
Pipeline resolve(Market market, Product product) {
    return Pipelines.of(
        CommonCore.STEPS,                          // applies to all segments (APPLIES_TO */COMMON, always)
        segmentModule(market, product).STEPS);     // only this segment's ~96 steps
}
```

and the seam the router lives behind:

```java
// com.acme.billing.legacy.RuleEngineFacade  — the ONE entry point (caller contract unchanged)
public Map<String,Object> evaluate(Map<String,Object> legacyMap) {
    BillingContext ctx = BoundaryAdapter.decode(legacyMap);          // typed at the edge
    return switch (routing.routeFor(ctx.market(), ctx.product())) {  // per-segment flag
        case OLD    -> oldEngine.evaluate(legacyMap);                // GraalJS oracle
        case JAVA   -> BoundaryAdapter.encode(router.resolve(ctx.market(), ctx.product()).run(ctx));
        case SHADOW -> shadowCompare(legacyMap, ctx);                // old serves, java compared
    };
}
```

A request for `(SG, CreditCardGold)` now runs the common core + its ~96 applicable
steps — **never the other 5,000**.

## Inputs

- L2 `APPLIES_TO` edges (with the `always` flag → `*/COMMON` membership) and the
  live `(market, product)` catalog — the source of the dispatch table.
- L1 `GUARDED_BY` predicates (normalized to DNF over the segment axes at SEGMENT).
- The `SEAM-routing` definition (`decomposition-ir.md` §4): `seamKind:
  segment-router`, `boundary: RuleEngineFacade.evaluate(ctx)`, `default: old`.
- The `BoundaryAdapter` + typed `BillingContext` from `context-to-type`.

## The deterministic transform

1. **Build the dispatch table** from `APPLIES_TO`: for each live segment, collect the
   steps whose rules are satisfiable there (`always:true` rules go to `CommonCore`).
   The table is static — computed at GENERATE, not per request.
2. **Lift each guard out of its rule body** (so `rule-to-step` can emit guard-free
   steps): a cross-segment axis guard becomes table membership; an intra-segment
   non-axis condition stays inside its step.
3. **Generate `RuleEngineFacade`** wrapping the router with the three-way
   `old | shadow | java` per-segment flag and the `BoundaryAdapter` calls. The facade
   **only routes** — it never computes behavior (`cutover-and-seams.md` §10).
4. **Emit `routing-flags.jsonc`** seeded `default: old`, one row per `Segment`,
   stamped with `ruleSnapshotHash`. Every other unit `GUARDED_BY_SEAM → SEAM-routing`
   and lands **behind** the facade, default-off — generating Java routes no traffic;
   only a flag flip does (the strangler-fig property).
5. **Reach `VALIDATED`, not `CUTOVER`** (it is a non-routing foundation unit) — it is
   exercised the moment the first segment enters `shadow`.

For a cluster whose `extractAs = strategy`, this recipe also generates the
**strategy resolution**: the router/common step delegates to a per-segment
`Strategy` impl loaded only for that segment (`target-architecture.md` §6).

## When it falls back to llm

- A guard is `dynamic` (depends on a runtime-computed key or a `CALLS_EXTERNAL`) so it
  can't be reduced to a static `(market,product)` dispatch entry — the rule is treated
  conservatively as applicable to all candidate segments + a Gap, and routing for it
  is deferred until resolved.
- A guard's DNF normalization is ambiguous (overlapping/contradictory axis
  conditions the SAT/interval check can't resolve) — surfaced as a `TAG_MISMATCH` /
  Question rather than a guessed route.

The facade and the static dispatch skeleton are pure codegen and rarely need the LLM;
the fallback is only for individual unresolvable guards, always oracle-validated.
