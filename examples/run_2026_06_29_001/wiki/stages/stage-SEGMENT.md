---
type: stage
title: "SEGMENT — applicability, partition & dead rules (L2)"
description: "Resolve each rule's applicability over Market×Product from its guard (not its tag), partition common vs specific, detect dead rules. Headline: only 96 of 5,180 rules apply to (SG,CreditCardGold); 310 dead; 47 TAG_MISMATCH findings."
status: COMPLETE
runId: run_2026_06_29_001
ruleSet: billing-rules
gid: billing-rules::Stage::SEGMENT
tokens: 27300
tags: [stage, segment, L2, applicability, dead-rules, tag-mismatch]
links: [stage-ANALYZE.md, stage-DECOMPOSE.md, ../segments/segment-SG-CreditCardGold.md, ../segments/segment-_-COMMON.md, ../index.md, ../log.md]
---

# Stage: SEGMENT

This is where the central problem — *every request runs every irrelevant check* —
is actually solved. The `segmentation-analyzer` computes, for each rule, the set of
`(market, product)` segments for which its **guard** is satisfiable, partitions the
rule set into a common core vs segment-specific modules, and proves which rules are
**dead**.

> Applicability is decided by the **guard**, not the DB `marketTag`/`productTag`.
> `applicable(rule) = { (m,p) ∈ Catalog | SAT(guard(rule) | market=m, product=p) }`.

## The headline finding

**Only 96 of 5,180 rules apply to (SG, CreditCardGold).** The other ~5,084 either
apply to a different segment, are common to all, or are dead. The old engine
evaluated all 5,180 on every SG/Gold request; the migrated engine runs the common
core (612 shared steps) **+ 96**. This sizes the whole win, per segment:

| Segment | Applicable | of 5,180 |
|---------|-----------:|---------:|
| **SG/CreditCardGold** | **96** | 1.9% |
| SG/PersonalLoan | 73 | 1.4% |
| MY/CreditCardGold | 91 | 1.8% |
| SG/CreditCardPlatinum | 101 | 1.9% |
| `*/COMMON` (apply to all) | 612 | 11.8% |
| … (15 live segments total) | 73–119 | — |

Full per-segment board → [../segments/index.md](../segments/index.md).

## Dead-rule detection (CANON)

**310 dead rules** detected, by convergent (static + trace) evidence:

| Kind | Count | Example |
|------|------:|---------|
| `unreachable` | 168 | guard `market=='ZZ'` — **retired market ZZ** not in the live catalog (e.g. `R_8842`) |
| `shadowed` | 71 | every key written is unconditionally overwritten by a later rule under a superset guard |
| `no-reader` | 38 | writes only an intermediate that feeds no output chain |
| `disabled` | 22 | `enabled=false` or outside `[activeFrom, activeTo]` |
| `expired` | 11 | 0 fires across the trace window **and** guard pins a value absent from live traffic |
| **Total** | **310** | **288 `drop` / 22 `keep-uncertain`** |

`drop` requires convergent evidence and passes the
`requireHumanFor: dead-rule-prune` gate; `keep-uncertain` rules are migrated as-is
and flagged (never silently removed). The 288 `drop`s are the only authorized
output differences from the oracle (see
[parity-report](../../generated/parity-report.md)).

## TAG_MISMATCH example (a deliverable, not just a check)

Where the DB tag disagrees with the computed applicable set, we emit a finding.
**47 `TAG_MISMATCH`** findings this run — they explain a lot of the legacy
confusion:

```
R_10472  "SG Gold late-fee surcharge"
  marketTag  = "GLOBAL"                       ← DB claims global
  productTag = "CreditCardGold"
  guard      = market=='SG' && product=='CreditCardGold'
  computed   = applicable to { (SG, CreditCardGold) } ONLY
  → TAG_MISMATCH: tagged GLOBAL but guarded to a single segment.
    Migrated as SG/CreditCardGold-specific (covered by DU-040), NOT as common core.
```

The reverse pattern is also common: rules tagged `SG` with **no** market guard (so
actually global) — 19 of the 47 are this "false-specific" shape, and they correctly
move into `*/COMMON`.

## Outputs (L2)

- 15 `Segment` nodes + the synthetic `*/COMMON`; `APPLIES_TO` edges with `always` flag.
- `PARTITIONED_AS` assignments (common vs specific).
- 310 `DeadRule` nodes + `DEAD` edges (verdict + evidence).
- 47 `TAG_MISMATCH` findings.
- Per-segment applicable counts + traffic shares → cutover-ordering input.

## Key numbers (CANON)

| Metric | Value |
|--------|------:|
| Live segments | **15** (+ `*/COMMON`) |
| Apply to (SG, CreditCardGold) | **96** |
| Common-core rules (`*/COMMON`) | **612** |
| Dead rules | **310** (288 drop / 22 keep-uncertain) |
| TAG_MISMATCH findings | **47** |
| Non-dead rules to decompose | **4,870** |

## Links

- Previous: [ANALYZE](stage-ANALYZE.md) · Next: [DECOMPOSE](stage-DECOMPOSE.md)
- The flagship segment: [SG/CreditCardGold](../segments/segment-SG-CreditCardGold.md)
- The common core: [`*/COMMON`](../segments/segment-_-COMMON.md)
- Tokens: **27.3k** → [../tokens.md](../tokens.md)
