# Target Spec — Rules-to-Code Migration Intent Input

> **This is the human-authored input that drives a run.** Copy this file to
> `input/<run-name>.md`, fill it in, and point the `orchestrator` at it. It is
> the **source of truth for INTENT** (what you *want*) — see
> `SOURCES_OF_TRUTH.md`. The `planner` reads it as the Decomposition IR
> `scope.objective`, `scope.constraints`, and target end-state; everything
> downstream serves it.
>
> Note the second authority below intent: this project has **no trustworthy
> doc**, so the *observed behavior of the old engine on traces* (the **oracle**)
> is the spec for behavior. This file says what to *build* and what to *preserve*;
> the oracle proves you preserved it (`equivalence-and-replay.md`).
>
> Two parts: a **machine-readable block** (parsed directly into the run config
> + Decomposition IR) and **free-form design sections** (your intent in prose,
> which the planner/architect prompts consume). Fill both. Delete the guidance
> comments (`> …`) once filled, or leave them — the parser ignores prose.

---

## 1. Machine-readable run config

> Parsed verbatim into `workflows/migration.yaml` inputs + IR `scope`/`gates`.
> Keep keys; replace values. Anything you omit falls back to workflow defaults.
> The billing-rules example below is filled in concretely; replace it.

```yaml
run:
  id: billing-rules-decomp-2026q3              # unique run id stem → runId
  owner: min_than_zaw@msi-global.com.sg
  environment: dry-run                         # dry-run | shadow | cutover
                                               #   dry-run = harvest→plan→generate→validate, no seam/flag touched
                                               #   shadow  = land Java behind the seam at flag=shadow, compare live
                                               #   cutover = allow per-segment flips to flag=java after shadow-green

ruleSource:                                    # the legacy DB-stored JS rules engine being migrated
  ruleSets: [ billing-rules ]                  # which rule set(s) in scope → IR scope.ruleSets
  ruleDb:
    kind: postgres                             # where the rules live as rows
    connection: "env:RULE_DB_URL"              # READ-ONLY snapshot; never written. Credentials via env, never inline.
    access: read-only                          # HARD: harvester takes a snapshot, pins ruleSnapshotHash
    rulesTable: rule_definitions               # the row store: id, js_body, market_tag, product_tag, priority, enabled, active_from, active_to, version
  jsEngine:
    runtime: graaljs                            # the dialect the old engine evaluates rules in → also the oracle runtime
    dialect: "ecmascript-5.1 + legacy globals"  # quirks the parser/oracle must honor (e.g. injected `ctx`, `out`, helper bag)
    contextBinding: { in: "ctx (Map)", out: "out (Map)" }   # the HashMap-in / HashMap-out contract

segmentAxes: [ market, product ]               # the decomposition axes → IR scope.segmentAxes
catalog:                                       # the LIVE Market × Product catalog = the segment universe.
                                               # Guards decide real applicability (applicability-and-segmentation.md §1);
                                               # this catalog bounds the SAT search and is cross-checked vs traces.
  markets:   [ SG, MY, HK, AU ]
  products:  [ CreditCardGold, CreditCardPlatinum, DebitCard, Loan ]
  exclude:   [ "AU/Loan" ]                     # pairs that do not exist in production (skip; treated as no-segment)
  # → 4×4 − 1 = 15 live segments, plus the synthetic */COMMON core.

traces:                                        # the production trace corpus = the oracle's evidence base
  store:   "s3://msi-rules-traces/billing/"    # where captured {input,output,ts,segment} pairs live
  window:  { from: "2026-03-01", to: "2026-06-28" }   # replay window; defines lastFiredObserved for dead-rule expiry
  masking: deterministic                       # PII masked at capture; MUST be deterministic so replay is stable
  minTraceCorpusPerSegment: 1000               # parity coverage floor before a segment can be declared proven

oracle:                                        # the old engine, stood up as the behavioral source of truth
  engine: old-engine@graaljs                   # IR equivalence.oracle handle
  deploy: podman                               # devops stands it up in a container, loaded with ruleSnapshotHash
  image: "registry.msi/old-rules-engine:pinned"
  mock:  deterministic                         # any CALLS_EXTERNAL inside a rule mocked identically in oracle + Java

autonomy:                                      # how far it may go without you
  autoApplyCeiling: 0.4                        # risk ≤ this → auto-apply (advance the unit)
  blockAbove: 0.8                              # risk ≥ this → BLOCK (needs re-plan)
  requireHumanFor: [ dead-rule-prune, segment-strategy, llm-fallback-generated ]
  approachGate: review                         # review the chosen playbooks after PLAN (orchestration §1):
                                               #   auto   = planner picks playbooks, proceeds (logged)
                                               #   review = (default) surface & wait if a NON-default playbook is chosen
                                               #   always = always surface the approach proposal for approval
  requireShadowGreenHours: 24                  # shadow must match the oracle this long before any CUTOVER
  maxDivergenceRate: 0.0                        # allowed shadow/replay divergence rate; 0 = exact parity required

concurrency:
  maxUnitsConcurrent: 6                         # max DecompositionUnits generated/validated in parallel within a wave

acceptance:                                    # run-level definition of done (mirrors §5 below)
  - "Every live segment's Java module is parity-green vs the oracle on ≥1000 traces, key-by-key."
  - "Common core + 15 segment modules generated; no whole-rule-set evaluation remains."
  - "Each cutover segment held shadow-green ≥24h at 0.0 divergence before its flag flipped to java."
  - "Every dropped rule has convergent dead-rule evidence and human sign-off; no unexplained divergence."
```

---

## 2. Target design narrative  *(free-form)*

> Describe the end-state shape. The `architect` and `planner` prompts read this
> as narrative intent; be concrete about the common/specific split and the table
> vs strategy preferences (`decomposition-ir.md`, `commonality-extraction.md`).

**Common core vs segment modules**
> e.g. "Axis-independent rules (guard references neither market nor product)
> become ordered pure steps in a shared `BillingCorePipeline`. Everything a
> guard pins to a `(market, product)` becomes that segment's module, executed
> only when the router dispatches to it. A request for `(SG, CreditCardGold)`
> runs the common core + that one module — never the other 14 — replacing the
> 'every request runs every rule' single point of failure."

**Decision-table vs strategy preference**
> e.g. "Prefer collapsing near-duplicate rules into ONE parameterized algorithm
> + a per-segment decision table whenever they differ only by constants/ranges
> (late-fee rates, thresholds, caps). Reserve per-segment `segment-strategy`
> implementations for genuinely divergent logic that cannot be parameterized.
> Default to the table; it is reviewable, diffable, and one code path."

**Typed context (HashMap at the boundary only)**
> e.g. "Infer a typed `BillingContext` to replace the opaque HashMap inside the
> pipeline. Keep a `Map<String,Object> ⇄ BillingContext` boundary adapter so the
> legacy caller contract is unchanged. Unknown-producer keys become typed
> placeholders + tracked Gaps, never silent assumptions."

**Determinism**
> e.g. "The pipeline is an explicitly ordered chain of pure steps, not an
> order-of-rows evaluation. Surface every legacy write-conflict / order
> sensitivity as a finding and pin it via golden replay before generating that
> cluster (`characterize-first` playbook)."

**Seam & routing**
> e.g. "Seam `SEAM-routing` at `RuleEngineFacade.evaluate(ctx)`; per-segment flag
> keyed by `(market,product)` → old | shadow | java; default old; cutover one
> segment at a time by ascending trafficShare; rollback = flip segment to old."

---

## 3. Behavior to preserve  *(critical — feeds the oracle compareKeys)*

> List the **output keys that must match the oracle exactly**, per capability.
> The planner sets these as each unit's `equivalence.compareKeys`; the validation
> stage proves the Java output HashMap equals the oracle's on these keys,
> key-by-key (`equivalence-and-replay.md` §5). "Everything" is not actionable —
> name the high-stakes output keys and their tolerance.

- Capability: **Late-fee assessment** — `criticality: high`
  - Output keys: `lateFee`, `lateFeeWaived` — `tolerance: lateFee numeric:1e-9, lateFeeWaived exact`
- Capability: **Interest & discount** — `criticality: high`
  - Output keys: `interestCharge`, `discount`, `effectiveApr` — `tolerance: numeric:1e-9`
- Capability: **Eligibility / decline** — `criticality: high`
  - Output keys: `declined`, `declineReason` — `tolerance: exact`
- Boundary contract: the result HashMap **key set** for a given segment must match
  the oracle's (no extra keys, no missing keys) — a key-set mismatch is always a
  divergence, not just a value diff.

> The output-key set is also derived from traces (`applicability §5`); listing
> the high-stakes ones here makes them explicit equivalence targets and raises
> risk if a unit touches them.

---

## 4. Allowed behavior changes  *(the ONLY authorized divergences)*

> By default the run is behavior-preserving and *any* output difference vs the
> oracle fails the gate. The one legitimate exception is a **consciously dropped
> dead rule**. Authorize it here; each drop still needs convergent dead-rule
> evidence (static + trace) and passes the `requireHumanFor: dead-rule-prune`
> gate (`applicability-and-segmentation.md` §4).

- **Authorize dropping dead rules with evidence.** Rules proven `unreachable`
  (guard unsatisfiable for every live segment — e.g. references retired market
  `ZZ`), `shadowed` (every write unconditionally overwritten before any read),
  or `no-reader` (writes only intermediates feeding no output) may be dropped
  with a `drop` verdict. `keep-uncertain` rules are migrated as-is and flagged.
- No other output change is authorized. Trace-only low-fire counts without a
  static reason are `keep-uncertain`, never `drop` (absence ≠ unreachable).

---

## 5. Acceptance criteria  *(run-level definition of done)*

> The run is COMPLETE only when all of these hold (`orchestration §6`).

- **Per-segment parity:** for every live `(market, product)`, the segment module
  + common core produce outputs equal to the oracle key-by-key over a corpus of
  ≥ `minTraceCorpusPerSegment` traces (golden-replay) plus differential
  generation filling untested branches; coverage ≥ floor.
- **Shadow-green window:** every cutover segment held `flag=shadow` for ≥
  `requireShadowGreenHours` at `maxDivergenceRate=0.0` before its flag flipped to
  `java`; rollback to `old` remained O(1) throughout.
- **No whole-set evaluation:** the deterministic engine runs common core + the
  one dispatched segment module per request — the legacy "every request runs
  every rule" behavior is gone.
- **Clean dead-rule ledger:** every `drop` has convergent evidence + sign-off;
  no `CALLS_EXTERNAL` placeholder left dangling on a cutover segment; no open
  blocking Question or write-conflict on a cutover segment.

---

### How this file is used

| Section | Consumed by | Becomes |
|---------|-------------|---------|
| §1 run config | orchestrator / workflows | run config + IR `scope`/`gates` + catalog (segment axes) |
| §2 design narrative | architect, planner | common/specific split, table-vs-strategy, seam placement |
| §3 preserve list | planner, validation | each unit's `equivalence.compareKeys` + tolerances |
| §4 allowed changes | planner, validation, segmentation | authorized dead-rule drops (the only legal divergence) |
| §5 acceptance | orchestrator (COMPLETE gate) | per-segment parity + shadow-green exit criteria |

Run `environment: dry-run` first — the autopilot will harvest, segment,
decompose, plan, generate, and validate against the oracle **without touching
the routing seam or any segment flag**, so you can review the decomposition and
parity evidence before any segment is shadowed or cut over.
