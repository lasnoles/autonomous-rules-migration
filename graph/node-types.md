# Rule Semantic Graph — Node Types

Every node carries `gid`, `layer`, and `provenance` (`{stage, model?, recipe?,
ruleSnapshotHash, derivedAt, confidence, analysis: "static"|"dynamic"|"observed"}`).
Only type-specific properties are listed below.

---

## L0 — Raw rules (from `rule-harvester`)

### `RuleSet`
A logical grouping of rules as stored in the DB (a table, a domain, a "ruleflow").
```jsonc
{ "name": "billing-rules", "source": "table:RULE_DEFINITION",
  "ruleCount": 5180, "engine": "graaljs", "ruleSnapshotHash": "sha256:…" }
```

### `RawRule`
One rule row, verbatim.
```jsonc
{
  "ruleId": "R_10472",                 // DB primary key
  "name": "SG Gold late-fee surcharge",
  "js": "if (ctx.market=='SG' && ctx.product=='CreditCardGold') { ctx.lateFee = ctx.balance*0.05; }",
  "priority": 1200,                    // engine evaluation order key (may be null → insertion order)
  "marketTag": "SG",                   // DB metadata tags (UNTRUSTED — verified against guards in L1/L2)
  "productTag": "CreditCardGold",
  "enabled": true,
  "activeFrom": "2019-01-01", "activeTo": null,
  "version": 7, "owner": "billing-team",
  "lastFiredObserved": "2026-06-20"    // from prod traces if available — feeds dead-rule detection
}
```
> `marketTag`/`productTag` are **hints**, not truth. Many rules are mistagged or
> globally tagged but guarded narrowly (or vice-versa). Applicability is decided in
> L2 from the *guards*, and the tag-vs-guard mismatch is itself a finding.

### `ContextKey` (declared)
A key seen in `ctx`/the HashMap. L0 records the raw string; L1 resolves type/role.
```jsonc
{ "path": "customer.tier", "firstSeenIn": "R_0031" }
```

---

## L1 — Rule semantics (from `rule-analyzer`)

### `Effect`
A single write a rule performs, with the guard under which it fires.
```jsonc
{ "rule": "R_10472", "writes": "lateFee",
  "expr": "balance * 0.05", "underGuard": "market=='SG' && product=='CreditCardGold'",
  "kind": "assign",                    // assign | accumulate | delete | sideEffect (external call)
  "deterministic": true }
```

### `ContextSchema` / `ContextField`
The typed domain model inferred from how keys are used (replaces the HashMap).
```jsonc
{ "field": "balance", "type": "decimal", "nullable": false,
  "role": "input",                     // input | output | intermediate | both
  "evidence": ["read in 412 rules as numeric", "never written"],
  "confidence": 0.97 }
```
Unresolved type/role → `confidence < threshold` → raises a **Gap**.

### `Dependency` (derived; see also `PRECEDES` edge)
A finding that rule B reads a key rule A writes (ordering constraint), or that two
rules write the same key under overlapping guards (a **conflict**).
```jsonc
{ "kind": "data-dep" | "write-conflict" | "order-sensitive",
  "from": "R_0031", "to": "R_10472", "key": "balance",
  "severity": "info" | "warn" | "blocking",
  "note": "both write lateFee under overlapping guards; legacy order = priority then insertion" }
```

---

## L2 — Segmentation (from `segmentation-analyzer`)

### `Segment`
A migration target partition. The key is **Market × Product**.
```jsonc
{ "market": "SG", "product": "CreditCardGold",
  "ruleCountApplicable": 96,           // vs 5180 total — the win
  "trafficShare": 0.04,                // from traces, drives cutover order
  "status": "pending" }                // pending | generated | shadowing | cutover | rolledback
```
A synthetic `Segment::*/COMMON` holds rules applicable to **all** segments.

### `DeadRule`
A rule proven to never affect any output, with the evidence and a verdict.
```jsonc
{ "rule": "R_8842",
  "reason": "guard unsatisfiable: market=='ZZ' not in active market catalog",
  "kind": "unreachable" | "shadowed" | "no-reader" | "disabled" | "expired",
  "evidence": ["0 fires in 18 months of traces", "guard refers to retired market ZZ"],
  "verdict": "drop" | "keep-uncertain",   // keep-uncertain → migrated as-is, flagged
  "confidence": 0.99 }
```

---

## L3 — Decomposition facts (from `commonality-extractor`)

### `Cluster`
A group of structurally-similar rules differing only in parameters.
```jsonc
{ "name": "late-fee-calc", "members": ["R_10472","R_10473","R_10588"],
  "commonShape": "ctx.lateFee = ctx.balance * RATE",
  "varyingParams": [{ "name": "RATE", "bySegment": {"SG/CreditCardGold":0.05,"MY/CreditCardGold":0.03} }],
  "extractAs": "decision-table" }       // decision-table | parameterized-step | strategy
```

### `DecisionTable`
The parameterization a cluster collapses into.
```jsonc
{ "name": "late-fee-rates", "inputs": ["market","product"], "output": "rate",
  "rows": [ {"market":"SG","product":"CreditCardGold","rate":0.05}, … ],
  "default": null, "sourceCluster": "late-fee-calc" }
```

---

## L4 — Plan (from `planner`)

### `DecompositionUnit`, `Wave`, `Seam`
The atomic planned change, its ordering group, and its cutover boundary — defined
in full in `architecture/decomposition-ir.md` (these nodes mirror the IR 1:1).

---

## L5 — Risk (from `risk-assessment`)

### `RiskScore`
```jsonc
{ "unit": "DU-021", "score": 0.32, "decision": "auto" | "pause" | "block",
  "factors": { "blastRadius": 0.2, "parityConfidence": 0.9, "gapRisk": 0.1,
               "trafficShare": 0.04, "conflictDensity": 0.3, "llmGenerated": 0.0 },
  "explanation": "low traffic, clean parity, one open Gap on customer.tier source" }
```
