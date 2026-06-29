# Determinism & Conflict Resolution

The legacy engine's behavior depends on the **order** rules run in: each rule
mutates a shared `HashMap`, so a rule that writes `lateFee` after another rule that
also writes `lateFee` silently wins. That order is an emergent property of the DB
(`priority` field, then insertion order) — never an authored decision. The target
is a pipeline of pure Steps ordered **explicitly in code**. This contract is how
the **ANALYZE** stage (`rule-analyzer`, L1) surfaces the legacy order, separates
genuine order-sensitivity from accidental coincidence, and pins a single
deterministic order that golden-replay proves reproduces legacy output.

## 1. The PRECEDES data-dependency DAG

ANALYZE extracts each rule's `READS`/`WRITES` (per `node-types.md` `Effect`) and
builds a directed graph over `RawRule` nodes:

- For every `ContextKey` *k*, if rule **A** `WRITES` *k* and rule **B** `READS` *k*,
  add `A PRECEDES B {key: k, basis: "data-dep"}` (edge-types.md L1). B's input
  depends on A's output, so A must run first in any order-preserving lowering.
- Where two rules have no data dependency between them, **no** edge is added — they
  are order-independent and the pipeline may run them in any order (or in parallel).

This DAG is the skeleton of the target pipeline: a topological sort of `PRECEDES`
(computed at PLAN, `decomposition-ir.md` §3) becomes the fixed `List<Step>` order in
`target-architecture.md` §7. The DAG records data flow only; it does **not** yet
encode the legacy tie-break — that is layered on next.

## 2. Detecting write-conflicts → CONFLICTS_WITH

Two rules **conflict** when they both `WRITES` the same key *and* their guards are
**co-satisfiable** for at least one live `(market, product)`:

```
conflict(A,B,k)  ⇔  A WRITES k  ∧  B WRITES k  ∧  SAT( guard(A) ∧ guard(B) )
```

Satisfiability reuses the guard-DNF + interval/SMT check from
`applicability-and-segmentation.md` §2: hold each axis fixed and test the residual
symbolic predicate. When co-satisfiable, ANALYZE emits a
`CONFLICTS_WITH {key, resolution}` edge and a `Dependency {kind: "write-conflict"}`
finding. If the guards are provably disjoint (e.g. `market=='SG'` vs `market=='MY'`)
there is **no** conflict — each segment sees only one writer, and routing
(`target-architecture.md` §4) separates them cleanly.

## 3. The legacy order is the de-facto tie-breaker

When a key has multiple co-satisfiable writers, the old engine's output is whatever
the **last** writer set. "Last" is defined by the engine's evaluation order:

1. ascending `priority` (lower runs first; `priority` may be `null`);
2. then DB **insertion order** (the row sequence) as the stable secondary key.

ANALYZE reconstructs this total order from L0 metadata (`RawRule.priority`, row
ordinal) and records it as `PRECEDES {basis: "engine-order"}` edges **between the
conflicting writers only** — the loser precedes the winner. This is the authoritative
legacy precedence; it is treated as fact, not preference, because the oracle behaves
this way (`graph/ontology.md`: observed behavior is ground truth).

## 4. Genuine order-sensitivity vs commutative writes

Not every conflict matters. ANALYZE classifies each conflicting key:

| Class | Test | Consequence |
|-------|------|-------------|
| **commutative** | all writers are `kind: accumulate` with an associative+commutative op (sum, `max`, set-union), or all assign the *same* value/expr | order is irrelevant → fold into one Step, no pin needed |
| **order-sensitive** | at least two writers `assign` different values under co-satisfiable guards | output depends on order → **must** pin the legacy winner; `Dependency.severity = "warn"` |
| **last-writer-only** | one unconditional later writer overwrites all earlier writes of *k* before any read | earlier writers are `shadowed` → candidates for `DeadRule` (segmentation §4) |

Only **order-sensitive** keys require an explicit pinned resolution. Commutative
writes collapse safely; last-writer-only writes feed dead-rule detection. This
keeps the human-review surface (the pins) as small as the genuine ambiguity.

## 5. Pinning the order into a single generated Step

A resolved order-sensitive conflict on key *k* lowers to **one** deterministic Step
that bakes in the legacy precedence — never N steps racing to last-writer-wins:

```java
// generated for conflict on `discount`, legacy winner = R_10802 over R_10355
ctx = ctx.with(b -> b.discount(
    R_10802_applies(ctx) ? r10802Discount(ctx)
  : R_10355_applies(ctx) ? r10355Discount(ctx)
  : ctx.discount()));            // precedence order is fixed in code, documented
```

The pin is recorded back on the `CONFLICTS_WITH` edge as
`resolution: "last-writer"` with the winning GID, and the merged Step carries
provenance citing both rules. The `commonality-extractor` (L3) consults this when
merging clusters: it must preserve the pinned order in the merged algorithm or split
the cluster (`commonality-extraction.md` §5), and **never** merges across an
`unresolved` conflict.

## 6. Cycles & back-edges are blocking findings

If `PRECEDES` contains a cycle — rule A reads a key that rule B writes *and* B reads
a key A writes — there is no order-preserving topological sort. This contradicts the
target's forward-only data-flow guarantee (`target-architecture.md` §7) and is
emitted as a `Dependency {kind: "order-sensitive", severity: "blocking"}` plus a
`RAISES_QUESTION`. The narrower **back-edge** case — a rule reads a key written by a
rule that the legacy total order runs *later* — means the legacy engine read a stale
(prior-cycle or default) value; this is recorded with the observed legacy value from
traces and surfaced for review. Neither lowers to Java silently: a unit covering a
cyclic/back-edge rule cannot pass GENERATE until the cycle is broken or the stale-read
behavior is explicitly reproduced.

## 7. Unresolved conflicts BLOCK their units

Per `orchestration-state-machine.md` §5 and the IR invariants
(`decomposition-ir.md` §8), any `CONFLICTS_WITH` with `resolution: "unresolved"`
puts every `DecompositionUnit` that `COVERS` either writer into **BLOCKED**. The
unit cannot reach CUTOVER (it may not even reach VALIDATED if the conflict touches an
owned `compareKey`) until ANALYZE/PLAN pins the order. The block is loud and
specific: it names the key, the co-satisfiable segments, and the candidate legacy
winner, so a human (or the `characterize-first` playbook, `decomposition-ir.md` §4b)
can confirm the pin rather than guess.

## 8. Golden-replay confirms the pin

A pinned order is a **claim** about legacy behavior, and claims are proven against
the oracle (`equivalence-and-replay.md`). The validator builds the pinned Step and
replays the production trace corpus for the conflict's co-satisfiable segments
through Java, asserting the owned key matches the recorded legacy output key-by-key.
If the pin is wrong, traces that exercise both writers **diverge**, the validator
shrinks to a minimal diverging input, and the unit goes FAILED → re-plan with the
corrected precedence. Where the corpus never exercises both writers together,
**differential** generation (§4 of equivalence-and-replay) constructs an input
co-satisfying both guards and runs it through the live oracle to obtain the expected
winner — the pin is never accepted on static reasoning alone. A pin that survives
replay at zero divergence is the determinism guarantee made auditable.

## 9. Example — a CONFLICTS_WITH finding and its resolution

```jsonc
// L1 finding emitted by rule-analyzer during ANALYZE
{
  "edge": "CONFLICTS_WITH",
  "from": "billing-rules::RawRule::R_10355",   // priority 900, row 10355
  "to":   "billing-rules::RawRule::R_10802",   // priority 1300, row 10802
  "key": "discount",
  "class": "order-sensitive",
  "coSatisfiableSegments": ["SG/CreditCardGold", "SG/CreditCardPlatinum"],
  "legacyOrder": {
    "basis": "priority-then-insertion",
    "evaluatesFirst": "R_10355",        // lower priority runs first
    "winner": "R_10802",                // last writer under both guards
    "note": "both assign `discount` under guard market=='SG'; R_10802 (priority 1300) overwrites R_10355 (priority 900)"
  },
  "resolution": "unresolved",            // ⇒ BLOCKS DU covering either rule
  "severity": "warn",
  "provenance": { "stage": "ANALYZE", "analysis": "static",
                  "ruleSnapshotHash": "sha256:…", "confidence": 0.94 }
}
```

```jsonc
// Resolution recorded at PLAN after pin + golden-replay confirmation
{
  "edge": "CONFLICTS_WITH",
  "from": "billing-rules::RawRule::R_10355",
  "to":   "billing-rules::RawRule::R_10802",
  "key": "discount",
  "resolution": "last-writer",
  "pinnedWinner": "billing-rules::RawRule::R_10802",
  "loweredInto": "billing-rules::DecompositionUnit::DU-031",  // one Step, precedence baked in
  "confirmedBy": {
    "mode": "golden-replay + differential",
    "corpus": ["traces:SG/CreditCardGold", "traces:SG/CreditCardPlatinum", "generated:both-guards"],
    "compareKeys": ["discount"],
    "divergences": 0,
    "oracle": "old-engine@graaljs", "corpusHash": "sha256:…"
  },
  "provenance": { "stage": "PLAN", "analysis": "observed",
                  "ruleSnapshotHash": "sha256:…", "confidence": 0.99 }
}
```

The unit covering R_10355/R_10802 leaves BLOCKED only once `resolution` is
`last-writer` **and** `divergences: 0` — order-sensitivity converted into a single,
documented, replay-proven Step.
