---
type: stage
title: "ANALYZE — rule semantics & context schema (L1)"
description: "Parse each rule's JS to reads/writes/guards/effects, build the PRECEDES/CONFLICTS_WITH dependency facts, and infer the typed BillingContext schema. 12 write-conflicts, 3 dynamic guards → Gaps."
status: COMPLETE
runId: run_2026_06_29_001
ruleSet: billing-rules
gid: billing-rules::Stage::ANALYZE
tokens: 91400
tags: [stage, analyze, L1, context-schema, conflicts]
links: [stage-HARVEST.md, stage-SEGMENT.md, ../index.md, ../gaps/index.md, ../log.md, ../tokens.md]
---

# Stage: ANALYZE

The `rule-analyzer` parses each `RawRule`'s JavaScript into an AST and extracts what
the rule **reads, writes, and is guarded by**, the ordering/conflict dependencies
between rules, and the **typed context schema** that will replace the `HashMap`.

## What it did

- Parsed all 5,180 rules. **5,177 fully static**; **3 `dynamic`** (guard depends on a
  runtime-computed key or an external call) → each marked `dynamic` + a Gap, treated
  conservatively (applicable to all candidate segments) until resolved.
- Emitted `READS` / `WRITES` / `GUARDED_BY` edges and an `Effect` per write.
- Built the `PRECEDES` DAG (data-dependencies + engine evaluation order) and detected
  **12 `write-conflict`s** (two rules writing the same key under overlapping guards).
- Inferred the `BillingContext` schema: 96 raw keys → typed `ContextField`s with
  role (input / output / intermediate) and a confidence score.

## Conflicts (CANON)

| Resolution | Count | How |
|-----------|------:|-----|
| `last-writer` by engine-order | 10 | priority-then-insertion order pinned into a single deterministic step |
| `unresolved` → pinned at PLAN | 2 | the `discount` cluster (`R_4xxx`); routed to the `characterize-first` playbook to pin legacy order via golden replay before generating |

No conflict was left unresolved into GENERATE — the 2 `discount` conflicts gate their
units until [PLAN](stage-PLAN.md) pins the order.

## Context schema (excerpt)

| Field | Type | Role | Confidence | Note |
|-------|------|------|-----------:|------|
| `market` | `enum:Market` | input | 1.00 | segment axis |
| `product` | `enum:Product` | input | 1.00 | segment axis |
| `balance` | `decimal` | input | 0.97 | read numeric in 412 rules, never written |
| `lateFee` | `decimal` | output | 0.96 | written by the late-fee cluster, returned to caller |
| `customer.tier` | **`Object` (placeholder)** | unknown | **0.30** | producer/source unknown → **[Gap G-3](../gaps/index.md#g-3)** |

Unresolved type/role (`confidence < threshold`) raises a Gap rather than guessing —
`customer.tier` became **[G-3](../gaps/index.md)**.

## Key numbers (CANON)

| Metric | Value |
|--------|------:|
| Rules parsed (static) | **5,177** |
| `dynamic` rules → Gaps | **3** |
| Write-conflicts | **12** (10 resolved / 2 pinned later) |
| Typed context fields | **96** (1 placeholder: `customer.tier`) |

## Links

- Previous: [HARVEST](stage-HARVEST.md) · Next: [SEGMENT](stage-SEGMENT.md)
- The placeholder gap: [../gaps/index.md](../gaps/index.md)
- Tokens: **91.4k** → [../tokens.md](../tokens.md)
