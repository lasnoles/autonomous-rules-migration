# Sources of Truth

An autonomous system must know, unambiguously, *which artifact wins* when two
disagree. This document defines the authoritative sources, their precedence,
and how conflicts are resolved. Every skill is bound by this hierarchy.

This project has a defining twist: **there is no trustworthy specification of the
rules.** Behavior was added by inserting DB rows of JavaScript over years; no doc
describes what the engine actually computes. So the spec for *behavior* is **what
the old engine does** — observed by running it as an **oracle** over production
traces (`equivalence-and-replay.md`). That makes four kinds of truth here, and
conflating them is the classic failure mode:

| Kind | Question it answers | Authoritative artifact |
|------|---------------------|------------------------|
| **Intent** | What do we *want* to build & preserve? | `input/<run>.md` (Target Spec) |
| **Behavior** | What does the legacy engine *do*? | The **oracle** — old engine on traces |
| **Reality** | What rules *exist* today? | The **Rule DB rows** (read-only snapshot) |
| **Rules** | How does *this system itself* work? | `architecture/` + `graph/` contracts |

Everything else — the rule semantic graph (L0–L5), the Decomposition IR, decision
tables, diffs, parity reports — is **derived** and therefore *not* a source of
truth. Derived artifacts are caches or projections; if one disagrees with its
source, the source wins and the derived artifact is regenerated.

---

## 1. Authority precedence (highest → lowest)

When two artifacts conflict, the higher one prevails.

1. **Human approval / gate decisions** (run-time)
   A human pausing, blocking, approving a unit, or signing off a dead-rule drop
   overrides any automated decision. A human answer to an open Question overrides
   any assumption the system would otherwise have made. Recorded as gate events.

2. **Intent — the Target Spec** (`input/<run>.md`)
   *Authoritative for goals, the segment catalog, what to build, the output keys
   to preserve, autonomy ceilings, and acceptance.* The objective and
   `constraints` here are hard; the planner may not violate them. If the spec is
   silent, `workflows/migration.yaml` defaults apply.

3. **Behavior — the oracle** (old engine on traces, at `ruleSnapshotHash`)
   *Authoritative for what the migrated code must compute.* Because no document
   is trustworthy, **what the engine outputs IS the spec.** No generated Java is
   correct unless its output HashMap equals the oracle's, key-by-key, on the keys
   a unit owns. The oracle settles every "but what should it actually do?"
   question that Intent does not pin.

4. **Reality — the Rule DB rows** (read-only snapshot, `ruleSnapshotHash`)
   *Authoritative for what rules exist and their literal content.* The rule bodies,
   priorities, enabled flags, and active windows are ground truth for *what is
   there to migrate*. **But the DB's `marketTag`/`productTag` are UNTRUSTED hints**
   — they are frequently wrong; the rule's **guard** decides applicability, not the
   tag (`applicability-and-segmentation.md` §1, §6).

5. **System contracts** (`architecture/` + `graph/`)
   *Authoritative for how the autopilot is built* — the IR format, the state
   machine, the graph schema/ontology, the equivalence contract. Skills conform;
   if a skill diverges from a contract, the contract wins (fix the skill).

6. **Derived graph facts** (L0–L3) and lower inference (NOT sources of truth):
   the rule semantic graph, the Decomposition IR, decision tables, candidate
   Java, validation/replay reports, risk scores. Regenerable from the sources
   above; an LLM-inferred fact is the weakest and always carries `confidence<1.0`.

> Rule of thumb: **Intent > Behavior(oracle) > Reality(DB) > Contracts > Derived.**
> A run exists to move *Reality* into deterministic Java that matches *Behavior*
> and serves *Intent*, without violating *Contracts*, leaving an auditable trail
> of *Derived* facts.

---

## 2. The "source of truth" confusions you must not make

- **The oracle is the source of truth for behavior — not the rule text, not the
  graph.** Static analysis of the JS (reads/writes/guards/order) *guides* the
  decomposition; it does **not** prove it. When the static graph and the oracle
  disagree about what the system computes, **the oracle wins** and the graph fact
  is re-derived or flagged. The graph says *how to carve*; the oracle says
  *whether the carving preserved behavior*.

- **The DB tags are not the source of truth for applicability — the guards are.**
  A rule tagged `GLOBAL` but guarded to `market=='SG'` applies only to SG; a rule
  tagged `SG` with no market guard is actually global. The computed `applicable`
  set (guard SAT over the catalog) wins; every tag-vs-guard mismatch is emitted
  as a `TAG_MISMATCH` finding, not silently trusted.

- **The Target Spec is the source of truth for intent — the Decomposition IR is a
  derived plan.** If the IR proposes something a constraint forbids (e.g. dropping
  a rule the spec did not authorize), the IR is wrong and the planner re-plans. The
  IR never silently overrides the spec.

---

## 3. Per-layer authority in the rule semantic graph

Within the derived graph, each layer has exactly one **producing skill** that is
authoritative for it; no other skill may mutate it (consumers add their own layer
instead).

| Layer | Authoritative producer | Derived from |
|-------|------------------------|--------------|
| L0 Raw rules | `rule-harvester` | Rule DB rows (Reality) |
| L1 Semantics (reads/writes/guards/deps/conflicts, ContextSchema) | `rule-analyzer` | L0 source |
| L2 Segmentation (Segment, APPLIES_TO, DeadRule, TAG_MISMATCH) | `segmentation-analyzer` | L0, L1, catalog, traces |
| L3 Decomposition (Cluster, DecisionTable, dead register) | `commonality-extractor` | L1, L2 |
| L4 Plan (DecompositionUnit + IR) | `planner` | L0–L3 + Target Spec (Intent) |
| L5 Risk | `risk-assessment` | L4 + validation/replay (oracle) reports |

A consumer that needs an L1 fact reads it; it never recomputes or overrides it.

---

## 4. Conflict resolution rules

| Conflict | Resolution |
|----------|------------|
| Static graph fact vs. oracle output | **Oracle wins**; graph guided decomposition, the oracle proves behavior. Re-derive or flag the graph fact. |
| DB `marketTag`/`productTag` vs. computed guard applicability | **Guard wins**; emit `TAG_MISMATCH`. Tags are untrusted hints. |
| Graph fact vs. rule DB source | DB source wins; reindex the affected subgraph (rules are Reality). |
| IR plan vs. Target Spec constraint | Spec wins; planner re-plans the offending unit. |
| Generated Java output vs. oracle on `compareKeys` | Oracle wins; unit stays VALIDATED-failing until parity, then FAILED → re-generate. |
| Authorized dead-rule drop vs. oracle divergence | The *only* legal divergence: must match a registered `DeadRule` with `drop` verdict + sign-off. Any unexplained divergence fails. |
| Two skills want to edit the same graph layer | Only the layer's producer may write; others add their own layer. |
| Inferred (LLM/heuristic) fact vs. resolved fact | Resolved (`confidence=1.0`) wins; inferred facts carry `confidence<1.0` + `provenance.tool`. |
| Dynamic guard (depends on runtime key/external call) vs. static applicability | Treat conservatively as applicable to all candidate segments + register a **Gap** until resolved; never silently narrow. |
| Open question with no answer in any source | Resolve down the ladder; if still unknown, **typed placeholder + Gap**, never skip. |
| Placeholder vs. later-provided real interface/answer | Real one wins; it `SUPERSEDES` the placeholder and dependents re-validate. |
| Automated apply vs. human gate | Human gate wins, always. |

### Worked tie-break example

> A late-fee rule `R_10472` in the DB is **tagged `GLOBAL`**, priority 50. Static
> analysis of its JS guard reads `if (ctx.market == 'SG' && ctx.balance > 0)`,
> so the L2 `applicable` set is `{(SG, *)}` only — a `TAG_MISMATCH` (tagged
> global, actually SG-only). The planner therefore assigns it to the SG segment
> modules, **not** the common core: the **guard beats the tag** (rule §4, row 2).
>
> The cluster of late-fee rules is collapsed into a parameterized algorithm + a
> `late-fee-rates` decision table. The **static** view says the SG rate is 5%.
> But on shadow replay of SG traces, the **oracle** emits a `lateFee` consistent
> with 4.5% on balances over a threshold — because a later, higher-priority row
> `R_10510` overwrites the rate and the static cluster missed the write-order.
> The Java (built from the static table) diverges from the oracle. **The oracle
> wins** (rule §4, row 1): this is a divergence, not noise; the unit stays
> SHADOWING, the divergence is surfaced, the extractor re-derives the table to
> honor the legacy write-order (pinned via golden replay), and only then can the
> segment reach CUTOVER. The static graph guided the carve; the oracle proved it
> wrong and is the final word on behavior.
>
> If, instead, the divergence were on a key written only by `R_10590` — a rule
> proven `unreachable` (guards on retired market `ZZ`, 0 fires across the trace
> window) and authorized for drop in Target Spec §4 with sign-off — then the
> divergence is the **one legal exception** (rule §4, row 6): it matches a
> registered `DeadRule(drop)` and the gate passes.

---

## 5. Provenance makes truth auditable

Every node, edge, generated file, and parity report records `provenance` (stage,
tool, model+template version, `runId`, `ruleSnapshotHash`, `oracleImageDigest`,
`corpusHash`, source-span hash). This lets any derived fact be traced to its
source of truth and reproduced (`skills/replay`, `equivalence-and-replay.md` §7).
If you can't trace a fact to an authoritative source, treat it as untrusted.

---

## 6. Quick reference

```
WANT     ─ Target Spec (input/<run>.md) ──────────────► drives the run
DOES     ─ Oracle (old engine on traces @ snapshot) ──► ground truth for BEHAVIOR (no doc is trusted)
EXISTS   ─ Rule DB rows (read-only snapshot) ─────────► what rules are there; tags = untrusted hints
RULES    ─ architecture/ + graph/ contracts ──────────► how the autopilot works
HOW      ─ skills/*/SKILL.md + prompts/* ─────────────► how each step runs
CACHE    ─ graph (L0–L5), IR, tables, reports ────────► derived; regenerate on doubt
```
