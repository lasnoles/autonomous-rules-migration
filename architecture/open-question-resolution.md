# Open-Question Resolution & Placeholder Policy

Autonomy means the system **resolves its own open questions** instead of stalling
on a human — but it does so *honestly*, by consulting the sources of truth in
precedence order, recording how each question was answered, and **never silently
skipping** anything it couldn't resolve. An unknown context key, an external call
inside a rule, an ambiguous guard — each gets a typed placeholder and a tracked
Gap, never an omission and never a silent guess.

This policy binds every skill. It operationalizes `SOURCES_OF_TRUTH.md` for a
migration whose spec *is the running old engine*.

## 1. The resolution ladder (try each in order)

When a skill hits an open question ("what type is this context key?", "does this
guard ever fire?", "which rule wins this write-conflict?"), it walks the authority
hierarchy top-down and stops at the first source that answers:

1. **Human gate / prior decision** — already-recorded approvals or answers
   (Intent-level; an answer overrides any assumption).
2. **Intent — the Target Spec** (`input/<run>.md`) — objective, constraints,
   preserve list, the declared `(market, product)` catalog, allowed drops. If the
   spec answers it, that answer is authoritative.
3. **Reality — the rule DB + the rule semantic graph** — derive it from the source
   of record: the L0 `RawRule` JS, the L1 `READS`/`WRITES`/`GUARDED_BY` facts, the
   L2 `APPLIES_TO`/`DeadRule` partition, DB metadata, and `lastFiredObserved` from
   traces. Most "unknowns" are *discoverable* from Reality.
4. **System contracts** (`architecture/`, `graph/`) and **documented defaults**
   (the boundary adapter contract, ontology conventions, legacy engine ordering =
   priority then insertion).
5. **Reasoned inference** — if 1–4 don't answer but the answer can be inferred with
   evidence, infer it and record `confidence < 1.0` + the basis.

Whatever resolves the question is written into provenance (`resolvedBy`, `basis`,
`confidence`) so it is auditable and reproducible.

## 1a. The oracle as a special, high-authority source

The migration has a source the modernization project does not: **the observed
behavior of the old engine**. Per `graph/ontology.md` and
`equivalence-and-replay.md`, *what the engine does on real input is the spec*. So
the ladder is augmented with one rule:

> When the static graph and the **observed oracle behavior** disagree, the oracle
> wins. The graph guides decomposition; the oracle proves it.

Concretely, the oracle slots in as a **characterization source between Reality and
inference**: a question the static graph can't settle ("does this guard actually
fire for SG/Loan?", "which writer wins when both touch `discount`?") is answered by
**running the old engine** — replaying captured traces or generating differential
inputs and reading the authoritative output (`analysis: "observed"` in provenance,
high confidence because it is measured, not guessed). An observed answer is treated
as authoritative for behavior, second only to an explicit human decision/spec
Intent. It is *not* used to license dropping a rule — that still needs L2 dead-rule
evidence and the `dead-rule-prune` gate.

## 2. When it still can't be resolved

If the ladder (oracle included) yields no answer, classify the unknown and act —
**do not ignore it**:

| Unknown is… | Action |
|-------------|--------|
| An **external interface** a rule calls (`CALLS_EXTERNAL`) | Create a **typed placeholder** (§3) + register a **Gap**. Mock it deterministically and *identically* in the oracle and the Java so the unit can still be parity-proven. |
| A **ContextKey with unknown producer/type** | Add a typed `ContextField` placeholder (best-evidence type, `role` guessed from usage) + Gap; the boundary adapter carries it through; resolve later by trace observation. |
| **Ambiguous intent** (spec silent, two reasonable readings) | Pick the **safest, most reversible** reading, register a Gap as an Assumption, proceed; flag for review if it touches a PRESERVES output. |
| **Undocumented rule behavior** (a `dynamic` guard, order-sensitivity) | **Characterize via the oracle** (replay / differential), treat the captured behavior as the spec, pin it. |
| **Truly blocking & unsafe to assume** (e.g. unresolved write-conflict on a high-criticality output; would change a PRESERVES rule; risk ≥ blockAbove) | Emit a blocking **Question** (`NEEDS_HUMAN`), pause that scope, keep the rest of the run moving. |

Escalation to a human is the **last resort**, reserved for unknowns that are both
*blocking* and *unsafe to placeholder or characterize*.

## 3. Migration-specific unknowns → how each is resolved

The recurring unknowns in this migration, and the typed placeholder each produces:

### 3.1 ContextKey with unknown producer/type
The analyzer sees a key read but never written by any rule (or written under a
`dynamic` expression). Ladder: check the spec's context declaration → check whether
the boundary adapter / inbound HashMap supplies it (Reality) → **observe** its type
and distribution across the trace corpus (oracle). If still unresolved:

```jsonc
{ "gid": "billing-rules::ContextField::customer.tier",
  "kind": "ContextField", "placeholder": true,
  "type": "enum?", "role": "input?", "nullable": true,
  "evidence": ["read in 38 rules as a string compared to {GOLD,SILVER}", "never written by any rule"],
  "confidence": 0.4, "source": "inferred-from-reads",
  "gap": "G-3" }
```

### 3.2 A guard that is `dynamic`
The guard expression isn't statically resolvable (computed key, runtime string).
The analyzer marks the rule `dynamic` and treats it **conservatively** (assumed
applicable until proven otherwise) so it is never wrongly dropped. Ladder:
characterize by **observing** whether it ever fires across traces. If it never
fires in the window, that is dead-rule *evidence*, not a silent drop.

```jsonc
{ "gid": "billing-rules::Gap::G-7", "kind": "Gap",
  "category": "dynamic-guard", "subject": "R_4120 guard computes key at runtime",
  "status": "characterizing", "assumption": "applicable to all segments (conservative)",
  "confidence": 0.5, "blocking": false,
  "whatWouldResolveIt": "trace observation of whether/when R_4120 fires, or a static rewrite of the guard" }
```

### 3.3 A rule with `CALLS_EXTERNAL`
The rule invokes something outside the context (DB, service, fn). This **forces a
Gap** (`edge-types.md`) and a typed `InterfaceContract` placeholder. The contract
is mocked **identically** in the oracle container and the generated Java, or the
unit cannot be parity-proven and stays blocked on the Gap
(`equivalence-and-replay.md` §8).

```jsonc
{ "gid": "billing-rules::InterfaceContract::FxRate@external",
  "kind": "InterfaceContract", "placeholder": true, "protocol": "fn",
  "shape": { "fxRate(from,to)": { "request": {"from":"string","to":"string"}, "response": {"rate":"decimal"} } },
  "confidence": 0.3, "source": "inferred-from-callsite", "gap": "G-9" }
```

### 3.4 An unresolved write-conflict
Two rules write the same key under overlapping guards (`CONFLICTS_WITH`,
`resolution: "unresolved"`). This **blocks** the covering units until the
determinism analysis pins an order. Ladder: legacy ordering default (priority then
insertion) is a documented contract (level 4) — but if observation shows the legacy
order is itself non-deterministic, that is a blocking Question, because guessing
would silently pick a winner the old engine doesn't.

```jsonc
{ "gid": "billing-rules::Gap::G-12", "kind": "Gap",
  "category": "write-conflict", "subject": "R_4012 & R_4097 both write `discount` (overlapping guard)",
  "status": "open", "blocking": true,
  "assumption": null,
  "whatWouldResolveIt": "golden replay confirming legacy winner is deterministic (priority then insertion), or a human ruling on intended precedence",
  "raisesRiskBy": 0.25 }
```

### 3.5 The live (market, product) catalog
Segmentation needs the authoritative set of segments. Ladder: the spec's declared
catalog (Intent) → cross-check against the **distinct (market, product) pairs
observed in the trace corpus** (oracle/Reality). A guard referencing a market not
in the live catalog is dead-rule evidence (`unreachable`); a (market, product) seen
in traces but absent from the spec catalog is a **blocking Question** (we will not
silently leave live traffic unsegmented).

## 4. Typed placeholders — "don't skip the integration"

When an external interface or context key is unknown, the system still builds the
surface so the Java, the oracle mock, and the equivalence tests all *exist and are
exercisable* — they just point at a clearly-marked, typed dummy until real info
arrives.

A placeholder is a **first-class, typed artifact**, not a `// TODO`:
- **Typed & plausible**, derived from reads/call sites/naming/trace observation —
  not empty. Crucially, an external mock is wired **identically** into the oracle
  and the Java so the parity comparison stays valid.
- **Loudly marked**: `placeholder: true`, low `confidence`, and a `Gap`.
- **Isolated behind a seam/port** so swapping the real contract in later is an
  O(1)-style change, not a rewrite.
- **Replaced, not forgotten**: when the real interface/key is provided (spec update
  or trace observation), the placeholder is superseded and the Gap resolved;
  everything built on it is re-validated against the oracle.

## 5. The Gaps & Assumptions register, and how Gaps raise risk

Every unresolved unknown and every placeholder is a `Gap` node (graph) surfaced in
`gaps/` in the OKF wiki and the run report. No gap is invisible.

```jsonc
{
  "gid": "billing-rules::Gap::G-3",
  "kind": "Gap",
  "category": "unknown-contextkey-source", // unknown-contextkey-source | dynamic-guard |
                                            // calls-external | write-conflict | ambiguous-intent |
                                            // missing-segment-catalog
  "subject": "customer.tier producer/type unknown",
  "status": "placeholdered",                // open | placeholdered | characterizing | assumed | resolved
  "placeholder": "billing-rules::ContextField::customer.tier",
  "assumption": "enum input {GOLD,SILVER,…}, supplied by the inbound HashMap.",
  "confidence": 0.4,
  "blocking": false,
  "whatWouldResolveIt": "one labeled prod trace showing customer.tier's source, or a spec field declaration.",
  "raisesRiskBy": 0.15
}
```

A Gap with `confidence < threshold` or `blocking: true` **raises the risk score of
every DecompositionUnit that depends on it** via the `RAISES_RISK` edge
(`risk-assessment` reads it as `gapRisk`), so the risk gate naturally pauses units
built on shaky assumptions. A `blocking` Gap (e.g. an unresolved write-conflict)
holds its units in `BLOCKED` until pinned.

## 6. Surfacing questions to a human and **waiting** for answers

Some unknowns should not be auto-resolved, placeholdered, or characterized — the
agent should **ask and wait**. When the ladder can't safely answer one (or policy
says to ask rather than assume), the system raises a **`Question`**, shows it in the
status file + OKF wiki, **blocks the dependent scope**, and does not proceed past it
until you answer.

### 6.1 What gets asked vs assumed (the `questionPolicy`)

Configurable per run in the Target Spec (`autonomy.questionPolicy`):

| Policy | The agent waits (asks) on… | It auto-handles… |
|--------|----------------------------|------------------|
| `autonomous` (default) | only **blocking & unsafe** unknowns (unresolved write-conflict on a PRESERVES output; a live (market,product) absent from the spec catalog; a `drop` verdict on a high-traffic rule; risk ≥ blockAbove) | unknown key → typed placeholder + Gap; `dynamic` guard → characterize via oracle; ambiguous intent → safest reversible assumption |
| `interactive` | the above **plus** every unknown external interface and every dead-rule `drop` | nothing silently assumed or dropped |
| `manual` | every Gap, every assumption, every drop | nothing |

### 6.2 The Question lifecycle

```jsonc
{
  "gid": "billing-rules::Question::Q-001",
  "kind": "Question",
  "prompt": "MY/CreditCardGold: is rule R_7741 (retired promo) intentionally still firing?",
  "context": "R_7741 fires in 0.3% of MY/CreditCardGold traces; guard references promo window that expired 2024.",
  "options": ["drop it (register DeadRule)", "preserve as-is (migrate verbatim)"],
  "default": "preserve as-is (migrate verbatim)",   // the safest, reversible reading
  "blocking": true,
  "status": "open",                                  // open | answered | withdrawn
  "raisedBy": "segmentation-analyzer",
  "askedAt": "2026-06-29T10:21:00Z",
  "blocks": ["billing-rules::Segment::MY/CreditCardGold"]
}
```

1. **Raise:** create the `Question`, `RAISES_QUESTION` from the Gap/stage/unit, and
   `BLOCKS` edges to the scope that must wait.
2. **Surface:** write it to `status.json` + `STATUS.md` (top, under **Open
   Questions**) and the OKF wiki `questions/Q-001.md`; append an `ASK` line to
   `log.md`; fire an alert.
3. **Wait:** the blocked scope pauses (`PAUSED` / `NEEDS_HUMAN`). Independent work
   on other segments keeps moving; a run **never reaches COMPLETE with an open
   blocking Question on a cutover segment**.
4. **Answer (you):** §6.3.
5. **Resume:** the answer is recorded (`ANSWERED_BY`, status `answered`), the
   `Question`→`Decision`/provenance is written, the `BLOCKS` edges clear, and the
   orchestrator resumes that scope from its checkpoint with the answer as an
   **authoritative Intent-level input** — it overrides any assumption and, if it
   resolves a `drop`, lets the dead-rule register and the `requireHumanFor`
   gate proceed.

### 6.3 Where you answer

The status file tells you exactly how; any of these work and all resolve to the
same thing:

- **CLI:** `migrate answer <runId> Q-001 "drop it"` (primary).
- **Answers file:** add to `input/<run>.answers.md` an entry keyed by question id;
  the watcher picks it up.
- **Inline in the spec:** filling the missing field (e.g. declare `customer.tier`
  in the context schema, or list the missing (market,product)) answers the
  corresponding question directly.

Answers are **Intent** (top of the source-of-truth hierarchy): once you answer, the
decision wins over any assumption and over the static graph, though the oracle still
proves behavioral equivalence of whatever was decided.

### 6.4 Pause scope

`autonomy.onOpenQuestion` controls blast radius: `pause-scope` (default — only the
dependent segment/unit waits; other segments keep migrating and cutting over) or
`halt-run` (stop the whole run). Either way the question is shown and waited on.

## 7. Invariants

- **Never silently skip.** Missing info → typed placeholder + Gap (key, external
  call) or characterize via the oracle (`dynamic` guard, order) — never omission,
  never a silent guess.
- An external call's mock is wired **identically** into the oracle and the Java, or
  the unit stays blocked on its Gap (it cannot be parity-proven otherwise).
- Every self-resolved question records `resolvedBy` + `basis` + `confidence`;
  oracle-characterized answers record `analysis: "observed"`.
- Every placeholder has a Gap; every Gap has a `whatWouldResolveIt`.
- A `blocking` Gap (e.g. unresolved write-conflict) holds its units `BLOCKED`; a
  low-confidence Gap raises `gapRisk` on every dependent unit via `RAISES_RISK`.
- A rule is **never dropped on inference alone** — a `drop` needs L2 evidence and
  the `dead-rule-prune` gate (a human in `autonomous`/`interactive`).
- When real info supersedes a placeholder, dependent work is re-validated against
  the oracle.
- Every blocking `Question` is visible in the status file and OKF wiki the moment
  it is raised, and the dependent scope waits — the agent does not proceed on a
  guess.
- An answer is authoritative (Intent), recorded with `answeredBy`/`answeredAt`;
  resume re-enters the blocked scope, clears `BLOCKS`, and applies the answer.
