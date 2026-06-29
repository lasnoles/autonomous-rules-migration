---
type: stage
title: "HARVEST — ingest the DB rule rows (L0)"
description: "Read the billing-rules rows from the DB snapshot into L0 RawRule / RuleSet / ContextKey nodes. 5,180 rules, 96 context keys, engine GraalJS."
status: COMPLETE
runId: run_2026_06_29_001
ruleSet: billing-rules
gid: billing-rules::Stage::HARVEST
tokens: 48100
tags: [stage, harvest, L0, ingest]
links: [stage-ANALYZE.md, ../index.md, ../log.md, ../tokens.md]
---

# Stage: HARVEST

The `rule-harvester` reads the rule set from a **read-only snapshot** of the DB and
materializes L0 graph facts. It does not interpret JavaScript — it captures rows
verbatim plus metadata, and pins the `ruleSnapshotHash` that every downstream fact
and parity claim is keyed by.

## What it did

- Read 5,180 rows from `RULE_DEFINITION` (the `billing-rules` set, `engine: graaljs`).
- Created one `RawRule` per row: `js`, `priority`, `marketTag`/`productTag`
  (recorded as **untrusted hints**), `enabled`, `[activeFrom, activeTo]`, `version`,
  `owner`, `lastFiredObserved` (from prod traces where available).
- Scanned the `js` for `ctx`/HashMap key accesses → 96 distinct `ContextKey` nodes
  (raw strings only; type/role resolved later in ANALYZE).
- Pinned the snapshot: `ruleSnapshotHash = sha256:a4f1c9…`. The same hash is loaded
  into the GraalJS oracle, so the oracle and the migration see identical rules.

## Key numbers (CANON)

| Metric | Value |
|--------|------:|
| Rules harvested | **5,180** |
| Context keys (raw) | **96** |
| Engine | GraalJS |
| Disabled at snapshot (`enabled=false`) | 64 |
| Rules with a non-null `priority` | 5,041 (139 fall back to insertion order) |
| `ruleSnapshotHash` | `sha256:a4f1c9…` |

## Notes

- `marketTag`/`productTag` are stored but **never trusted** for applicability — that
  is decided from guards in [SEGMENT](stage-SEGMENT.md). The disagreement between tag
  and guard is itself a deliverable (47 `TAG_MISMATCH` findings).
- The snapshot is immutable for the run; a resumed run re-uses cached L0 facts keyed
  by `ruleSnapshotHash` (no re-harvest).

## Links

- Next stage: [ANALYZE](stage-ANALYZE.md)
- Run log: [../log.md](../log.md) · Tokens: **48.1k** → [../tokens.md](../tokens.md)
