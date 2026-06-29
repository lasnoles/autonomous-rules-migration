# Context Schema Inference

The legacy engine passes a single untyped `HashMap<String,Object>` through every
rule: every key is optional, every value is `Object`, and the only "schema" is what
the JavaScript happens to read and write. This contract is how the **ANALYZE** stage
(`rule-analyzer`, L1) turns that bag of keys into a **typed, immutable domain model**
— the `BillingContext` record that `target-architecture.md` §2 runs behavior on, and
the `contextSchema` block the planner emits in the IR (`decomposition-ir.md` §6).
It emits `ContextSchema`/`ContextField` nodes (`node-types.md` L1) and the boundary
adapter that keeps the legacy HashMap contract intact at the edge.

## 1. Collect every read/write site

The schema is inferred from **usage across all rules**, not from any declaration:

- Walk each rule's JS AST and record every `ContextKey` touched, with its
  `READS`/`WRITES` edges (`edge-types.md` L1) and the surrounding expression.
- For each read site capture the **observed type context**: arithmetic operand
  (numeric), string concat / `.length` / regex (string), `===` against a literal set
  (enum/boolean), comparison operator (ordered), date function argument (date),
  property access `k.x` (nested).
- For each write site capture the assigned **expression's** result type and the
  `Effect.kind` (`assign | accumulate | delete | sideEffect`).
- Cross-reference **value samples** from the production trace corpus
  (`equivalence-and-replay.md` §3): the actual runtime values a key carries are
  strong evidence and override weak static signals.

Every field's `evidence` array (see the `ContextField` node) lists these sites so a
type/role is always traceable to why it was inferred.

## 2. Infer the type from usage + samples

Type inference unions the evidence from all sites and from trace samples:

| Inferred type | Signals |
|---------------|---------|
| `numeric` / `decimal` | arithmetic operands, comparisons; `decimal` when used in money math or samples carry fractional precision (→ `BigDecimal`, never `double`) |
| `string` | concat, `.length`, regex, indexing; unbounded sample value set |
| `enum:<Name>` | `===`/`switch` against a **finite** literal set; samples drawn from that set (§4) |
| `boolean` | used directly as a condition, `!k`, `=== true/false` |
| `date` | passed to date constructors/comparators; ISO-shaped samples |
| `nested` | only ever accessed via `k.a`, `k.a.b` → a nested record (§5) |

Conflicting signals (read as numeric in one rule, string in another) do not pick a
winner silently — they lower confidence (§7) and, if unresolvable, raise a Gap. Money
fields default to `decimal`/`BigDecimal` to preserve legacy arithmetic exactly under
the `numeric:1e-9` comparison tolerance (`equivalence-and-replay.md` §5).

## 3. Infer the role: input / output / intermediate / both

A field's `role` (`node-types.md` `ContextField`) comes from the read/write closure
and the engine's observed output set (`applicability-and-segmentation.md` §5):

- **input** — read before any rule writes it; never written by any rule.
- **output** — written by a rule **and** present in the result HashMap returned to
  the caller (observed in traces) or read by a known downstream consumer.
- **intermediate** — written and later read **within** the engine, but never an
  output (a field that feeds no output chain marks its sole writer `no-reader` dead).
- **both** — appears as an input on some paths and is overwritten as an output on
  others (common for keys a caller may pre-seed).

Read-before-write across the legacy total order (`determinism-and-conflict.md` §1)
distinguishes input from intermediate; membership in the observed output set
distinguishes intermediate from output.

## 4. Enum inference for market/product (and friends)

Market and product are the segment axes, so resolving them to enums is load-bearing
for routing and segmentation. A key becomes `enum:<Name>` when:

- it is compared only against **string literals** (`market=='SG'`, `product=='CreditCardGold'`), and
- the union of those literals across all rules is **finite and small**, and
- the trace sample values are a subset of that literal set (no open-ended values).

The inferred enum constants are the **union of the guard literal set and the observed
trace values**. A value seen in traces but in no guard, or in a guard but never in
traces, is surfaced (it may be a retired market → feeds `unreachable` dead-rule
detection, segmentation §4). The catalog of live `(market, product)` from the Target
Spec is the authority on which enum members are *active*.

## 5. Nested key paths → nested records

Keys accessed by dotted path (`customer.tier`, `account.balance.available`) are not
flat strings — they are projections of a nested object. ANALYZE groups keys by common
prefix and emits **nested `ContextField` records**:

- `customer.tier` + `customer.segment` → a `Customer` record with `tier`, `segment`.
- The parent `ContextField` has `type: nested` and `HAS_FIELD` edges to its children.
- The boundary adapter (§6) flattens/unflattens these against the legacy dotted-key
  HashMap so the wire contract is unchanged.

If a path is sometimes accessed as a whole object and sometimes by sub-key with
inconsistent shape, that is a low-confidence finding → Gap, not a guess.

## 6. Nullability from guarded vs unguarded reads

A field is `nullable: false` only when every read is **either** unguarded (the rule
assumes it is always present) **or** the field is an unconditional `input` present in
every trace. A field read **only behind a presence guard** (`if (ctx.k != null)`,
`if (ctx.k)`) is `nullable: true` — the legacy code itself treats it as optional, and
the typed model must too, or it would reject inputs the old engine accepted. Trace
samples confirm: a key absent from some input HashMaps is nullable regardless of how
rules read it.

## 7. Confidence scoring and Gaps

Each `ContextField` carries a `confidence` (`node-types.md`). It is high when static
type/role signals agree **and** trace samples corroborate; it is lowered by
conflicting type evidence, a role that flips with execution order, a path whose
nested shape is inconsistent, or a key whose **producer is unknown** (read but never
written by any rule and not a plausible input). When `confidence < threshold` the
field stays `Object`-typed in the generated record and raises a **Gap**
(`RAISES_QUESTION` / `RAISES_RISK`, `edge-types.md`) — never a silent assumption
(`system-design.md` principle 6). A `CALLS_EXTERNAL` source for a key is always a Gap
until the external producer is resolved or mocked.

## 8. The boundary adapter preserves the legacy contract

The typed model lives **only inside** the engine; the edge stays a HashMap so every
existing caller works unchanged (`target-architecture.md` §2). ANALYZE specifies the
adapter; the `context-model` unit (`decomposition-ir.md` §2.1) generates it:

- `decode(Map<String,Object>) → BillingContext`: read each field by its (possibly
  dotted) key, coerce to the inferred type, default nullable-absent to `null`, build
  the immutable record. An unknown extra key is preserved verbatim for re-encode.
- `encode(BillingContext) → Map<String,Object>`: write every **output** field back
  under its original dotted key, in the legacy value representation, so the result
  HashMap is byte-for-byte comparable to the oracle's (key-by-key,
  `equivalence-and-replay.md` §5).

The adapter is the one place that touches `Object`; everywhere else mistyped/missing
keys are **compile errors**.

## 9. Example — a ContextField node and the Java sketch

```jsonc
// ContextField emitted by rule-analyzer (L1), nested enum example
{
  "gid": "billing-rules::ContextField::customer.tier",
  "field": "customer.tier",
  "parent": "billing-rules::ContextField::customer",   // HAS_FIELD from a nested record
  "type": "enum:CustomerTier",
  "enumMembers": ["BRONZE", "SILVER", "GOLD"],          // union of guard literals ∩ trace samples
  "role": "input",
  "nullable": true,                                     // read only behind `if (ctx.customer && ctx.customer.tier)`
  "evidence": [
    "read in 37 rules, all `=== 'GOLD'|'SILVER'|'BRONZE'`",
    "trace samples: {GOLD: 0.41, SILVER: 0.5, BRONZE: 0.09}",
    "never written by any rule → pure input",
    "all reads presence-guarded → nullable"
  ],
  "confidence": 0.93,                                   // ≥ threshold → typed (no Gap)
  "provenance": { "stage": "ANALYZE", "analysis": "static+observed",
                  "ruleSnapshotHash": "sha256:…", "derivedAt": "2026-06-29T10:14:00Z" }
}
```

```java
// Generated by the context-model unit (target-architecture.md §2)
public enum Market { SG, MY, ID }
public enum Product { CreditCardGold, CreditCardPlatinum }
public enum CustomerTier { BRONZE, SILVER, GOLD }

public record Customer(@Nullable CustomerTier tier, String segment) {}

public record BillingContext(
        Market market,                 // input, non-null
        Product product,               // input, non-null
        BigDecimal balance,            // input decimal, non-null
        @Nullable Customer customer,   // nested, nullable input
        @Nullable BigDecimal lateFee,  // output, nullable until written
        @Nullable BigDecimal discount  // output, nullable until written
) {
    public BillingContext with(Consumer<Builder> mut) { /* copy-on-write builder */ }
}

// Edge only — the HashMap contract is preserved here and nowhere else:
BillingContext ctx = BoundaryAdapter.decode(legacyMap);   // dotted keys → nested records
Map<String,Object> out = BoundaryAdapter.encode(result);  // outputs → original dotted keys
```

Fields below the confidence threshold (e.g. a key with an unknown producer) stay
`Object customerRisk /* Gap G-7: source unknown */` until the Gap is resolved —
loud, typed-as-unknown, and tracked, exactly as `system-design.md` principle 6
requires.
