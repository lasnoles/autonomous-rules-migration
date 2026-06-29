# Decomposition IR (Intermediate Representation)

The Decomposition IR is the **planner's output and the code-generator's input**. It
is a declarative, tool-agnostic description of *how the legacy rule set is carved
into deterministic Java*: which rules become the common core, which become a
`(market, product)` module, which collapse into decision tables, which are dropped
as dead — *in what order*, *behind which routing seam*, and *how each is proven
equivalent* to the old engine. The code-generator lowers IR units into Java; it is
the analog of the modernization project's Modernization IR.

## 1. Top-level document

```jsonc
{
  "irVersion": "1.0",
  "runId": "run_2026_06_29_001",
  "scope": {
    "ruleSets": ["billing-rules"],
    "ruleSnapshotHash": "sha256:…",
    "segmentAxes": ["market", "product"],
    "objective": "Replace the DB JS rules engine with deterministic Java: common core + market×product modules",
    "constraints": ["no output change vs old engine on live traffic", "drop a rule only with explicit dead-rule evidence"]
  },
  "contextSchema": { /* the inferred typed model, see §6 */ },
  "waves":  [ /* ordered groups of units, see §3 */ ],
  "units":  [ /* DecompositionUnit, see §2 */ ],
  "seams":  [ /* per-segment routing boundaries, see §4 */ ],
  "approach": { /* selected execution playbooks + approach gate, see §4b */ },
  "gates":  { /* see §5 */ }
}
```

## 2. DecompositionUnit — the atomic planned change

A unit is the smallest independently-generatable, independently-validatable,
independently-cutover-able piece. It maps 1:1 to a `DecompositionUnit` node (L4).

```jsonc
{
  "id": "DU-021",
  "title": "Late-fee calculation — common algorithm + rate table",
  "kind": "common-step",            // see §2.1
  "playbook": "shadow-then-cutover",// execution playbook governing this unit
  "targetsSegment": "*/COMMON",     // Segment GID, or */COMMON for the shared core
  "covers": [                       // RawRule GIDs this unit subsumes (the COVERS edge)
    "billing-rules::RawRule::R_10472", "billing-rules::RawRule::R_10473"
  ],
  "emitsDecisionTable": "late-fee-rates",   // optional — a table generated from a cluster
  "rationale": "9 near-duplicate late-fee rules differ only by rate per market×product",
  "preserve": ["lateFee output exactly equals legacy for all live (market,product)"],
  "deadDropped": ["R_10590 (unreachable: retired market ZZ)"],  // rules consciously NOT carried, with reason
  "strategy": {
    "preferred": "recipe",          // recipe | codemod | llm-fallback | manual
    "recipe": "rule-to-step + cluster-to-decision-table",
    "fallback": "llm-fallback"
  },
  "equivalence": {                  // how parity is proven — see equivalence-and-replay.md
    "level": "differential",        // differential | golden-replay | property
    "oracle": "old-engine@graaljs",
    "corpus": ["traces:SG/CreditCardGold", "generated:property"],
    "compareKeys": ["lateFee"],     // the output keys this unit owns
    "tolerance": "exact"            // exact | numeric:1e-9
  },
  "ordering": { "afterContextSchema": true },   // common steps are ordered by the L1 PRECEDES DAG
  "dependsOn": ["DU-001"],          // e.g. the typed-context unit
  "seam": "SEAM-routing",
  "rollback": "flip-routing-to-old-engine"
}
```

### 2.1 DecompositionUnit kinds

`context-model` (emit the typed Context + HashMap boundary adapter),
`common-step` (a pure ordered step in the shared pipeline),
`decision-table` (a parameterized cluster → table + lookup),
`segment-module` (a `(market,product)`-specific chain of steps),
`segment-strategy` (a divergent per-segment implementation behind a strategy interface),
`router` (the applicability→routing dispatcher),
`dead-rule-prune` (a no-code unit that records dropped rules + their evidence),
`pipeline-assembly` (wires common core + segment modules into the deterministic engine).

## 3. Waves — execution ordering

A wave is a set of units that may proceed in parallel; waves run in sequence. The
planner computes waves by topologically sorting `dependsOn` + the L1 `PRECEDES`
DAG, and almost always yields:

```
W0  context-model + router skeleton        (foundation)
W1  common-step / decision-table units      (the shared core)
W2  segment-module / segment-strategy units  (per market×product; parallel)
W3  pipeline-assembly + dead-rule-prune      (wire + record)
```

```jsonc
{ "id": "W2", "goal": "Generate per-segment modules",
  "units": ["DU-040","DU-041","DU-042"], "parallelizable": true,
  "exitCriteria": "every segment module parity-green against the oracle on its trace corpus" }
```

## 4. Seam — the cutover boundary (strangler-fig analog)

The seam is the routing indirection that lets the **old DB engine and the new Java
engine coexist per segment**. Cutover and rollback are flag operations, never code
reverts.

```jsonc
{
  "id": "SEAM-routing",
  "seamKind": "segment-router",        // segment-router | shadow-compare | feature-flag
  "boundary": "RuleEngineFacade.evaluate(ctx)",
  "mechanism": "per-segment-flag",     // key = (market,product) → "old" | "shadow" | "java"
  "default": "old",
  "cutover": "incremental",            // one segment at a time, by ascending trafficShare
  "shadow": true,                      // run java in parallel, compare, alert on divergence — no user impact
  "rollback": "flip-segment-to-old"
}
```

## 4b. Approach — selected execution playbooks (L2 gate)

The planner selects a playbook per unit/segment from the vetted catalog
(`architecture/execution-playbooks.md`) based on discovery facts, and records the
selection + the triggering fact. This block is what the **post-plan approach gate**
reviews before GENERATE.

```jsonc
{
  "status": "proposed",                // proposed | approved | redirected
  "selections": [
    { "scope": "*/COMMON", "playbook": "shadow-then-cutover", "trigger": "default", "rationale": "prove core before any segment" },
    { "scope": "SG/CreditCardGold", "playbook": "shadow-then-cutover", "trigger": "trafficShare 0.04 (low) — safe first cutover" },
    { "scope": "R_4xxx (conflict cluster)", "playbook": "characterize-first",
      "trigger": "12 unresolved write-conflicts on `discount`", "rationale": "pin legacy order via golden replay before generating" }
  ],
  "gate": { "policy": "review", "requireApproval": true, "approvedBy": null, "approvedAt": null }
}
```

## 5. Gates — autonomy controls

```jsonc
{
  "validation": { "requireGreenBuild": true, "requireParity": true, "minTraceCorpusPerSegment": 1000 },
  "risk":       { "autoApplyCeiling": 0.4, "pauseAboveCeiling": true, "blockAbove": 0.8 },
  "review":     { "requireHumanFor": ["dead-rule-prune", "segment-strategy", "llm-fallback-generated"] },
  "approach":   { "approachGate": "review" },   // auto | review (default) | always
  "cutover":    { "requireShadowGreenHours": 24, "maxDivergenceRate": 0.0 }   // shadow must match before flip
}
```

## 6. Context schema (the typed model that replaces the HashMap)

```jsonc
{
  "name": "BillingContext",
  "fields": [
    { "name": "market", "type": "enum:Market", "role": "input", "nullable": false },
    { "name": "product", "type": "enum:Product", "role": "input", "nullable": false },
    { "name": "balance", "type": "decimal", "role": "input", "nullable": false },
    { "name": "lateFee", "type": "decimal", "role": "output", "nullable": true }
  ],
  "boundaryAdapter": "Map<String,Object> ⇄ BillingContext",   // keeps the legacy HashMap contract at the edge
  "openFields": ["customer.tier (source unknown → Gap G-3)"]   // unresolved → placeholders + Gaps
}
```

## 7. Lifecycle / status

Each unit carries a `status` updated by the orchestrator:
`PLANNED → GENERATED → VALIDATED → RISK_SCORED → SHADOWING → CUTOVER`
(or `PAUSED | BLOCKED | ROLLED_BACK | FAILED`). Transitions mirror
`orchestration-state-machine.md`.

## 8. Invariants

- Every non-dead `RawRule` is `COVERS`-ed by **exactly one** unit. Coverage is
  checked before GENERATE; an uncovered rule is a blocking planning Gap.
- A unit with `equivalence.level != property` MUST bind a concrete oracle + corpus
  before it can reach VALIDATED.
- A `segment-module`/`segment-strategy` unit `dependsOn` the `*/COMMON` units and
  the `context-model` unit.
- A unit may not reach CUTOVER while any covered rule has an unresolved
  `CONFLICTS_WITH` or an open blocking `Question`.
- Cutover is O(1) and reversible: every unit's `rollback` is a flag flip, never a
  code revert. A segment is only flipped to `java` after `requireShadowGreenHours`
  of zero divergence.
- `deadDropped` rules require explicit dead-rule evidence (L2) and pass the
  `requireHumanFor: dead-rule-prune` gate — never dropped on inference alone.
