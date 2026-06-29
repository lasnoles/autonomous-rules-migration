# Recipe: context-to-type (inferred ContextSchema → typed Java record + BoundaryAdapter)

The untyped `HashMap<String,Object>` is the root smell of the legacy engine: every
key optional, every value `Object`, no compile-time safety, no idea who produces
what. This recipe turns the **inferred `ContextSchema`** (L1) into an **immutable,
typed Java record** with enums for the segment axes, plus a **`BoundaryAdapter`**
that keeps the legacy `Map<String,Object>` contract intact at the edge
(`architecture/target-architecture.md` §2). It is the `context-model`
DecompositionUnit — emitted in **W0**, the foundation wave; every `common-step`,
`segment-module`, and `segment-strategy` unit `DEPENDS_ON` it.

## What it transforms

The `ContextSchema` / `ContextField` nodes (inferred from how keys are read/written
across all rules) into a record:

```java
// com.acme.billing.context.BillingContext
public record BillingContext(
        Market market,            // enum:Market   — input,  nullable=false (a segment axis)
        Product product,          // enum:Product  — input,  nullable=false (a segment axis)
        BigDecimal balance,       // decimal       — input,  nullable=false
        BigDecimal lateFee        // decimal       — output, nullable=true
        /* … inferred fields … */ ) {
    public BillingContext with(Consumer<Builder> mut) { /* copy-on-write */ }
}
```

and the boundary that lets every existing caller keep passing a HashMap:

```java
// com.acme.billing.context.BoundaryAdapter   — the ONLY place the map meets the type
BillingContext ctx = BoundaryAdapter.decode(legacyMap);   // Map<String,Object> → record
Map<String,Object> out = BoundaryAdapter.encode(result);  // record → Map<String,Object>
```

## Inputs

- `ContextSchema` + `ContextField` nodes (L1): `field`, `type`, `nullable`, `role`
  (`input | output | intermediate | both`), `evidence`, `confidence`.
- `TYPED_AS` edges (raw `ContextKey` → resolved `ContextField`) and the observed
  enum domains for the segment axes (the live `(market, product)` catalog).
- The output-key set (from traces + the boundary contract) — decides which fields
  are encoded back into the result map.

## The deterministic transform

1. **Emit the record** with one component per `ContextField`, typed by the inferred
   `type` (`decimal → BigDecimal`, `int → long`, `bool → boolean`, enumerable string
   → a generated `enum`, etc.). Decimals are `BigDecimal`, never `double`, so the
   parity comparator's `exact` tolerance holds.
2. **Generate enums** for the segment axes (`Market`, `Product`) from the catalog —
   making a mistyped/missing axis a **compile error**, not a runtime `null`.
3. **Builder + copy-on-write `with(...)`** so `Step`s stay pure: each step returns a
   new immutable context (`target-architecture.md` §3).
4. **Generate `BoundaryAdapter.decode/encode`**: `decode` reads each key from the map
   with the inferred type and nullability; `encode` writes back exactly the `output`
   fields observed in traces — preserving the legacy result-map shape key-for-key so
   the comparator can diff against the oracle.
5. **Preserve unresolved fields**: a field whose `type`/`role` confidence is below
   threshold stays `Object`-typed and carries a **Gap** (`openFields` in the IR
   context schema) — never coerced to a guessed type.

The result: missing/mistyped keys become compile errors inside the engine, while the
edge contract is unchanged so no caller is touched.

## When it falls back to llm

- A field's type or role can't be inferred with confidence (read as a string in some
  rules, a number in others; produced by an external call) — the field stays `Object`
  + a Gap, and `llm-fallback` may *propose* a type, but the boundary keeps it untyped
  until the proposal is oracle-validated.
- The decode/encode for a structurally awkward key (nested object, array, dynamically
  built key path) defeats the deterministic map-walk — hand the single adapter method
  to `llm-fallback`.

Type proposals are always candidate-only and proven by the differential oracle before
they can change the boundary contract — a wrong type can never silently ship.
