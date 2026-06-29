# Operator Guide

For the human driving the autopilot: how to start a migration, watch where it is,
answer its questions, approve/redirect it, resume it after a crash, cut a segment
over, and roll one back. The `migrate` commands below are the operator interface to
the system described in `architecture/` — one verb per thing you'll actually do.

> Mental model: **you write the intent, it runs the gated pipeline, and it cuts a
> segment over to Java only after that segment matches the old engine on real
> traffic.** It resolves what it safely can on its own (`SOURCES_OF_TRUTH.md`,
> `architecture/open-question-resolution.md`) and stops to ask only when it must —
> and when it does, it tells you exactly what to type. The two signals you live by
> are **open questions** (it's waiting on you) and **shadow divergences** (the Java
> disagrees with the oracle).

---

## 1. Start a run

1. Copy the intent template and fill it in:
   ```
   cp input/target-spec.md input/billing-2026q3.md
   # edit: ruleSource + jsEngine, the Market×Product catalog, traces + oracle,
   #       output keys to preserve, authorized dead-rule drops, autonomy, environment
   ```
   The fields that most change behavior:
   - `ruleSource.ruleSets`, `ruleSource.ruleDb` (READ-ONLY), `ruleSource.jsEngine`
   - **`catalog`** — the live `markets × products` minus `exclude`; this *is* the
     segment universe (the cutover axis). Guards decide real applicability against it.
   - `traces` + `oracle` — the corpus and the old-engine image the run proves against
   - §3 **behavior to preserve** — the output keys that become each unit's `compareKeys`
   - §4 **allowed behavior changes** — the only authorized divergences (dead-rule drops)
   - `autonomy.autoApplyCeiling` / `blockAbove` / `requireHumanFor` / `approachGate`
   - `autonomy.requireShadowGreenHours` / `maxDivergenceRate` — the cutover bar
   - `run.environment` — `dry-run` | `shadow` | `cutover` (§2)

2. Launch:
   ```
   migrate start input/billing-2026q3.md
   # → prints a runId, e.g. run_2026_06_29_001
   ```

**Always do a `dry-run` first** — it harvests, segments, decomposes, plans, generates,
and validates against the oracle and **touches no routing seam or segment flag**, so
you can review the decomposition and the parity evidence before anything is shadowed.

---

## 2. Environments (how far it's allowed to go)

| `environment` | What it does | Touches the seam? |
|---------------|--------------|-------------------|
| `dry-run` | harvest → analyze → segment → decompose → plan → generate → validate against the oracle only | no |
| `shadow` | land Java behind the seam at `flag=shadow`; old engine still serves; compare live | flag = `shadow` only |
| `cutover` | allow per-segment flips to `flag=java` after a segment is shadow-green | yes (gated, per segment) |

The flag is per `(market, product)`: `old` (oracle serves, no Java) → `shadow`
(oracle serves, Java runs in parallel and is compared) → `java` (Java serves, oracle
may shadow for a trailing window so rollback stays instant).

---

## 3. Watch where it is

Three views of the **same** source of truth (the event stream) — they never disagree
(`architecture/run-state-observability.md`):

```
migrate watch <runId>      # live console (segments scoreboard → stages → units, tokens, gaps, questions)
migrate status <runId>     # one-shot status (prints status.json summary)
```

The **top line is the whole point of the migration**: how many segments are off the
old engine, the overall parity %, and whether anything is diverging:

```
run_2026_06_29_001  ● running  elapsed 2h04m  tokens 500.3k (~$8.10)
  segments: 2 java · 1 shadow · 9 old   |   parity 99.99%   |   ⚠ 1 SHADOW DIVERGENCE
```

- **`STATUS.md`** = the OKF wiki's `wiki/<runId>/index.md` — human-readable, refreshed
  every transition. The segment cutover scoreboard is the heart of it. Open it in any
  Markdown viewer.
- **`status.json`** — machine-readable mirror for CI/scripts (per-segment flag, parity,
  shadow-green clock, `openQuestions`, divergence `alerts`).
- Symbols: `✔` done · `◐` running · `⏸` paused (needs you) · `⚠` diverging · `✖` failed.

Alerts fire on `PAUSED` / `BLOCKED` / `NEEDS_HUMAN` / `ROLLED_BACK` / `FAILED`, on any
**new open question**, and — the migration-specific one — on any **`SHADOW_DIVERGENCE`**,
each with a deep link to the relevant wiki page.

---

## 4. Read the segment cutover scoreboard

This is the page you open to answer *"what is on Java, and is it safe to move more?"*
(`migrate watch`, `STATUS.md` → `wiki/<runId>/segments/index.md`):

```
SEGMENTS (cutover order, ascending trafficShare):
  SG/CreditCardGold  0.04  java    parity 100.00%   96 rules
  SG/Loan            0.06  java    parity 100.00%   73 rules
  MY/CreditCardGold  0.09  shadow  parity  99.97%   12.0h/24h green
  TH/Loan            0.11  shadow  parity  98.40%   ⚠ diverges on `interestAccrual`
  */COMMON           —     java    parity 100.00%  612 rules
```

Read each row as: **flag** (old/shadow/java) · **trafficShare** (cutover order) ·
**parity %** vs the oracle · the **shadow-green clock** (how long it's matched, vs the
`requireShadowGreenHours` bar) · **applicable rule count** (the win: e.g. 96 of 5,180).
A segment is ready to cut over when its flag is `shadow`, parity is 100%, and the green
clock has reached the bar at zero divergence.

---

## 5. Answer its questions (it waits for you)

When the agent can't safely resolve something (or your `questionPolicy` says to ask),
it **raises a blocking Question, shows it at the top of the status file, pauses the
dependent scope, and waits** — it will not guess past it
(`architecture/open-question-resolution.md`). Other segments keep moving.

```
migrate status <runId>                                   # open questions are listed first
migrate answer <runId> Q-001 "drop it (register DeadRule)"
```

A typical question and the line it prints for you:

```
▶ AWAITING YOUR ANSWER (scope paused):
  Q-001  MY/CreditCardGold: is rule R_7741 (retired promo) intentionally still firing?
         answer: migrate answer run_2026_06_29_001 Q-001 "drop it"
```

Your answer is **authoritative Intent** — it overrides any assumption — and the blocked
scope resumes from its checkpoint. You can also answer by filling the missing spec
field directly (e.g. add the drop to §4 of your spec). Tune how often you're asked via
`autonomy` — a `dynamic` guard or unknown context-key source the agent *can* resolve
becomes a placeholder + Gap rather than a question.

---

## 6. Approve, redirect, or reject gates

You see four kinds of gate as a run proceeds:

| Gate | When | What you do |
|------|------|-------------|
| **Approach gate** (post-PLAN) | a non-default playbook was chosen (e.g. `characterize-first` for a conflict cluster) and `approachGate=review` | review the proposed approach, then `migrate approve <runId> approach` (or adjust the spec and re-plan) |
| **Risk pause** (`PAUSED`) | risk in the middle band, or `kind ∈ requireHumanFor` (`dead-rule-prune`, `segment-strategy`, `llm-fallback-generated`) | review the unit's wiki page, then `migrate approve <runId> <DU-id>` or `migrate reject <runId> <DU-id> "reason"` |
| **Dead-rule-prune approval** | a `DeadRule` with `verdict: drop` is about to be excluded from generation | review the evidence (static + trace) in `wiki/<runId>/dead-rules/`, then `migrate approve <runId> <DU-id>` — this is the *only* authorized output change |
| **Shadow-green → cutover** | a shadow segment has met the green-hours bar at zero divergence | `migrate cutover <runId> <market>/<product>` to flip it to `java` (§8) |

A `BLOCKED` unit (risk ≥ `blockAbove`, or an unresolved write-conflict) needs a *plan
change*, not just approval: adjust the spec/constraints and `migrate resume <runId>`
(it re-plans the offending unit). Review the unit page
(`wiki/<runId>/units/<DU>.md`) — it shows what the unit covers, the parity report,
risk factors, and rollback — before approving.

---

## 7. Shadow divergences (the signal that matters most)

A **`SHADOW_DIVERGENCE`** means the Java produced a different output than the oracle on
a `compareKey` a unit owns. It is the loudest alert and it gates cutover.

```
⚠ SHADOW_DIVERGENCE  TH/Loan  DU-051  key `interestAccrual`  rate 0.016
  → wiki/<runId>/divergences/div-TH-Loan-interestAccrual.md
```

How to respond:
- **On a `shadow` segment:** it stays SHADOWING, its green clock **resets to zero**,
  and the diverging input is captured. Open the `divergences/*.md` page — it shows the
  minimal failing input, the oracle value vs the Java value, and whether it's a real
  defect or an authorized dead-rule drop. The autopilot re-plans/re-generates (often
  the extractor missed a legacy write-order — see the worked example in
  `SOURCES_OF_TRUTH.md` §4). **Do not cut over a diverging segment.**
- **On a `java` segment:** the run **automatically rolls it back to `old`** before the
  next request (O(1)) and alerts — no action needed to be safe; then investigate.
- **The one non-alerting difference** is an output change that matches a registered
  `DeadRule` with verdict `drop` — an authorized drop, not a defect.

---

## 8. Cut a segment over

When the scoreboard shows a segment `shadow` + parity 100% + green clock ≥ the bar:

```
migrate cutover <runId> SG/CreditCardGold       # flip that segment's flag to java
```

Cutover is gated: the command refuses if the segment hasn't held shadow-green for
`requireShadowGreenHours` at `maxDivergenceRate=0.0`. Cut over in **ascending traffic
share** (the scoreboard order) — smallest blast radius first. After the flip, the
oracle keeps shadowing for a trailing window so rollback stays instant.

---

## 9. Roll back

Regressions roll back automatically (a post-cutover divergence flips the segment to
`old` before the next request). To roll a segment back manually:

```
migrate rollback <runId> SG/CreditCardGold      # flip the segment's flag back to old
```

Rollback is **O(1)** — a flag flip at the `RuleEngineFacade` seam, never a code
revert — and idempotent (a segment is never double-flipped). The old engine reclaims
the segment immediately and the failure is fed back to the planner for re-strategy.

---

## 10. Resume after a crash / interruption

```
migrate resume <runId>
```

Loads the last checkpoint (or replays the event log) and continues each unit and each
segment from where it stopped. Guarantees: **no recompute of unchanged work** (a still-
valid parity verdict is reused, keyed by `ruleSnapshotHash`/`corpusHash`/seed), **no
duplicate side effects, no double-flipped segment** (idempotency key per
`(runId, segment, targetFlag)`), tokens keep accumulating, and open questions/gaps and
per-segment cutover positions re-surface intact. You can kill a run at any point and
resume with no data loss (`architecture/run-state-observability.md` §2).

---

## 11. Command cheat-sheet

| Command | Does |
|---------|------|
| `migrate start <spec>` | start a run from `input/<run>.md` |
| `migrate watch <runId>` | live console (segment scoreboard, stages, units, questions, divergences) |
| `migrate status <runId>` | one-shot status (prints `status.json` summary) |
| `migrate answer <runId> <Q-id> "…"` | answer a blocking question (unblocks the scope) |
| `migrate approve <runId> <gate>` | clear a gate — `<gate>` = `approach`, a `DU-id`, or a dead-rule unit |
| `migrate resume <runId>` | resume after a stop/crash, or re-plan after a spec change / BLOCKED unit |
| `migrate cutover <runId> <market>/<product>` | flip a shadow-green segment to `java` |
| `migrate rollback <runId> <market>/<product>` | flip a segment back to `old` (O(1)) |
| `migrate status <runId>` | current stage, scoreboard, open questions, divergence alerts, tokens |

---

## 12. A typical session

1. `dry-run` the spec; open `wiki/<runId>/index.md` and `segments/index.md` to review
   the derived decomposition — the common-core/segment split, the decision tables, the
   proposed dead-rule drops, and the per-segment applicable-rule counts (the win).
2. Answer any questions (`migrate status` → `migrate answer`) and clear the **approach
   gate** if a non-default playbook was chosen (e.g. `characterize-first` on a
   write-conflict cluster). Approve the **dead-rule-prune** units after reading their
   evidence.
3. Re-run in `shadow`; `migrate watch` it and keep an eye on the scoreboard's parity
   column and any `SHADOW_DIVERGENCE` alerts. Let the autopilot re-plan/re-generate any
   diverging unit until its segment is parity 100%.
4. As each segment reaches green-hours at zero divergence, `migrate cutover` it — in
   ascending traffic-share order. If anything regresses, it self-rolls-back; otherwise
   `migrate rollback` it yourself.
5. Let INTEGRATE stand both engines up under Podman and replay production journeys E2E
   across all cutover segments, certifying Java == oracle before COMPLETE.
6. Read the OKF wiki as the permanent record; supply real interfaces for any open Gap
   to supersede a placeholder, then resume to re-validate.

> All commands are the operator interface to the design in `architecture/`. Pair this
> with `README.md` (what the system is) and `SOURCES_OF_TRUTH.md` (who wins when two
> things disagree — the oracle, the DB rows, or the tags).
