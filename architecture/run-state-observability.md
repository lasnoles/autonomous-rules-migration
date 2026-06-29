# Run State, Resumability & Observability

How a human knows **where the migration is**, how the run **survives crashes and
resumes exactly where it left off**, how **token cost is tracked per step**, and —
the migration-specific imperative — how a **shadow divergence** is caught and
surfaced the moment it happens. This makes the autopilot operable: monitorable in
real time, resumable after any failure, accountable for its compute spend, and
loud the instant the Java drifts from the oracle.

## 1. The run state store (event-sourced + checkpoints)

State is **event-sourced**: every state-machine transition emits one immutable
event (`orchestration-state-machine.md` §4), and a **checkpoint** is the folded
current state. The event log is the source of truth; checkpoints are a cache for
fast resume and live status. One transition = one event = one checkpoint = one
wiki update — they cannot disagree.

Hierarchy: `run → stage → unit → step`, cross-cut by `segment`. Each level carries
position, status, input hashes, artifacts, parity, and **token usage**. The unit
machine lives inside the EXECUTE stage; segments are the cutover axis that the
checkpoint tracks independently (a unit can be CUTOVER for one segment while still
SHADOWING for another).

### Checkpoint schema

```jsonc
{
  "runId": "run_2026_06_29_001",
  "ruleSet": "billing-rules",
  "ruleSnapshotHash": "sha256:…",         // the exact rule rows being migrated
  "oracleImageDigest": "sha256:…",        // the GraalJS old-engine image serving as oracle
  "updatedAt": "2026-06-29T11:42:03Z",
  "stage": "EXECUTE",
  "stagesDone": ["INTAKE","HARVEST","ANALYZE","SEGMENT","DECOMPOSE","PLAN"],
  "status": "running",                    // running | needs-human | paused | blocked | complete | failed
  "openQuestions": [                      // blocking questions the run waits on (open-question-resolution §5)
    { "id": "Q-001", "status": "open", "blocks": ["billing-rules::Segment::SG/CreditCardGold"] }
  ],
  "openGaps": [
    { "id": "G-3", "category": "unknown-contextkey-source", "blocking": false, "raisesRiskBy": 0.15 }
  ],
  "units": {
    "DU-001": { "kind": "context-model", "state": "VALIDATED",
                "tokens": { "in": 38120, "out": 9044, "total": 47164 } },
    "DU-021": { "kind": "decision-table", "state": "SHADOWING", "segment": "SG/CreditCardGold",
                "parityPct": 99.97, "shadowGreenHours": 18.5,
                "tokens": { "in": 51002, "out": 12380, "total": 63382 } },
    "DU-040": { "kind": "segment-module", "state": "PAUSED",
                "reason": "requireHumanFor:segment-strategy",
                "tokens": { "in": 22110, "out": 5400, "total": 27510 } }
  },
  "segments": { /* the cutover scoreboard — see §5 status.json sketch */ },
  "tokens": { "in": 402110, "out": 98233, "total": 500343 },   // run rollup
  "cursor": { "event": 1487 }             // last folded event (resume point)
}
```

Checkpoints are written **after every transition** (atomic write + fsync), so the
worst-case loss is one in-flight step. An open blocking `Question` and every open
`Gap` are part of the checkpoint, so a killed-and-resumed run re-surfaces the same
pending questions, the same gaps, and the same per-segment cutover positions — none
of it is lost across a restart. When the last blocking question is answered,
`status` flips off `needs-human` and the blocked scope resumes from its checkpoint.

## 2. Resumability protocol

On (re)start with a `runId`:
1. Load the latest checkpoint; if absent/corrupt, **rebuild it by replaying the
   event log** from event 0 (event-sourcing guarantees this is lossless).
2. For each unit, resume from its persisted state. Because every skill is
   **idempotent and graph-backed**, re-entering a state re-uses cached, hash-valid
   outputs when inputs are unchanged (the L0–L5 graph carries `ruleSnapshotHash`
   per node) — no recomputation, no double-apply.
3. In-flight steps (started, not committed) are **re-run from their last
   checkpoint**, never resumed mid-step. A parity verdict is keyed by
   `{ruleSnapshotHash, oracleImageDigest, corpusHash, generatorSeed,
   recipeVersions, modelVersion?}` (`equivalence-and-replay.md` §7), so a resumed
   VALIDATE re-uses a still-valid verdict rather than re-proving.
4. **Cutover idempotency.** Each segment flag flip carries an idempotency key
   `(runId, segment, targetFlag)`, so a retried cutover never double-flips and a
   crash mid-flip resolves to a single deterministic flag value. The seam is the
   one durable side effect, and it is O(1) reversible.
5. Continue both machines. Token counters resume from the checkpoint and keep
   accumulating, so the rollup spans the whole run across restarts.

A run can be killed at any point and resumed with `migrate resume <runId>` with no
data loss, no duplicated side effects, and no segment left double-flipped.

## 3. Token accounting (per step)

Every LLM call is attributed to the (stage, unit, segment, step) it served,
recorded in the event, and folded into the checkpoint:

```jsonc
{ "ts":"…", "runId":"…", "ruleSet":"billing-rules", "stage":"EXECUTE",
  "unit":"DU-021", "segment":"SG/CreditCardGold", "step":"llm-fallback",
  "model":"claude-opus-4-8", "tokens":{"in":21044,"out":6231,"total":27275},
  "costEstimate": 0.41 }
```

Rollups are available at every level (**step → unit → stage → run**, and a
cross-cutting **per-segment** roll-up) and rendered in the monitor and the final
wiki (`tokens.md`). This answers "what did each unit cost?" and "what did proving
this segment cost?", and surfaces a runaway stage (e.g. an analyze loop fighting a
`dynamic` rule) early. Optional per-stage **token budgets** can pause a stage that
exceeds its ceiling — a gate, like risk.

## 4. Monitoring — recommended approach

> **Recommendation: a live, event-sourced "run console" backed by always-current
> artifacts.** One source of truth (the event stream) drives a CLI/TUI, a
> machine-readable `status.json`, and a human-readable `STATUS.md` — no log
> scraping, works headless/CI, and the same artifacts power resume and the wiki.
> The run-historian refreshes all three on every transition, so they never
> disagree.

### 4.1 Live console (primary)

`migrate watch <runId>` tails the event stream and renders a refreshing tree. The
top line is the migration's whole point: **how many segments are off the old
engine, and is anything diverging.**

```
run_2026_06_29_001  ● running  elapsed 2h04m  tokens 500.3k (~$8.10)
  billing-rules  snapshot a4f1…  oracle graaljs@b9c2…
  segments: 2 java · 1 shadow · 9 old   |   parity 99.99%   |   ⚠ 1 SHADOW DIVERGENCE
└─ ◐ EXECUTE  wave 2/3
   ├─ ✔ HARVEST   5,180 rules, 96 context keys              48.1k
   ├─ ✔ ANALYZE   reads/writes/guards · 12 conflicts        91.4k
   ├─ ✔ SEGMENT   11 segments + */COMMON · 318 dead rules   27.3k
   ├─ ✔ DECOMPOSE 41 clusters → 9 decision tables           33.0k
   ├─ ✔ PLAN      62 units, 3 waves                          91.2k
   └─ ◐ EXECUTE   wave 2/3
      ├─ ✔ DU-001  context-model              VALIDATED       47.2k
      ├─ ◐ DU-021  late-fee rate table        SHADOWING 18.5h  63.4k  parity 99.97%
      ├─ ⏸ DU-040  MY/CreditCardGold module   PAUSED (human)   27.5k
      └─ ⚠ DU-051  TH/Loan module             SHADOWING        14.0k  ⚠ DIVERGENCE
   SEGMENTS (cutover order, ascending trafficShare):
      SG/CreditCardGold  0.04  java    parity 100.00%
      SG/Loan            0.06  java    parity 100.00%
      MY/CreditCardGold  0.09  shadow  parity  99.97%   12.0h/24h green
      TH/Loan            0.11  shadow  parity  98.40%   ⚠ diverges on `interestAccrual`
      …
   GAPS: 1 open (G-3 customer.tier source unknown)
   ▶ AWAITING YOUR ANSWER (scope paused):
     Q-001  MY/CreditCardGold: is rule R_7741 (retired promo) intentionally still firing?
            answer: migrate answer run_2026_06_29_001 Q-001 "drop it"
```

It reads only the event stream, so it can attach to a running, paused, or finished
run and reconstruct the exact picture. **Open questions and shadow divergences
appear at the top** so you see immediately what the run is waiting on and where the
Java disagrees with the oracle.

### 4.2 `status.json` (machine) + `STATUS.md` (human)

Both are rewritten on every transition (so polling/CI and humans see the same
truth as the console). `STATUS.md` is the OKF bundle's live `index.md` —
monitoring and the wiki are the *same* artifact (`okf-run-wiki.md`).

The headline structure is the **segment cutover scoreboard**: each segment with its
flag (`old | shadow | java`), parity %, traffic share, shadow-green clock, and any
open divergence. Open questions are listed first when non-empty.

```jsonc
// status.json (excerpt)
{
  "runId": "run_2026_06_29_001",
  "ruleSet": "billing-rules",
  "ruleSnapshotHash": "sha256:a4f1…",
  "oracleImageDigest": "sha256:b9c2…",
  "status": "needs-human",                 // flips while a blocking question is open
  "stage": "EXECUTE",
  "parityOverall": 0.9999,
  "openQuestions": [
    { "id": "Q-001",
      "prompt": "MY/CreditCardGold: is rule R_7741 (retired promo) intentionally still firing?",
      "options": ["drop it (register DeadRule)", "preserve as-is"],
      "default": "preserve as-is",
      "blocks": ["billing-rules::Segment::MY/CreditCardGold"],
      "answerWith": "migrate answer run_2026_06_29_001 Q-001 \"<choice>\"",
      "raisedBy": "segmentation-analyzer", "askedAt": "2026-06-29T10:21:00Z" }
  ],
  "alerts": [
    { "kind": "SHADOW_DIVERGENCE", "segment": "TH/Loan", "unit": "DU-051",
      "compareKey": "interestAccrual", "divergenceRate": 0.016,
      "firstSeen": "2026-06-29T11:30:12Z", "wiki": "segments/segment-TH-Loan.md" }
  ],
  "segments": [
    { "segment": "SG/CreditCardGold", "flag": "java",   "trafficShare": 0.04, "parityPct": 100.00,
      "shadowGreenHours": 24.0, "applicableRules": 96,  "divergences": 0 },
    { "segment": "SG/Loan",           "flag": "java",   "trafficShare": 0.06, "parityPct": 100.00,
      "shadowGreenHours": 24.0, "applicableRules": 73,  "divergences": 0 },
    { "segment": "MY/CreditCardGold", "flag": "shadow", "trafficShare": 0.09, "parityPct": 99.97,
      "shadowGreenHours": 12.0, "applicableRules": 88,  "divergences": 0 },
    { "segment": "TH/Loan",           "flag": "shadow", "trafficShare": 0.11, "parityPct": 98.40,
      "shadowGreenHours": 0.0,  "applicableRules": 104, "divergences": 1 },
    { "segment": "*/COMMON",          "flag": "java",   "trafficShare": null, "parityPct": 100.00,
      "shadowGreenHours": 24.0, "applicableRules": 612, "divergences": 0 }
  ],
  "tokens": { "in": 402110, "out": 98233, "total": 500343 },
  "cursor": { "event": 1487 }
}
```

`flag` is the seam's per-segment routing value (`decomposition-ir.md` §4): `old`
(oracle serves, no Java), `shadow` (oracle serves, Java runs in parallel and is
compared), `java` (Java serves, oracle may shadow for the trailing window).
`STATUS.md` renders the same scoreboard as a table plus a top **## Open questions
(waiting on you)** section and a **## Divergence alerts** section.

### 4.3 Push alerts

A new **open blocking `Question`**, transitions to `PAUSED`, `BLOCKED`,
`NEEDS_HUMAN`, `ROLLED_BACK`, or `FAILED`, **and any `SHADOW_DIVERGENCE`** fire a
notification (Slack/email/webhook) with the reason and a deep link to the OKF page.

The **shadow divergence alert is the migration-specific signal** and the loudest
one: when a shadowing or freshly-cut-over segment produces an output that differs
from the oracle on a `compareKey` it owns, the run emits a divergence alert with
the diverging input(s), the key, the expected (oracle) vs actual (Java) value, and
the segment's flag. A divergence on a `shadow` segment keeps it SHADOWING and
resets its green clock; a divergence on a `java` segment triggers `ROLLED_BACK`
(flip to `old`, O(1)) and alerts immediately. The *only* non-alerting output
difference is an authorized one matching a registered `DeadRule` with verdict
`drop` (`equivalence-and-replay.md` §5).

### 4.4 Optional web dashboard

A thin web app subscribing to the same event stream gives multi-run overview,
per-segment parity/divergence history, token/cost charts, and gap/risk drill-down.
It adds no new source of truth — just another renderer of the event log.

### Why this design

- **One source of truth** (event log) → console, status files, dashboard, resume,
  and wiki can never disagree; the run-historian projects all of them per
  transition.
- **Event-sourced** → attach/replay anytime; survives crashes; lossless resume.
- **Headless-friendly** → `status.json` for CI gating, `STATUS.md` for humans.
- **Cutover-aware** → the segment scoreboard makes "how much traffic is on Java,
  and is it diverging" the first thing you see.
- **Already the wiki** → no separate reporting step; the live view *is* the
  permanent record.

## 5. Invariants

- A checkpoint is written after every transition; the event log can always rebuild
  it.
- Resume causes no recomputation of unchanged work, no duplicated side effects, and
  no double-flipped segment (idempotency key per `(runId, segment, targetFlag)`).
- Every LLM call is attributed to a (stage, unit, segment, step) and counted.
- The monitor reflects state within one transition of reality.
- Every shadow divergence is surfaced and alerted the moment it is observed; a
  `java` segment that diverges is rolled back to `old` before the next request and
  the rollback is itself an event/alert.
- A run never reaches COMPLETE with an open blocking Question or an open divergence
  on a cutover segment (`orchestration-state-machine.md` §6).
