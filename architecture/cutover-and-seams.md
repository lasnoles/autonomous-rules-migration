# Cutover & Seams — the Strangler-Fig Analog

The legacy DB engine and the new Java engine **coexist**. They are not swapped in a
big bang; the old engine keeps serving until each `(market, product)` segment has
been proven equivalent on real traffic, then that one segment — and only that one —
is flipped to Java. This document defines the **seam** that makes coexistence,
incremental cutover, and instant rollback possible.

The seam here is the rules-migration analog of the modernization project's
strangler-fig / `seam-extraction`: a single indirection point in front of the old
engine, behind which the new implementation is grown segment by segment.

## 1. The seam: `RuleEngineFacade.evaluate(ctx)`

Every caller that used to reach the old engine now calls **one** method:

```java
// com.acme.billing.legacy.RuleEngineFacade  — the only entry point
public Map<String,Object> evaluate(Map<String,Object> legacyMap) {
    BillingContext ctx = BoundaryAdapter.decode(legacyMap);       // typed at the edge
    Route route = routing.routeFor(ctx.market(), ctx.product());  // per-segment flag
    return switch (route) {
        case OLD    -> oldEngine.evaluate(legacyMap);             // GraalJS, the oracle
        case JAVA   -> BoundaryAdapter.encode(javaEngine.run(ctx));
        case SHADOW -> shadowCompare(legacyMap, ctx);             // old serves, java compared
    };
}
```

- The caller contract is **unchanged**: `Map<String,Object>` in, `Map<String,Object>`
  out. The `BoundaryAdapter` (`target-architecture.md` §2) is the only place the
  legacy HashMap meets the typed `BillingContext`.
- The facade is the seam's `boundary` (`decomposition-ir.md` §4,
  `SEAM-routing.boundary = "RuleEngineFacade.evaluate(ctx)"`). It lives in the
  generated `legacy/` package (`target-architecture.md` §8).
- The seam never decides behavior — it decides only *which engine produces it*. All
  behavior lives in the old engine or the generated Java; the facade is pure routing.

## 2. The per-segment routing flag

Routing is keyed by `(market, product)` — the same axis the whole migration is
partitioned on (`applicability-and-segmentation.md`). Each segment carries one of
three values; `*/COMMON` is not routable (it is part of every Java pipeline, never
served alone).

```jsonc
// routing-flags.jsonc  — the live per-segment routing state (one row per Segment)
// values: "old" (default) | "shadow" (old serves, java compared) | "java" (cut over)
{
  "ruleSet": "billing-rules",
  "ruleSnapshotHash": "sha256:…",          // routing is valid only for this snapshot
  "default": "old",                         // any segment not listed routes to old
  "segments": [
    // ── cut over: smallest blast radius first (ascending trafficShare) ───────────
    { "market": "SG", "product": "CreditCardGold", "route": "java",   "trafficShare": 0.04,
      "shadowGreenHours": 36, "lastDivergenceAt": null, "cutoverAt": "2026-06-22T09:00Z",
      "trailingShadow": true },              // java serves, old shadows behind it
    { "market": "MY", "product": "CreditCardGold", "route": "java",   "trafficShare": 0.07,
      "shadowGreenHours": 28, "lastDivergenceAt": null, "cutoverAt": "2026-06-24T11:00Z",
      "trailingShadow": true },
    // ── shadowing: java built + validated, compared live, not yet serving ────────
    { "market": "ID", "product": "CreditCardGold", "route": "shadow", "trafficShare": 0.11,
      "shadowGreenHours": 9,  "lastDivergenceAt": "2026-06-28T02:14Z", "cutoverAt": null,
      "trailingShadow": false },
    // ── not started: still 100% on the old engine ───────────────────────────────
    { "market": "SG", "product": "CreditCardPlatinum", "route": "old", "trafficShare": 0.31,
      "shadowGreenHours": 0,  "lastDivergenceAt": null, "cutoverAt": null,
      "trailingShadow": false }
  ]
}
```

The flag table is a projection of graph facts, not a hand-edited file: `route`
mirrors each `Segment.status` (`node-types.md`: `pending|shadowing|cutover|
rolledback`) and `trafficShare` comes from L2. The orchestrator owns it in the state
store (`system-design.md` §4) and the OKF wiki renders it.

## 3. The facade decision (ascii)

```
                 RuleEngineFacade.evaluate(legacyMap)
                              │
                  BoundaryAdapter.decode → BillingContext ctx
                              │
                  routing.routeFor(market, product)
                              │
        ┌─────────────────────┼──────────────────────────┐
        ▼                     ▼                           ▼
     route=old           route=shadow                 route=java
        │                     │                           │
        │            ┌────────┴─────────┐                 │
        ▼            ▼                  ▼                  ▼
   old engine    OLD ENGINE        java engine       java engine
   (GraalJS)     (serves resp)     (run in parallel)  (serves resp)
        │            │                  │                  │
        │            │   compare key-by-key (compareKeys)  │  (+ trailing shadow:
        │            │   ── equal? log green               │   old engine runs in
        │            │   ── differ? alert + stream to wiki │   parallel, compared,
        │            │            (NEVER cuts over on red) │   never served)
        ▼            ▼                                      ▼
   return out    return OLD out                       return java out
                  (user sees old)                      (user sees java)
```

The only path that changes what the user sees is the `old → java` flip. `shadow` is
invisible to users (old always serves); `java` with `trailingShadow` is also
invisible to the comparison (java serves, old is the silent shadow). This is the
safety net from `equivalence-and-replay.md` §6.

## 4. Three phases per segment

A segment moves through exactly three observable phases. They map 1:1 onto the unit
machine (`orchestration-state-machine.md` §2) for that segment's `segment-module`
unit and onto the cutover gate (`decomposition-ir.md` §5).

| Phase | Flag | Who serves | What runs in parallel | Exit condition |
|-------|------|-----------|----------------------|----------------|
| **1. Shadow** | `shadow` | old engine | java, compared live key-by-key | `requireShadowGreenHours` (default 24) at `maxDivergenceRate = 0.0` |
| **2. Cutover** | `java` | **java engine** | — (the flip itself) | the flag flip commits; idempotent |
| **3. Trailing-shadow** | `java` + `trailingShadow` | java engine | **old engine**, compared live | trailing window clean → drop the shadow; any divergence → instant rollback |

- **Shadow** proves the Java is correct on *this segment's real traffic* before it
  ever serves a user. The shadow comparison reuses the differential comparator from
  `equivalence-and-replay.md` §5 (same `compareKeys`, same `tolerance`).
- **Cutover** is the single flag flip `shadow → java`. No code deploys, no caller
  changes — the deploy already happened when the Java landed behind the seam
  default-off.
- **Trailing-shadow** keeps the *old engine* running as a silent oracle *after*
  cutover, so a regression that only shows on traffic the shadow window missed is
  caught and rolled back with evidence, not guesswork. When the trailing window is
  clean, the old engine can stop being invoked for that segment.

## 5. Cutover ordering — ascending `trafficShare`

Segments cut over **smallest blast radius first**. The orchestrator sorts
SHADOWING-ready segments by ascending `Segment.trafficShare` (L2, `node-types.md`)
and flips them in that order, exactly as `orchestration-state-machine.md` §3
specifies for waves.

```
cutover order = sort(segments, by ascending trafficShare)
  SG/CreditCardGold     0.04   ← first  (prove the machinery on a quiet segment)
  MY/CreditCardGold     0.07
  ID/CreditCardGold     0.11
  …
  SG/CreditCardPlatinum 0.31   ← last   (highest traffic, only after machinery proven)
```

Rationale: the riskiest (highest-traffic) segments cut over **last**, after the
facade, the shadow comparator, the boundary adapter, and the rollback path have all
been exercised in production on low-traffic segments. A bug in the seam itself
surfaces on 4% of traffic, not 31%.

## 6. Rollback is O(1): flip the flag to `old`

There is no code revert, no redeploy, no database restore. Rollback is one write to
the routing flag:

```
rollback(segment) :  routing-flags[segment].route = "old"
```

- Triggered automatically on **post-cutover divergence** (the unit machine
  `→ ROLLED_BACK` transition, `orchestration-state-machine.md` §2/§5) — the trailing
  shadow or a monitoring divergence alert detects Java ≠ old engine and the
  orchestrator flips the segment back. The old engine, still loaded with the same
  `ruleSnapshotHash`, immediately reclaims that segment's traffic.
- Triggered manually anytime by setting the flag — the same O(1) operation.
- The Java code stays in place (it just stops being routed to), so a fixed unit can
  be re-validated and re-shadowed without re-generating.
- This is the `decomposition-ir.md` §4 `rollback: "flip-segment-to-old"` and the IR
  invariant "cutover is O(1) and reversible … never a code revert" (§8).

Because the old engine never goes away while any segment is non-terminal, rollback
always has a correct fallback. The two engines coexisting (§7) is what *makes*
rollback free.

## 7. Coexistence of the old DB engine and the new Java engine

Throughout the migration both engines are live behind the one facade:

- The **old DB engine** (GraalJS, loaded from the rule DB snapshot at
  `ruleSnapshotHash`) runs in the `devops`-provisioned oracle container
  (`equivalence-and-replay.md` §1, `integration-and-environments.md`). It serves
  every `old` and `shadow` segment and silently shadows every `trailing-shadow`
  segment.
- The new **Java engine** (the generated common core + per-segment modules +
  decision tables, `target-architecture.md`) serves every `java` segment and runs in
  parallel for every `shadow` segment.
- Both consume the **same input** (`legacyMap` → `BillingContext` via the one
  `BoundaryAdapter`) and produce the **same output shape** (`Map<String,Object>`), so
  the comparator can diff them key-by-key.
- They are pinned to the **same `ruleSnapshotHash`**: the Java was generated from
  that snapshot and the oracle is loaded with that snapshot. A snapshot drift
  invalidates the routing table (the `routing-flags.jsonc` header records the hash)
  and forces a re-harvest — never a silent compare against a moved target.

Coexistence ends only at COMPLETE, when every live segment is `java` with a clean
trailing window and the old engine is no longer routed to (it may still be kept for
audit replay).

## 8. How the seam is generated

The seam is not hand-written — it is a planned `DecompositionUnit` like any other,
of kind **`router`** (`decomposition-ir.md` §2.1), plus the facade it dispatches
through:

- The planner emits a `router` unit in **W0** (`decomposition-ir.md` §3) — the
  foundation wave, alongside `context-model`. It `GUARDED_BY_SEAM → SEAM-routing`
  (`edge-types.md` L4) and depends on nothing, so it lands first.
- The `router` unit's `Step`-free output is two artifacts:
  1. `SegmentRouter` — the static dispatch table `(market,product) → Pipeline`,
     built at GENERATE from the L2 `APPLIES_TO` facts (`target-architecture.md` §4).
  2. `RuleEngineFacade` — the seam itself, wrapping `SegmentRouter` with the
     three-way `old | shadow | java` routing flag and the `BoundaryAdapter` calls.
- Every `segment-module` / `segment-strategy` / `common-step` unit
  `GUARDED_BY_SEAM → SEAM-routing` and so lands **behind** the facade, default-off
  (`default: "old"`). Generating a segment's Java does **not** route traffic to it;
  only the flag flip does. This is the strangler-fig property: new code is grown
  behind the seam invisibly, then exposed one segment at a time.

The `router` unit reaches `VALIDATED` (not `CUTOVER`) like other non-routing
foundation units — it is exercised the moment the first segment enters `shadow`.

## 9. Idempotent flag flips on resume

A run can be killed mid-cutover and resumed; the seam must never double-flip or
re-serve. Per `orchestration-state-machine.md` §7 ("cutover uses per-segment
idempotency so a flag is never double-flipped"):

- A flip is a **declarative state assertion**, not an increment: "segment X *should
  be* `java`". Re-applying `route=java` to a segment already at `java` is a no-op.
- Each flip is keyed by `(runId, segment, ruleSnapshotHash, targetRoute)`. On resume
  the orchestrator reads the current routing flag, compares it to the intended
  state from the latest checkpoint/event, and only writes the delta.
- The flip emits **one event** (`orchestration-state-machine.md` §4); replaying the
  event stream to rebuild state yields the same final routing table regardless of
  how many times resume runs.
- Rollback is equally idempotent: `route=old` re-applied is a no-op. A segment can
  therefore be safely re-flipped forward after a fix without any "stuck half
  cutover" state.

Result: kill-anytime, resume-anywhere, with no duplicate side effects on the routing
seam — the same guarantee the rest of the run machine provides.

## 10. Invariants

- The facade routes; it never computes behavior. All output comes from the old
  engine or the generated Java, never from the seam.
- `default` is always `old`: an unlisted or unknown segment is served by the old
  engine, never by half-built Java.
- A segment reaches `java` only after `requireShadowGreenHours` at zero divergence
  (`decomposition-ir.md` §5 cutover gate); never flip on red.
- Cutover order is strictly ascending `trafficShare`.
- Rollback is a single flag write to `old` — O(1), no code change, always available
  while the old engine coexists.
- Old and new engines share one `ruleSnapshotHash`; a snapshot drift invalidates the
  routing table and forces re-harvest.
- Flag flips are idempotent and event-sourced; resume never double-flips.
