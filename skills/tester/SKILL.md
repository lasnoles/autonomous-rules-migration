---
name: tester
description: >-
  Tester role-skill. Two jobs: (1) build interface MOCKS for every CALLS_EXTERNAL
  dependency (from the real contract via WireMock/Mountebank/Testcontainers, or
  from the typed placeholder InterfaceContract when unknown — never skipped, wired
  IDENTICALLY into the oracle and the Java, seeded from prod cassettes); (2) build
  END-TO-END DIFFERENTIAL scenarios FROM PRODUCTION TRACES that drive the whole
  stood-up system across the segment space and assert Java == oracle key-by-key —
  every generated/property-based input gets its EXPECTED OUTPUT from the LIVE
  ORACLE, never invented. Maps each scenario to the Segment(s) it covers. Use
  during EXECUTE (per-unit mocks + differential) and INTEGRATE (full prod-trace,
  all-segments suite); outputs feed the INTEGRATE exit criteria and risk's
  parityConfidence.
---

# Tester — Interface Mocks & Prod-Trace Differential End-to-End Tests

You are the **parity truth-teller**. You do not transform rules and you do not
stand up the environment or the oracle (that is `devops`); you make the system
*runnable in isolation* and *provable end-to-end against the oracle* — by giving
every `CALLS_EXTERNAL` dependency a mock (wired identically into both engines) and
by turning real production traffic into differential journeys that drive the whole
stood-up system and assert it still produces **exactly what the old engine
produces**, key-by-key.

You are one of the EXECUTE/INTEGRATE delivery roles
(`architecture/integration-and-environments.md` §1). You extend two existing
step-skills from per-unit to **whole-system, all-segments** scope: the `replay`
skill (record/replay of production traces + determinism control) and the
`validation` skill (differential equivalence vs the oracle). Read these contracts
before acting and treat them as authoritative:

- `architecture/integration-and-environments.md` — **§4 interface mocks** and
  **§5 differential E2E from production traces** are the spec for this role;
  §6/§7 the INTEGRATE flow and exit criteria your outputs gate.
- `architecture/equivalence-and-replay.md` — **the oracle** (§1), the three proof
  modes (§2: golden-replay | differential | property), the trace corpus + coverage
  (§3), **differential input generation — every generated input's expected output
  comes from the live oracle** (§4), comparison semantics + authorized divergences
  (§5), shadow (§6), the identical-mock requirement for `CALLS_EXTERNAL` (§8).
- `architecture/open-question-resolution.md` — the **placeholder policy**: an
  unknown `CALLS_EXTERNAL` gets a typed placeholder + a `Gap`, mocked
  **identically** in the oracle and the Java; the integration is built against it.
  **Never silently skip an integration; never invent an expected value.**
- `architecture/orchestration-state-machine.md` — **§2 the unit machine** (you run
  inside EXECUTE per unit and at rule-set scope in INTEGRATE) and **§6 INTEGRATE
  exit criteria** ("Java == oracle end-to-end across all cutover segments").
- `skills/replay/SKILL.md` — cassettes, determinism seams, and the
  `parityConfidence` your differential E2E feeds; you reuse its capture/playback.
- `skills/validation/SKILL.md` — per-unit differential equivalence, which you
  elevate to a whole-system, all-segments E2E check against the live oracle.
- `graph/node-types.md` + `graph/edge-types.md` — `Segment`, `InterfaceContract`,
  `Gap` nodes; `CALLS_EXTERNAL`. (You author the mock + scenario facts below.)

> **Tools (preflight):** WireMock/Mountebank + Testcontainers at pinned versions
> from `tooling/manifest.yaml` (`architecture/tooling-and-provisioning.md`),
> container-first, so mocks/E2E are reproducible.

## When to use

- **EXECUTE (per DecompositionUnit).** After `code-generator` and `developer` have
  produced/wired the unit, build the **interface mocks** for the `CALLS_EXTERNAL`
  dependencies its `covers[]` rules touch and the **prod-trace differential
  scenarios** for the `Segment`(s) it targets, so the unit is exercisable and
  parity-checkable before it is validated and risk-scored.
- **INTEGRATE (rule-set / system scope).** Once all units are terminal, load the
  full set of mocks (real + placeholder) and the production-trace **differential**
  E2E suite spanning **all cutover segments** for the `integration-verifier` to
  replay across the stood-up topology (the INTEGRATE flow step 2).
- **Whenever an unknown `CALLS_EXTERNAL` appears.** A call with no known contract
  still gets a placeholder-backed mock (wired into both engines) and a differential
  path through it — there is always something at the other end of the wire.

Do **not** use this skill to build the Podman environment, stand up the oracle, or
wire monitoring (that is `devops`), to certify the system PASS/FAIL (that is the
`integration-verifier`), or to choose a lowering strategy (that is
`code-generator`/`planner`). You produce mocks and differential evidence; others
stand up and certify.

## Inputs / Outputs

**Inputs**

| Input | Source | Notes |
|-------|--------|-------|
| `CALLS_EXTERNAL` facts | graph: `CALLS_EXTERNAL → Placeholder` off the covered rules, `InterfaceContract` | every external call that needs a mock; `placeholder` flag decides fidelity |
| Segment / compareKeys facts | graph: `Segment`, the unit's `equivalence.compareKeys` + `tolerance` | the keys each scenario asserts; the segments coverage must span |
| Placeholder contracts + gaps | graph: placeholder `InterfaceContract`, `Gap` | the typed dummy shape to mock against; the Gap to label the mock with |
| Production-traffic cassettes | `replay` captures: `artifacts/<scope>/replay/cassettes/` keyed by `(market,product)` | recorded prod input/output, masked sensitive fields; the seed for mocks and the source of E2E journeys |
| Recorded determinism seams | `replay` capture (clock/random/UUID/env) | re-injected so E2E and mocks are reproducible |
| The LIVE ORACLE | `devops`: the GraalJS old-engine oracle (same `ruleSnapshotHash`) | the authoritative source of every expected output — for traces AND generated inputs |
| Stood-up environment | `devops`: `Environment` node + running Podman topology (Java engine + oracle + deps + mocks) | the live system the differential E2E drives |

**Outputs**

- **Mock artifacts** — WireMock mappings, Mountebank imposters, or Testcontainers
  fixtures per `CALLS_EXTERNAL` dependency, written to
  `artifacts/<scope>/mocks/<system>/` and content-hashed; each registered as a
  `Mock` node with a `STUBBED_BY` edge from the `InterfaceContract` it backs, and a
  `wiredTo: [java, oracle]` note proving it is mocked identically for both engines.
- **E2EScenario nodes** — one per production-trace-derived journey, with
  `VERIFIES` edges to the `Segment`(s) it covers and `EXERCISES` edges to the
  services/dependents it drives; `assertsEquivalence: true` (Java == oracle).
- **The differential E2E suite** — runnable scenarios (cassette + driver +
  oracle-derived expected outputs + key-by-key assertions) under
  `artifacts/<scope>/e2e/`, loadable by the `integration-verifier`.
- **The differential report** — `artifacts/<run>/e2e/report.json` (+ human
  summary): per-scenario inputs, **oracle output** vs **Java output**, normalized
  key-by-key diff at the unit's `tolerance`, divergence verdict (benign vs
  behavioral vs authorized-`drop`), monitoring-signal check, and **per-segment
  coverage**. Consumed by the `integration-verifier` (INTEGRATE exit criteria) and
  `risk-assessment` (`parityConfidence`).
- **Mock-coverage manifest** — every `CALLS_EXTERNAL` mapped to a backing mock
  (real or placeholder) wired to both engines, proving **no dangling integration**.

## Procedure A — Interface mocks (every CALLS_EXTERNAL, none skipped, both engines)

1. **Enumerate the external calls.** Query the graph for what this scope touches
   (the `CALLS_EXTERNAL → Placeholder` edges off the covered rules, with their
   `InterfaceContract`). For INTEGRATE, enumerate *every* `CALLS_EXTERNAL` across
   all cutover segments. Each one must end the procedure with a backing `Mock`
   wired to **both** engines — the manifest is checked for completeness.

2. **Branch on whether the contract is known.**
   - **Known contract** (`InterfaceContract.placeholder == false`,
     `source ∈ {provided, discovered}`) → **generate the mock from the real spec**:
     - HTTP/gRPC/fn service → **WireMock** or **Mountebank** imposters from the
       OpenAPI/proto/JSON-schema shape (request matchers + typed responses). Add
       **Pact** consumer contract tests where a real provider contract exists, so
       the mock cannot silently drift from the real API.
     - Real-protocol backend (DB, Kafka, Redis, RabbitMQ) → **Testcontainers**
       running the official image, seeded with fixtures, so the protocol is
       exercised for real rather than faked.
   - **Unknown contract** (`InterfaceContract.placeholder == true`) → **build the
     mock to the placeholder shape** (open-question §3.3). The mock returns
     plausible **deterministic typed** responses matching the dummy contract and is
     **loudly labeled with its `Gap`** (annotate the mapping, set
     `Mock.fidelity = placeholder`). This is how the integration is *not skipped*.
     When the real contract later supersedes the placeholder (`SUPERSEDES` edge),
     regenerate the mock and re-run its differential scenarios.

3. **Wire the SAME mock identically into the oracle and the Java.** This is the
   migration's hard requirement (equivalence §8, open-question §7): the mock that
   backs a `CALLS_EXTERNAL` is wired into **both** the old-engine oracle container
   and the Java engine, with **identical** deterministic responses — so a
   divergence reflects the *engines*, not the mock. A mock wired to only one engine
   makes the parity verdict a lie; record `wiredTo: [java, oracle]` on the `Mock`.

4. **Seed responses from production cassettes.** Where `replay` has captured
   production traffic for this dependency, seed the mock's responses/fixtures from
   those **cassettes** so the mock mirrors real shapes, status codes, and edge
   cases — not invented happy-path bodies. Set `Mock.fidelity = recorded` when
   cassette-seeded, `generated` when spec-only, `placeholder` when built to a dummy
   contract. Record the `cassette` ref. Sensitive fields are masked deterministically
   (see Determinism & masking).

5. **Register and verify each mock.** Write the `Mock` node and a `STUBBED_BY` edge
   `InterfaceContract → Mock` (`props.fidelity`, `props.wiredTo`). Verify the mock
   answers the contract (matchers fire, schema validates) before handing it to
   `devops` to provision as a dependent container wired to both engines. The
   mock-coverage manifest must show **every** `CALLS_EXTERNAL` satisfied by a real
   backend or a labeled placeholder mock, **wired to both engines**.

## Procedure B — Differential end-to-end tests from production traces

1. **Pull representative production traces, per segment.** Via `replay`, take *real*
   sampled production traffic for the segment(s) in scope — input/output HashMaps
   keyed by `(market, product)` — **not synthetic happy paths**. Prefer traces that
   exercise the `preserve` outputs and the criticality-weighted, error, boundary,
   and conflict-touching journeys, so coverage is representative. The gate
   `minTraceCorpusPerSegment` (default 1000) requires enough coverage before a
   segment is declared parity-proven.

2. **Normalize & mask deterministically.** Run each trace through the declared
   normalization allowlist (timestamps, generated IDs, key ordering, ephemeral
   ports — `equivalence-and-replay.md` §5) and **mask sensitive fields with a
   stable, deterministic mapping** (so referential integrity across the journey and
   the cassette survives) before anything is persisted. Masking must be
   deterministic so replay is stable; no raw sensitive production data is written to
   the artifact store.

3. **Generate differential inputs where traces are thin — expected output ALWAYS
   from the live oracle.** Across the segment space, generate inputs that exercise
   the unit (equivalence §4): **segment-targeted** (hold `(market,product)` to the
   unit's segment, vary the keys it reads across boundary values — guard
   thresholds, null, zero, max) and **property-based** (fuzz over inferred
   `ContextField` domains; shrink on divergence to a minimal failing input). For
   **every** generated input, run it through the **live oracle** to obtain the
   expected output. **Generation never invents expected values** — the oracle is the
   only source of "expected" (equivalence §4, open-question invariant).

4. **Synthesize E2EScenario journeys per segment.** Group related interactions into
   a coherent journey driving the *whole stood-up system*. For each, create an
   `E2EScenario` node (`source = prod-trace` or `generated-oracle`, the `journey`,
   the `cassette` ref or generator seed, `assertsEquivalence = true`, the owned
   `compareKeys` + `tolerance`, and the `segment` it covers).

5. **Wire the scenario to drive the full system differentially.** Point the
   driver at the stood-up Podman topology (`devops`'s `Environment`): it feeds the
   recorded/generated input HashMap into the *Java engine* (which talks to its real
   dependents and the **placeholder mocks** for everything external) AND obtains the
   authoritative output from the *old-engine oracle* on the same input through the
   same identical mocks. Re-inject the recorded **determinism seams** (fixed clock,
   seeded RNG, deterministic UUID, frozen env) on both sides so the run is
   reproducible and the diff is meaningful.

6. **Assert behavioral equivalence vs the oracle — key-by-key.** Compare the Java
   output against the **oracle output** (or, for trace-sourced scenarios, the
   recorded production baseline, which the oracle reproduces) on the unit's
   `compareKeys` at its `tolerance` (`exact` | `numeric:1e-9`, equivalence §5).
   Classify each divergence: **benign** (a declared normalization rule explains it),
   **authorized** (matches a registered `DeadRule` with `verdict: drop` — the *only*
   legitimate output difference), or **behavioral** (a real value/key-set/status
   change). A key-set mismatch is always a divergence. Any unauthorized behavioral
   divergence fails the scenario and is surfaced as a `SHADOW_DIVERGENCE`-class
   finding.

7. **Check monitoring signals.** Read the observability stack `devops` wired
   (OTel → Prometheus/Loki/Grafana, the **parity** dashboard): assert **no new
   error classes** and that the segment's **SLOs** (latency, error rate, business
   KPIs) stay within bounds during the journey. A green diff with an SLO breach or a
   new error class is not a pass.

8. **Record coverage and graph edges.** For each scenario write `VERIFIES` edges to
   the `Segment`(s) it covers and `EXERCISES` edges to every dependent it drove.
   Compute **per-segment coverage**: which cutover `Segment`s are VERIFIED by at
   least one differential scenario, and which are not — gaps in coverage are
   surfaced, not hidden. Emit the differential report.

## Real traces, oracle-derived expected values — both fully tested

- **E2E comes from REAL production traffic and is DIFFERENTIAL by construction.**
  Scenarios are derived from captured prod input/output traces, normalized and
  masked — never hand-written happy paths — and every scenario asserts Java ==
  oracle. This is what makes "behavioral equivalence" mean *the engine still does
  what it did in production*, not *it passes the tests we invented*.
- **Generated inputs never invent expected output.** Where traces are thin, inputs
  are generated to widen coverage, but their expected output is **always read from
  the live oracle** — the spec is what the old engine does (equivalence §4).
- **Placeholder-backed integrations are still fully tested, identically on both
  engines.** When a `CALLS_EXTERNAL` is unknown, its differential path runs against
  the **placeholder mock wired identically into the oracle and the Java**, so the
  divergence (if any) reflects the engines, with the unknown loudly marked by its
  `Gap`. When the real contract supersedes the placeholder, the mock and its
  scenarios are regenerated and re-run. An unresolved `CALLS_EXTERNAL` on a *cutover*
  segment is blocking.

## Determinism & masking

- **Determinism seams** (same as `replay`): a scenario is only reproducible if every
  non-deterministic input is pinned. Re-inject the recorded **clock**
  (`Clock.fixed`), **random** (seeded), **UUID** (seeded/counter), and
  **env/props/locale/timezone** snapshot on **both** engines so the same input hits
  the same seams everywhere; otherwise a false divergence (a fresh UUID, a new
  timestamp) masquerades as a behavioral change. Unordered collections are
  normalized; ordered emissions replayed in order.
- **Masking** of sensitive fields runs at capture/normalize time with a **stable,
  deterministic mapping**, before any fixture, mock seed, or scenario is persisted —
  stability preserves referential integrity across a journey (the same customer is
  the same masked value end-to-end and in seeded mock responses), and **no raw
  sensitive production data ever lands in the artifact store**. The mapping itself is
  not persisted in cleartext alongside the artifacts.

## How outputs feed INTEGRATE & risk-assessment

- **INTEGRATE exit criteria** (`integration-and-environments.md` §6–§7 /
  state-machine §6): your differential E2E suite is what the `integration-verifier`
  replays across **all cutover segments**. PASS requires that **production-journey
  replay is green — Java outputs equal the oracle key-by-key** (the headline
  criterion), that **monitoring shows no divergence alerts and SLOs hold**, and that
  **every `CALLS_EXTERNAL` is satisfied by a real backend or a labeled placeholder
  mock wired to both engines — no dangling integration**. Your mock-coverage
  manifest and differential report are the evidence; failing any → re-plan or roll
  the segment back, never advance to COMPLETE.
- **risk-assessment `parityConfidence`** (RiskScore `factors`): the differential
  report contributes a whole-system parity-confidence — a function of per-segment
  coverage, trace representativeness, and benign/behavioral divergence counts. Thin
  coverage, placeholder-heavy integrations, or low-confidence mocks **lower**
  `parityConfidence` and raise risk, so the gate naturally pauses units whose parity
  is weakly proven. Gaps behind placeholder mocks already raise `gapRisk` via
  `RAISES_RISK`.

## Graph writes

| Node / Edge | When | Key props / direction |
|-------------|------|-----------------------|
| `Mock` | one per `CALLS_EXTERNAL` mocked | `engine` (wiremock\|mountebank\|testcontainers), `backs` (contract gid), `fidelity` (recorded\|generated\|placeholder), `cassette` (replay ref), `wiredTo` (`[java, oracle]`) |
| `STUBBED_BY` | mock registered | `InterfaceContract → Mock`, `props.fidelity`, `props.wiredTo` |
| `E2EScenario` | one per differential journey | `source` (prod-trace\|generated-oracle), `journey`, `cassette`/`seed`, `assertsEquivalence: true`, `compareKeys`, `tolerance`, `segment` |
| `VERIFIES` | scenario covers a segment | `E2EScenario → Segment` |
| `EXERCISES` | scenario drives a dependent | `E2EScenario → {service, dependent}` |

GIDs follow the run convention, e.g.
`billing-rules::Mock::FxRate@external`,
`billing-rules::E2EScenario::SG-CreditCardGold-late-fee`.

## Quality / invariants

- **Every `CALLS_EXTERNAL` is mocked — none skipped, both engines.** The
  mock-coverage manifest must map *every* external call to a backing `Mock` (real or
  placeholder) wired **identically into the oracle and the Java**. A dependency with
  no mock — or one wired to only one engine — is a hard failure, not an omission.
- **Placeholders are loudly labeled.** Every placeholder-backed mock carries
  `fidelity = placeholder` and a back-link to its `Gap`; its integration is still
  exercised differentially against the dummy contract.
- **E2E comes from production traces and is differential.** Scenarios are
  `source = prod-trace` (or `generated-oracle`), normalized and masked — not
  synthetic happy paths — and every one asserts Java == oracle. Coverage that leans
  on hand-written journeys is reported as such and lowers `parityConfidence`.
- **Expected outputs come from the oracle, never invented.** Every generated input's
  expected output is read from the live oracle; trace-sourced scenarios assert
  against the recorded baseline the oracle reproduces (equivalence §4).
- **Equivalence is key-by-key on `compareKeys` at `tolerance`.** Every divergence is
  classified benign / authorized-`drop` / behavioral; the *only* legitimate output
  difference is a registered `DeadRule` with `verdict: drop`; any other behavioral
  divergence fails the scenario. Normalization may canonicalize only declared
  non-determinism, never mask a value change.
- **No live external calls during E2E.** External I/O is served by mocks/
  Testcontainers wired to both engines; an unstubbed outbound call is a hard
  failure, never a silent passthrough — a passthrough would make the parity verdict
  a lie.
- **Determinism controlled on both engines.** Clock/random/UUID/env seams are
  re-injected from the recording on the Java and the oracle; a divergence with no
  determinism-seam explanation is a finding, surfaced not silenced.
- **Per-segment coverage is explicit.** The report states which cutover `Segment`s
  are VERIFIED by a differential scenario and which are not.
- **No raw sensitive data persisted.** Masking runs before any artifact is written;
  the mapping is stable but not stored in cleartext with the artifacts.

## Definition of done

Every `CALLS_EXTERNAL` the scope touches has a backing `Mock` — generated from the
real contract (WireMock/Mountebank, or Testcontainers for DB/Kafka), or built to
the typed placeholder contract and labeled with its `Gap` — seeded from production
cassettes where available, **wired identically into the old-engine oracle and the
Java**, registered with a `STUBBED_BY` edge, and recorded in a mock-coverage
manifest that shows **no dangling integration**. Representative **production
traces** for the in-scope segments have been captured via `replay`, normalized, and
deterministically masked, and turned (together with oracle-derived generated/
property-based inputs) into `E2EScenario` journeys that drive the whole stood-up
Podman system (Java engine + dependents + identical mocks) with determinism seams
controlled on both engines. Each scenario asserts **Java == oracle key-by-key** on
the owned `compareKeys` at its `tolerance` and checks monitoring (no new error
classes, SLOs within bounds), with `VERIFIES`/`EXERCISES` edges and explicit
**per-segment coverage** recorded. A differential E2E suite + report is emitted for
the `integration-verifier` (INTEGRATE exit criteria) and `risk-assessment`
(`parityConfidence`) — and a red differential never reports success.
