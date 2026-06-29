# OKF Run Wiki — the migration as an indexed knowledge bundle

Every run produces (and continuously updates) an **OKF bundle**: a directory of
cross-linked Markdown files with YAML frontmatter, where **the file path is the
concept's identity** and ordinary Markdown links turn the directory into a
traversable knowledge graph. This single bundle is **both the live monitor and the
permanent wiki** — and its `log.md` is the state-machine transition record, so the
OKF bundle *is* the migration made browsable: which rules existed, how they were
segmented and decomposed, which Java unit covers them, how parity was proven, and
when each segment was cut over.

OKF reference: Open Knowledge Format (Google Cloud), markdown + YAML frontmatter,
`index.md` for progressive disclosure, `log.md` for chronological history,
plain-markdown + stable paths + git-versioned. The `run-historian` skill authors
and maintains the bundle, projecting it from the event stream on every transition.

## 1. Bundle layout

```
wiki/<runId>/
├── index.md                      # entry point — progressive disclosure (= live STATUS.md)
├── log.md                        # chronological state-transition + token log (THE state machine)
├── objective.md                  # the run objective (from Target Spec Intent) + ruleSnapshotHash + oracle digest
├── key-results/
│   ├── index.md                  # KR scoreboard (acceptance criteria → status)
│   └── kr-01-parity.md           # one file per key result (e.g. "all segments parity-green vs oracle")
├── stages/
│   ├── index.md                  # the pipeline, each stage's status + tokens
│   └── stage-HARVEST.md … stage-INTEGRATE.md   # one file per stage
│                                 # NOTE: prefix `stage-` so a stage page never
│                                 # case-collides with index.md on case-insensitive
│                                 # filesystems (Windows / macOS-default).
├── segments/
│   ├── index.md                  # the cutover scoreboard (flag, parity %, trafficShare per segment)
│   └── segment-SG-CreditCardGold.md   # one file per Market×Product (+ segment-_-COMMON.md)
│                                 # NOTE: filename is segment-<market>-<product>; `*/COMMON`
│                                 # becomes `segment-_-COMMON.md` (no `*` or `/` in paths).
├── units/
│   ├── index.md                  # all DecompositionUnits + state/kind/risk
│   └── DU-021.md                 # one file per unit → covers, equivalence, parity, risk, decision
├── decision-tables/
│   ├── index.md                  # all generated tables
│   └── late-fee-rates.md         # one file per table → inputs, output, rows, source cluster
├── clusters/
│   ├── index.md                  # near-duplicate clusters + their varying params
│   └── late-fee-calc.md          # one file per cluster → members, commonShape, varyingParams
├── dead-rules/
│   ├── index.md                  # the dead-rule register (verdict + evidence)
│   └── R_8842.md                 # one file per dropped/uncertain rule → reason, evidence, sign-off
├── gaps/
│   ├── index.md                  # gaps & assumptions register
│   └── G-3.md                    # one file per gap → placeholder, confidence, whatWouldResolveIt
├── questions/
│   ├── index.md                  # open questions the run is WAITING on (+ answered ones)
│   └── Q-001.md                  # one file per question → prompt, options, blocks, answer
├── decisions/
│   ├── index.md                  # every gate decision (auto/pause/block, cutover, rollback) + rationale
│   └── d-DU-040-pause.md
├── divergences/
│   ├── index.md                  # every shadow/post-cutover divergence observed
│   └── div-TH-Loan-interestAccrual.md   # one file per divergence → input, oracle vs java, resolution
├── environment/
│   └── environment.md            # the Podman topology (Java engine + GraalJS oracle + deps) + monitoring
├── e2e/
│   └── e2e-report.md             # end-to-end production-journey replay result across cutover segments
└── tokens.md                     # token usage rollup (step → unit → stage → run, + per-segment)
```

Paths are stable and git-versioned; links between files are the traversal graph
(e.g. `units/DU-021.md` links the `dead-rules/*.md` it consciously dropped, the
`decision-tables/*.md` it emits, the `segments/*.md` it targets, the `gaps/*.md`
it depends on, and the `decisions/*.md` that gated it).

## 2. Frontmatter conventions

Per OKF, `type` is the only required field; we reserve a `type` vocabulary so
agents and humans can navigate deliberately:

```yaml
---
type: unit                   # run | run-objective | stage | key-result |
                             # segment | unit | decision-table | cluster | dead-rule |
                             # gap | question | decision | divergence | environment |
                             # e2e-scenario | tokens | log
title: "DU-021 — Late-fee calculation: common algorithm + rate table"
description: "Collapses 9 near-duplicate late-fee rules into one step + the late-fee-rates table; parity proven vs the GraalJS oracle."
status: SHADOWING            # custom field: mirrors unit-machine state
kind: decision-table         # the DecompositionUnit kind (decomposition-ir.md §2.1)
runId: run_2026_06_29_001
ruleSet: billing-rules
gid: billing-rules::DecompositionUnit::DU-021        # back-link to the rule semantic graph
targetsSegment: "*/COMMON"
parityPct: 99.97
tokens: 63382
tags: [decision-table, late-fee, wave-1]
resource: ../../artifacts/DU-021/LateFeeStep.java    # optional URL/relpath to the artifact
links: [ segments/segment-_-COMMON.md, decision-tables/late-fee-rates.md, clusters/late-fee-calc.md, gaps/G-3.md, decisions/d-DU-021-auto.md ]
---
```

`gid` ties each wiki concept back to its semantic-graph node (L0–L5), so the wiki
and the graph are two views of one truth. A `segment` page also carries
`ruleSnapshotHash` and `oracleImageDigest` so its parity claim is reproducible.

## 3. Page contents that matter most

- **`segments/segment-<market>-<product>.md`** — the heart of the wiki. Carries the
  **applicable rule count** (e.g. 96 of 5,180 — the win), the current **flag**
  (`old | shadow | java`), the **parity %**, **trafficShare**, the shadow-green
  clock, the list of `units/DU-*.md` that build it, and a **divergences** section
  linking `divergences/*.md`. This is the page you open to answer "is this segment
  safe to cut over yet?".
- **`units/DU-*.md`** — what the unit `COVERS` (RawRule GIDs), its `kind`, its
  equivalence plan (mode, oracle, corpus, compareKeys, tolerance), the latest parity
  report, its risk score with factors, and the gate decision. Links the rules it
  consciously **dropped** as dead.
- **`dead-rules/*.md`** — for each dropped or `keep-uncertain` rule: the reason,
  the evidence (e.g. "0 fires in 18 months of traces; guard refers to retired
  market ZZ"), the verdict, and the `requireHumanFor: dead-rule-prune` sign-off.
- **`divergences/*.md`** — for each observed divergence: the minimal failing input,
  the oracle output vs the Java output on the diverging key, whether it is
  authorized (matches a `drop` DeadRule) or a real defect, and its resolution
  (re-plan / re-generate / rolled back).

## 4. `log.md` = the state machine, chronologically

`log.md` is the append-only fold of the event stream — every transition with its
guard result, artifacts, parity, and tokens. Reading it top-to-bottom *is*
replaying the state machine. The OKF format *is* the canonical, human-browsable
transition record.

```markdown
---
type: log
title: "Run log — run_2026_06_29_001"
---
# Run Log

- `10:00:02` **INTAKE** billing-rules → ok · snapshot a4f1… · oracle graaljs@b9c2… reachable · 0 tok
- `10:04:40` **HARVEST** → ok · 5,180 rules, 96 context keys · 48.1k tok · [stages/stage-HARVEST.md]
- `10:31:11` **SEGMENT** → ok · 11 segments + */COMMON · 318 dead rules · 27.3k tok · [stages/stage-SEGMENT.md]
- `11:02:55` **DU-021** GENERATED→VALIDATED→RISK_SCORED · parity 99.97% · risk 0.32 (auto) · 63.4k tok · [units/DU-021.md]
- `11:10:00` **DU-021** RISK_SCORED→**SHADOWING** · */COMMON flag=shadow · [units/DU-021.md]
- `11:30:12` **DIVERGENCE** TH/Loan DU-051 · key `interestAccrual` · rate 0.016 · [divergences/div-TH-Loan-interestAccrual.md]
- `11:39:10` **DU-040** RISK_SCORED→**PAUSED** · requireHumanFor:segment-strategy · [decisions/d-DU-040-pause.md]
- `12:00:00` **SG/CreditCardGold** SHADOWING→**CUTOVER** · 24h green @ 0 divergence · flag=java · [segments/segment-SG-CreditCardGold.md]
- `10:21:00` **ASK** Q-001 · MY/CreditCardGold R_7741 still firing? · blocks MY/CreditCardGold · [questions/Q-001.md]
- `10:24:30` **ANSWER** Q-001 · "drop it" by min_than · MY scope resumes · [questions/Q-001.md]
…
```

`ASK`/`ANSWER` lines record the human-in-the-loop questions and answers;
`DIVERGENCE`/`CUTOVER`/`ROLLED_BACK` lines record the migration-specific events, so
the log shows not just what the agent decided but where the Java disagreed with the
oracle and when each segment moved onto Java.

## 5. Live = permanent (no separate reporting step)

The historian updates the bundle on **every transition** (so `index.md` doubles as
`STATUS.md` from `run-state-observability.md` §4.2, the `segments/` scoreboard is
the live cutover view, and `tokens.md` is the live token rollup). When the run
reaches COMPLETE there is nothing extra to generate — the wiki is already written.
This guarantees the record matches what actually happened, because it *was* what
happened, as it happened.

## 6. Generation rules (for `run-historian`)

- One concept = one file; never bury two concepts in one page.
- Always set `type`; set `gid` whenever the concept maps to a graph node.
- Link, don't duplicate: reference other pages by relative path.
- `index.md` files give progressive disclosure (summary + links down), never the
  full detail.
- Append to `log.md`; never rewrite history (it's the audit trail).
- **Windows-safe paths:** prefix per-item pages (`stage-`, `segment-`) and replace
  `*`/`/` in segment ids (`*/COMMON` → `segment-_-COMMON.md`) so nothing
  case-collides or breaks on Windows/macOS-default filesystems.
- Keep it plain Markdown with stable paths so it drops straight into GitBook or any
  OKF-aware tool and is diff-able in git.

## 7. Publishing

The bundle is plain Markdown, so it can be committed to the repo under
`wiki/<runId>/`, published to GitBook (OKF-native), or rendered by any static site
/ wiki. The `index.md` is the front door; agents and humans traverse from there —
typically straight to `segments/index.md` to see what is on Java and what still
runs on the old engine.
