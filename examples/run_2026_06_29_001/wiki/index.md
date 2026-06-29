---
type: run
title: "billing-rules → deterministic Java — run_2026_06_29_001"
description: "Live STATUS front door for migrating the DB-stored GraalJS billing-rules engine (5,180 rules) into deterministic decomposed Java. All analysis stages COMPLETE; cutover in progress, 2 segments on Java."
status: EXECUTE
runId: run_2026_06_29_001
ruleSet: billing-rules
owner: min_than_zaw@msi-global.com.sg
environment: staged
gid: run::run_2026_06_29_001
tokens: 500343
tags: [run, billing-rules, rules-engine, graaljs, decision-table, strangler-fig, cutover]
links:
  - log.md
  - stages/stage-HARVEST.md
  - stages/stage-ANALYZE.md
  - stages/stage-SEGMENT.md
  - stages/stage-DECOMPOSE.md
  - stages/stage-PLAN.md
  - segments/segment-SG-CreditCardGold.md
  - segments/segment-MY-CreditCardGold.md
  - segments/segment-_-COMMON.md
  - units/DU-001.md
  - units/DU-021.md
  - units/DU-040.md
  - decisions/index.md
  - questions/index.md
  - gaps/index.md
  - tokens.md
---

# Run `run_2026_06_29_001` — billing-rules → deterministic Java

> **Progressive disclosure front door.** This page is both the live monitor
> (`STATUS.md`) and the permanent wiki index. Start here, then traverse down.
> It is a projection of the event stream — it agrees with
> [`../status.json`](../status.json) and [`../checkpoint.json`](../checkpoint.json)
> by construction (one transition = one event = one checkpoint = one wiki update).

| | |
|---|---|
| **Run** | `run_2026_06_29_001` |
| **Rule set** | `billing-rules` — 5,180 rules, DB table `RULE_DEFINITION`, engine **GraalJS** |
| **Status** | ◐ **EXECUTE** — wave 2/3 · 2 segments on Java, 1 shadowing |
| **Owner** | min_than_zaw@msi-global.com.sg |
| **Environment** | staged (Podman) |
| **Started** | 2026-06-29T10:00:02Z |
| **Updated** | 2026-06-29T12:00:00Z (elapsed 2h00m) |
| **Snapshot** | `ruleSnapshotHash` `sha256:a4f1c9…` · oracle `graaljs@sha256:b9c2e7…` |
| **Tokens** | 500,343 (in 402,110 / out 98,233) · ~$8.10 |

**Objective.** Replace the DB-stored JavaScript rules engine with **deterministic,
decomposed Java**: a typed `BillingContext`, a common core, and `market × product`
modules, proven equivalent to the old GraalJS engine by golden replay + differential
testing, cut over **one segment at a time** behind a routing flag with O(1) rollback.

---

## Headline metrics

| Metric | Value | Where |
|--------|------:|-------|
| Rules in DB | **5,180** | [HARVEST](stages/stage-HARVEST.md) |
| Decomposed (non-dead) into units | **4,870** | [PLAN](stages/stage-PLAN.md) |
| **Apply to (SG, CreditCardGold)** | **96** of 5,180 | [SEGMENT](stages/stage-SEGMENT.md) |
| Dead rules detected | **310** (288 `drop` / 22 `keep-uncertain`) | [SEGMENT](stages/stage-SEGMENT.md) |
| Live segments | **15** (+ `*/COMMON`) | [SEGMENT](stages/stage-SEGMENT.md) |
| Near-duplicate clusters | **41** → 9 decision tables | [DECOMPOSE](stages/stage-DECOMPOSE.md) |
| DecompositionUnits | **62** in 3 waves | [PLAN](stages/stage-PLAN.md) |
| Open Gaps | **1** (G-3, `customer.tier` source unknown) | [gaps/index.md](gaps/index.md) |
| Open questions | **0** | [questions/index.md](questions/index.md) |

> **The win, in one number.** A request for `(SG, CreditCardGold)` executes the
> common core (612 shared steps) **+ 96 applicable steps** — never the other ~5,000.
> The old engine ran *every* rule on *every* request. See
> [SEGMENT](stages/stage-SEGMENT.md).

---

## Stage progress

All five analysis stages are **COMPLETE**; the run is in **EXECUTE**, cutting over
segments behind the routing seam.

```
billing-rules                            EXECUTE  ▓▓▓▓▓▓▓░ wave 2/3   500.3k tok
├─ ✔ INTAKE     snapshot a4f1… · oracle graaljs@b9c2… reachable        0
├─ ✔ HARVEST    5,180 rules, 96 context keys                        48.1k
├─ ✔ ANALYZE    reads/writes/guards · 12 write-conflicts            91.4k
├─ ✔ SEGMENT    15 segments + */COMMON · 310 dead · 96→SG/Gold      27.3k
├─ ✔ DECOMPOSE  41 clusters → 9 decision tables (late-fee +8)       33.0k
├─ ✔ PLAN       62 units, 3 waves · approach gate APPROVED          91.2k
└─ ◐ EXECUTE    wave 2/3 — 2 java · 1 shadow · 12 old              209.3k
   GAPS: 1 open (G-3 customer.tier source unknown — non-blocking, +0.15 risk)
```

Per-stage detail: [HARVEST](stages/stage-HARVEST.md) ·
[ANALYZE](stages/stage-ANALYZE.md) · [SEGMENT](stages/stage-SEGMENT.md) ·
[DECOMPOSE](stages/stage-DECOMPOSE.md) · [PLAN](stages/stage-PLAN.md).

---

## Segment cutover scoreboard

The heart of the run: **how much traffic is off the old engine, and is anything
diverging.** `flag` is the seam's per-segment routing value —
`old` (oracle serves, no Java) · `shadow` (oracle serves, Java runs in parallel and
is compared) · `java` (Java serves). Cutover order is **ascending `trafficShare`**
(smallest blast radius first). Full board → [segments/index.md](segments/index.md).

| Segment | Applicable | Flag | Parity % | trafficShare | Shadow-green | Divergences |
|---------|-----------:|------|---------:|-------------:|--------------|------------:|
| [SG/CreditCardGold](segments/segment-SG-CreditCardGold.md) | **96** | 🟢 `java` | 100.00 | 0.04 | 24.0h/24h ✅ | 0 |
| SG/PersonalLoan | 73 | 🟢 `java` | 100.00 | 0.05 | 24.0h/24h ✅ | 0 |
| [MY/CreditCardGold](segments/segment-MY-CreditCardGold.md) | 91 | 🟡 `shadow` | 99.97 | 0.06 | 12.0h/24h | 0 |
| SG/CreditCardPlatinum | 101 | ⚪ `old` | — | 0.07 | — | — |
| MY/CreditCardPlatinum | 99 | ⚪ `old` | — | 0.08 | — | — |
| MY/PersonalLoan | 78 | ⚪ `old` | — | 0.09 | — | — |
| ID/CreditCardGold | 88 | ⚪ `old` | — | 0.10 | — | — |
| ID/CreditCardPlatinum | 94 | ⚪ `old` | — | 0.11 | — | — |
| ID/PersonalLoan | 81 | ⚪ `old` | — | 0.12 | — | — |
| SG/CreditCardGold+Loan combo | 112 | ⚪ `old` | — | 0.03 | — | — |
| MY/CreditCardGold+Loan combo | 108 | ⚪ `old` | — | 0.02 | — | — |
| ID/CreditCardGold+Loan combo | 103 | ⚪ `old` | — | 0.02 | — | — |
| SG/PlatinumBundle | 119 | ⚪ `old` | — | 0.01 | — | — |
| MY/PlatinumBundle | 116 | ⚪ `old` | — | 0.01 | — | — |
| ID/PlatinumBundle | 110 | ⚪ `old` | — | 0.01 | — | — |
| [`*/COMMON`](segments/segment-_-COMMON.md) | **612** | 🟢 `java` | 100.00 | — | 24.0h/24h ✅ | 0 |

**Live tally:** 2 segments on **Java**, 1 **shadowing** (green clock running),
12 still on the **old engine**. Parity overall **99.99%**. No open divergences.

---

## DecompositionUnits (load-bearing)

Full register → [units/index.md](units/index.md). 62 units total across 3 waves;
the table shows the ones this wiki documents in depth.

| Unit | Wave | Kind | Targets | Covers | Risk | State |
|------|------|------|---------|-------:|-----:|-------|
| [DU-001](units/DU-001.md) | W0 | `context-model` | `*/COMMON` | — | 0.12 | ✅ VALIDATED |
| [DU-021](units/DU-021.md) | W1 | `decision-table` | `*/COMMON` | **9** | 0.32 | 🟢 CUTOVER |
| [DU-040](units/DU-040.md) | W2 | `segment-module` | SG/CreditCardGold | 96 | 0.27 | 🟢 CUTOVER |

---

## Open gaps

Register → [gaps/index.md](gaps/index.md).

| Gap | Summary | Confidence | Status | Risk |
|-----|---------|-----------:|--------|------|
| [G-3](gaps/index.md#g-3) | `customer.tier` — producer/source unknown → typed placeholder | 0.30 | **OPEN (non-blocking)** | +0.15 |

G-3 does **not** block any cutover segment; the field is carried as an
`Object`-typed placeholder and the gap `RAISES_RISK` on every unit that reads it.

## Open questions (waiting on you)

**0 open** — the run is not waiting on anything. Register →
[questions/index.md](questions/index.md). Q-001 (MY late-fee promo R_7741) was
answered "drop it" at 10:24; Q-002 (`customer.tier`) was deferred to Gap G-3.

---

## Gate decisions

Every gate decision (auto / pause / block, approach gate, cutover) →
[decisions/index.md](decisions/index.md). The **post-plan approach gate** was
**APPROVED** at 10:48; the first cutover segment was chosen as
**SG/CreditCardGold** (lowest live-segment `trafficShare`, 0.04).

---

## Read-down

- **Stages** — [HARVEST](stages/stage-HARVEST.md) · [ANALYZE](stages/stage-ANALYZE.md) · [SEGMENT](stages/stage-SEGMENT.md) · [DECOMPOSE](stages/stage-DECOMPOSE.md) · [PLAN](stages/stage-PLAN.md)
- **Segments** — [SG/CreditCardGold (java)](segments/segment-SG-CreditCardGold.md) · [MY/CreditCardGold (shadow)](segments/segment-MY-CreditCardGold.md) · [`*/COMMON`](segments/segment-_-COMMON.md)
- **Units** — [DU-001](units/DU-001.md) · [DU-021](units/DU-021.md) · [DU-040](units/DU-040.md)
- **Tokens** — per-stage/unit/segment rollup → [tokens.md](tokens.md)
- **Log** — chronological state machine → [log.md](log.md)

## Machine artifacts

- Live machine status → [`../status.json`](../status.json)
- Resume checkpoint → [`../checkpoint.json`](../checkpoint.json)
- Environment topology → [`../environment.yaml`](../environment.yaml)
- Generated code → [`../generated/`](../generated/) (BillingContext, LateFeeStep, late-fee-rates.csv, SegmentRouter, parity-report)
