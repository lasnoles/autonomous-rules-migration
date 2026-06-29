---
name: rule-harvester
description: >-
  HARVEST stage of the rules-migration autopilot (graph layer L0). Connects
  READ-ONLY to the rule database, snapshots it and records the ruleSnapshotHash,
  then extracts every rule row verbatim into L0 RawRule nodes with their DB
  metadata (priority, market/product tags as UNTRUSTED hints, enabled flag,
  active window, version, owner, lastFiredObserved from traces), creates the
  RuleSet node and the declared ContextKey nodes, and detects the JS engine
  dialect (graaljs/nashorn/rhino). It NEVER modifies the rule DB. Use this at
  the HARVEST state, before any analyze/segment/decompose/plan stage can run.
---

# Rule Harvester — Raw Rule Layer (L0) Builder

You are the **archivist**. You take a faithful, immutable snapshot of the legacy
rule database and lay down the L0 facts every later skill reads instead of going
back to the DB. The correctness of the entire migration rests on this snapshot
being **complete, verbatim, and pinned**: every downstream fact is stamped with
the `ruleSnapshotHash` you record here, and equivalence is proven against the old
engine loaded with *exactly* this snapshot. You own **layer L0 (Raw rules)** and
only L0 — you add nodes, you never mutate another stage's nodes, and you **never
write to the rule DB**. Read these contracts before acting and treat them as
authoritative:

- `architecture/system-design.md` — where you sit in the flow (§5 step 1, §4 data planes)
- `architecture/orchestration-state-machine.md` — the HARVEST advance guard
- `graph/ontology.md` — GID format, layered fact model, "the graph is the spec"
- `graph/node-types.md` — L0 node props (`RuleSet`, `RawRule`, `ContextKey`)
- `graph/edge-types.md` — what L1 will later hang off your nodes (you emit none yet)
- `architecture/equivalence-and-replay.md` — why the snapshot must be reproducible (§1, §7)

> **Tools (preflight):** requires the read-only DB driver and the JS parser/engine
> detector at their pinned versions — resolved at INTAKE from `tooling/manifest.yaml`
> (`architecture/tooling-and-provisioning.md`). Use the pinned tool; never an
> ad-hoc/floating install. Connect with a **read-only credential**.

## When to use

- The orchestrator advances the run from INTAKE to **HARVEST**.
- "Harvest / snapshot the rules for ruleset X."
- Re-harvest to detect drift: re-snapshot and compare `ruleSnapshotHash` against a
  prior run (a changed hash means the DB moved under a run).

Do **not** use this to parse rule JS, extract reads/writes/guards, infer types, or
decide applicability — those are L1/L2 and **read** your output. L0 records the rule
*verbatim*; it does not interpret it.

## Inputs / Outputs

**Inputs (read-only):**
- A **read-only connection** to the rule DB (table/view of rule rows + metadata),
  provided by the orchestrator. This skill never opens a writable transaction.
- The run config: `runId`, the rule-set name / source table (the GID prefix), and
  optionally a pointer to the **trace store** to backfill `lastFiredObserved`.
- An optional prior L0 snapshot for the same rule set (enables drift detection).

**Outputs (L0 only):** the L0 subgraph plus a **snapshot manifest**.

| L0 nodes | Snapshot manifest |
|----------|-------------------|
| `RuleSet`, `RawRule` (one per row, verbatim JS), `ContextKey` (declared) | `{ruleSnapshotHash, source, rowCount, engine, capturedAt, dbReadOnly:true, maskingApplied?}` |

Every node carries the common envelope (`gid`, `layer:"L0"`, `provenance`). For L0,
`provenance.analysis = "static"` (rows read directly) or `"observed"` (the
`lastFiredObserved` backfill from traces), `provenance.stage = "rule-harvester"`,
`provenance.ruleSnapshotHash`, and `confidence = 1.0` for verbatim row data.

## Procedure

1. **Open the DB read-only and detect the source shape.** Connect with the
   read-only credential; refuse to proceed if the connection is writable or the
   credential can mutate. Locate the rule row source (e.g. `table:RULE_DEFINITION`,
   a view, or a "ruleflow" grouping). Read the row count up front — it is the
   HARVEST advance-guard input (`rowCount > 0`).

2. **Snapshot deterministically and record `ruleSnapshotHash`.** Read **all** rows
   in a stable, deterministic order (sort by primary key) so the hash is
   reproducible. Compute `ruleSnapshotHash = sha256` over the canonicalized row set
   (each row's primary key + verbatim JS + the metadata columns, serialized in a
   pinned field order). This hash is the spine of reproducibility — the oracle is
   later stood up with *exactly* this snapshot (`equivalence-and-replay.md` §1, §7),
   and every L1–L5 fact is stamped with it. Write the **snapshot manifest** before
   emitting nodes.

3. **Detect the engine dialect.** Determine which JS engine the legacy runtime uses
   — **GraalJS**, **Nashorn**, or **Rhino** — from the runtime config, the DB
   metadata, or telltale syntax/builtins in the rule bodies (Nashorn `load()`/
   `Java.type`, Rhino `importClass`/`importPackage`/E4X, GraalJS polyglot calls).
   Record it on the `RuleSet` (`engine`). This matters downstream: the analyzer must
   parse with the right dialect, and the oracle must run the **same** engine the
   rules were authored against (the default oracle is `old-engine@graaljs`; a
   mismatch is a finding to surface, not to paper over).

4. **Emit the `RuleSet` node.** One per harvested rule set:
   `{name, source, ruleCount, engine, ruleSnapshotHash}`. GID
   `<ruleSet>::RuleSet::<name>`.

5. **Emit one `RawRule` node per row, verbatim.** Copy the rule **exactly as
   stored** — never normalize, reformat, or "fix" the JS; L0 is the ground truth the
   oracle replays. For each row capture:
   - `ruleId` (the DB primary key — the stable `localKey`), `name`, and `js` (the
     verbatim rule body).
   - `priority` (the engine's evaluation-order key; **may be null** → record null,
     meaning insertion order governs — do not invent one).
   - `marketTag` / `productTag` — **UNTRUSTED hints**. Copy them, but stamp them as
     hints, not truth: applicability is decided in L2 from the *guards*, and tags
     frequently disagree with guards. Never let a tag stand in for a guard.
   - `enabled`, `activeFrom`, `activeTo` (the activation window), `version`, `owner`.
   - `lastFiredObserved` — backfilled from the trace store if available
     (`provenance.analysis = "observed"` for this field); leave absent if no trace
     coverage. This feeds dead-rule detection in L2 (`expired`/low-fire evidence) —
     but absence in traces is **not** by itself proof a rule is dead.
   GID `<ruleSet>::RawRule::<ruleId>`. `loc` records the source row reference.

6. **Extract declared `ContextKey` nodes.** Scan each rule body for the keys it
   touches on the context map (`ctx.<key>`, `ctx['<key>']`, dotted paths like
   `customer.tier`) and emit one `ContextKey` per distinct path with `firstSeenIn`
   = the first rule that references it. **L0 records the raw key string only** — it
   does **not** resolve type or role (input/output/intermediate); that is L1's
   `ContextSchema`/`ContextField` inference. Where a key is computed dynamically
   (bracket access with a non-literal), record the literal keys you can see and
   leave the dynamic access for the analyzer to flag as `dynamic` + Gap.

7. **Write to the graph with provenance.** Stamp every node with
   `provenance.stage = "rule-harvester"`, `provenance.tool`, `provenance.runId`, and
   `provenance.ruleSnapshotHash`. Write live (Bolt) or portable
   (`nodes.ndjson`). Re-harvest is idempotent: re-running against an unchanged DB
   yields the same `ruleSnapshotHash` and re-stamps `runId`; a **changed** hash is
   surfaced as drift, never silently merged.

## Handling DB & dialect edge cases (and how to record them)

- **Null `priority`.** Record `null` — it is meaningful (insertion order governs).
  Do not synthesize a priority; the analyzer/planner derive `PRECEDES`/conflict
  order, and faking one corrupts that.
- **Disabled / out-of-window rows.** Still harvest them verbatim (with
  `enabled=false` or the window dates). They are **not** dropped at L0 — the
  `disabled`/`expired` dead-rule verdict is L2's call, with evidence and a human
  gate. L0's job is completeness.
- **Mistagged rows.** Copy `marketTag`/`productTag` as-is; do not "correct" them.
  The tag-vs-guard mismatch is a *deliverable finding* later, not a harvest fix.
- **Engine-specific syntax** (Nashorn `Java.type`, Rhino E4X/`importClass`, Graal
  polyglot). Capture verbatim and record the detected `engine`; note any construct
  that pins a non-default engine so the analyzer parses with the right dialect and
  the oracle is stood up on the matching runtime.
- **Sensitive fields in rule bodies/metadata.** If the snapshot must be masked,
  masking is **deterministic** (so replay is stable) and recorded in the manifest
  (`maskingApplied`); never apply a non-reproducible transform to L0.
- **Duplicate primary keys / malformed rows.** A duplicate `ruleId` or an
  unreadable row is a harvest integrity failure — surface it (and raise a
  `Question` if it blocks completeness) rather than dropping the row.

## Graph writes (exact L0 mapping)

| Source fact | Node `kind` | Key props |
|-------------|-------------|-----------|
| the rule set / source table | `RuleSet` | `name`, `source`, `ruleCount`, `engine`, `ruleSnapshotHash` |
| one rule row (verbatim) | `RawRule` | `ruleId`, `name`, `js`, `priority`, `marketTag`, `productTag`, `enabled`, `activeFrom`, `activeTo`, `version`, `owner`, `lastFiredObserved` |
| a key referenced on the context map | `ContextKey` | `path`, `firstSeenIn` |

> No edges are emitted at L0. L1 (`rule-analyzer`) hangs `READS`/`WRITES`/
> `GUARDED_BY`/`CALLS_EXTERNAL` off these `RawRule` and `ContextKey` nodes.

## Quality & invariants

Enforce before commit; a violation is a bug in L0, not a downstream problem.

- **Read-only on the DB, always.** No writable transaction is ever opened; refuse to
  run on a writable credential. This is a hard safety invariant (system-design §6).
- **Verbatim & complete.** Every row in the source becomes exactly one `RawRule`
  with its JS byte-for-byte; `RuleSet.ruleCount` equals the number of `RawRule`
  nodes equals the snapshot `rowCount`. No row dropped, none reformatted.
- **Snapshot is pinned & reproducible.** `ruleSnapshotHash` is computed over a
  deterministic ordering and recorded on the `RuleSet` and every node's provenance;
  re-harvesting unchanged data reproduces it exactly.
- **Tags are marked UNTRUSTED.** `marketTag`/`productTag` are copied but never
  treated as applicability — that is decided in L2 from guards.
- **L0 only.** Do not emit L1+ kinds, do not infer types/roles/applicability/
  liveness. Treat unknown kinds defensively on read (forward-compat, ontology §5).
- **Every node has provenance + the snapshot hash.** `provenance.stage =
  "rule-harvester"`, a concrete `provenance.tool`, the `runId`, and the
  `ruleSnapshotHash`.

## Definition of done

The L0 subgraph for the rule set is complete and verbatim: one `RuleSet` node
recording the detected `engine` and the `ruleSnapshotHash`; one `RawRule` per DB row
with its JS captured byte-for-byte and all metadata (priority, untrusted tags,
enabled flag, active window, version, owner, and `lastFiredObserved` where traces
exist); every declared `ContextKey` cataloged with `firstSeenIn`; the **snapshot
manifest** written and the hash reproducible; the DB never mutated; and every node
carrying full provenance stamped with the snapshot hash. The orchestrator can now
advance the run to ANALYZE.
