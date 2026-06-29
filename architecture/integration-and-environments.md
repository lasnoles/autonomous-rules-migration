# Integration, Environments & End-to-End Verification

Migrating a rules engine is not "done" until the **whole system runs end-to-end** —
the new Java engine, the old-engine oracle it is proven against, the dependent
systems the rules reach into, monitoring, and realistic production traffic replayed
across *every* cutover segment. This document defines the delivery roles, how the
oracle and dependent environments are stood up (Podman), how interfaces are mocked,
how end-to-end differential tests are built from production traces, and what "the
system works" means as an exit criterion.

This is the **INTEGRATE** stage (after EXECUTE, before COMPLETE in the run machine,
`orchestration-state-machine.md` §1) and the **role model** for the EXECUTE phase.

## 1. EXECUTE & INTEGRATE roles

During EXECUTE and INTEGRATE the orchestrator dispatches collaborating roles (each a
skill under `skills/`, part of the 15-skill set). They are distinct
responsibilities, not distinct people — the autopilot plays all of them.

| Role | Skill | Owns |
|------|-------|------|
| **Developer** | `developer` | Finishes the generated migration code for a `DecompositionUnit` (anything the recipe/codemod/LLM-fallback left as an assumption); wires the typed `Context` / `BoundaryAdapter` / `Step` pipeline against real or placeholder interfaces; keeps the build green. |
| **DevOps** | `devops` | Builds & runs the new Java engine, the **old-engine oracle**, dependents, and **monitoring/observability** as **Podman** containers/pods; manages env lifecycle. |
| **Tester** | `tester` | Builds **interface mocks** (real contracts where known, placeholders where not) and **end-to-end differential scenarios from production traces**. |
| **Integration Verifier** | `integration-verifier` | Owns the INTEGRATE stage: stands the full system up, replays production journeys across all cutover segments, reads monitoring, and certifies **Java == oracle** end-to-end. |

The `code-generator` produces the mechanical Java (recipe → codemod → llm-fallback,
`decomposition-ir.md` §2 `strategy`); the **developer** role finishes anything left
as an assumption, wires integrations (including against placeholders), and resolves
build issues.

## 2. Environments via Podman (DevOps)

Every environment is **ephemeral, reproducible, and rootless**. DevOps materializes
a runnable system from the graph's facts, and crucially stands up **both engines** so
equivalence can be measured.

- **Containerize the new Java engine** (multi-stage build, pinned base image, the
  run's pinned JDK — `tooling-and-provisioning.md`). This is the generated common
  core + segment modules + decision tables + the `RuleEngineFacade` seam.
- **Stand up the old-engine oracle** — GraalJS loaded with the **exact rule
  snapshot** (`ruleSnapshotHash`), tagged `oracleImageDigest`
  (`equivalence-and-replay.md` §1, `tooling-and-provisioning.md` §6). It is the
  behavior ground truth: the same image serves validation, the live shadow
  comparator, and INTEGRATE's E2E replay. **The Java engine and the oracle are
  always brought up from the same `ruleSnapshotHash`** — comparing against a
  drifted oracle would corrupt every verdict.
- **Stand up every dependent system** a rule reaches into:
  - Known real dependents (DB, cache, broker) → official images
    (`postgres`, `redis`, `rabbitmq`) seeded with fixtures.
  - **Unknown dependents — every `CALLS_EXTERNAL` placeholder** (`edge-types.md`) →
    a **mock service container** built to the placeholder `InterfaceContract`
    (§4). *Integration is never skipped* — there is always something at the other
    end of the wire, and it is mocked **identically for the oracle and the Java** so
    parity is meaningful.
- **Compose the topology** with rootless Podman:
  - `podman play kube <pod-spec.yaml>` or `podman-compose -f environment.yaml up`,
  - a dedicated `podman network` per environment for isolation,
  - **health checks** on every service so readiness is deterministic.
- Environments are recorded as `Environment` facts (services, images, monitoring
  endpoints, `oracleImageDigest`, `ruleSnapshotHash`) so a run is reproducible.

Example topology the devops role generates:

```yaml
# environment.yaml (rendered by devops from graph facts)
services:
  rules-java-engine: { image: localhost/rules-java-engine:run-xyz, ports: ["8080"], healthcheck: /actuator/health }
  old-engine-oracle: { image: localhost/old-engine-oracle:run-xyz, note: "GraalJS @ ruleSnapshotHash sha256:… — the ORACLE" }
  postgres:          { image: docker.io/postgres:16, env: {...}, seed: fixtures/billing.sql }
  rabbitmq:          { image: docker.io/rabbitmq:3-management }
  pricing-service:   { image: localhost/mock-pricing-service:run-xyz, note: "PLACEHOLDER mock for CALLS_EXTERNAL (Gap G-7)" }
observability:
  otel-collector:    { image: docker.io/otel/opentelemetry-collector }
  prometheus:        { image: docker.io/prom/prometheus, scrape: [rules-java-engine, old-engine-oracle] }
  grafana:           { image: docker.io/grafana/grafana, dashboards: [rules-parity, segment-cutover] }
  loki:              { image: docker.io/grafana/loki }
```

## 3. Monitoring & observability (DevOps)

The env ships with an observability stack so end-to-end behavior — and above all
**divergence** — is *visible*, not assumed:

- **Traces/metrics/logs** via an OpenTelemetry collector → Prometheus (metrics),
  Loki (logs), Grafana (dashboards). The headline dashboards are **parity** (Java
  vs oracle divergence rate per segment) and **segment-cutover** (which segments are
  `old`/`shadow`/`java`, `cutover-and-seams.md` §2).
- **SLOs from the Target Spec** (latency, error rate, business KPIs) become
  Prometheus alert rules and Grafana panels.
- The shadow and trailing-shadow windows (`cutover-and-seams.md` §4) read these
  signals: a divergence-rate breach during shadow blocks cutover; during
  trailing-shadow it triggers the O(1) rollback (`route → old`).

## 4. Interface mocks (Tester)

For every external interface a rule reaches into (`CALLS_EXTERNAL → Placeholder`,
`edge-types.md`), the tester builds a mock so the system is runnable and the
oracle/Java comparison is exercised:

- **Known contracts** → mocks generated from the real spec (OpenAPI/proto/schema)
  via service virtualization (**WireMock**, **Mountebank**) or **Testcontainers**
  for real-protocol backends (DB, Kafka).
- **Unknown contracts (placeholders)** → a mock built to the placeholder
  `InterfaceContract` shape (the typed placeholder raised when an unknown external
  call is hit, `system-design.md` §2.6, `decomposition-ir.md` §6 `openFields`). It
  returns plausible **deterministic** typed responses and is loudly labeled with its
  `Gap`. The same mock is wired to **both** the oracle and the Java engine so a
  divergence reflects the engines, not the mock (`equivalence-and-replay.md` §8).
- Mocks are seeded, where possible, from **recorded production traces** so responses
  mirror real-world shapes — and determinism seams (clock/random/UUID) are pinned so
  replay is stable.

This is how integration is **never skipped**: the placeholder mock stands in for the
unknown system so the path is exercised end-to-end, with the `Gap` tracked until
resolved. An unresolved `CALLS_EXTERNAL` on a *cutover* segment is blocking (§6).

## 5. End-to-end differential scenarios from production traces (Tester)

The E2E suite is built from **real production traffic**, not synthetic happy paths,
and is **differential** by construction — every scenario asserts Java == oracle:

1. `replay` captures production input/output traces (the corpus,
   `equivalence-and-replay.md` §3) keyed by `(market, product)`, determinism seams
   controlled, sensitive fields deterministically masked.
2. The tester turns representative traces — spanning **all cutover segments** — into
   end-to-end scenarios that drive the *whole stood-up system* (Java engine +
   dependents + mocks) through real user journeys.
3. Each scenario asserts **key-by-key equivalence** vs the oracle on each unit's
   `compareKeys`, at the unit's `tolerance` (`exact` | `numeric:1e-9`,
   `equivalence-and-replay.md` §5). The *only* authorized divergence is a registered
   `DeadRule` with `verdict: drop`; any other divergence fails.
4. Scenarios map to `Segment` nodes so coverage of every cutover segment is explicit.

This reuses and extends the `replay` skill (record/replay + determinism) and the
`validation` skill (differential equivalence), elevated from per-unit to
**whole-system, all-segments**.

## 6. The INTEGRATE stage — "is the end-to-end system equivalent?"

After all units in the rule set are terminal (`orchestration-state-machine.md` §2),
the `integration-verifier` runs INTEGRATE:

```
1. devops:   bring up Java engine + old-engine oracle (same ruleSnapshotHash)
             + dependents + placeholder mocks + monitoring (Podman)
2. tester:   load mocks (real + placeholder) and the prod-trace differential E2E suite
3. verify:   replay production journeys end-to-end across ALL cutover segments
4. compare:  assert Java == oracle key-by-key on each segment's compareKeys
5. observe:  read monitoring — divergence rate, errors, latency, SLOs
6. certify:  PASS only if E2E differential green AND SLOs met AND no unresolved
             blocking Gap/Question on any cutover segment
```

## 7. INTEGRATE exit criteria

These mirror `orchestration-state-machine.md` §6 (the run does not advance to
COMPLETE unless **all** hold):

- Full topology comes up healthy under Podman — the **Java engine + the old-engine
  oracle (same `ruleSnapshotHash`) + dependents** — all health checks green.
- End-to-end **production-journey replay** is green: for a held-out trace set
  spanning **all cutover segments**, Java outputs equal the oracle **key-by-key**.
- No segment left in a non-terminal state; no `drop` dead-rule without sign-off
  (`requireHumanFor: dead-rule-prune`).
- **No dangling `CALLS_EXTERNAL` placeholder** on a cutover segment — every external
  dependency is satisfied by a real backend or a labeled, deterministic placeholder
  mock wired identically to oracle and Java. No dangling integration.
- Monitoring shows **no divergence alerts** in the trailing-shadow window
  (`cutover-and-seams.md` §4) and SLOs within target-spec bounds.
- No open blocking `Question` or `Gap` on a cutover segment.

On failure → feed back to the planner (re-strategy / re-select playbook) or roll the
affected segment back (`route → old`, O(1)); the run never reaches COMPLETE claiming
success when the E2E differential is red.

Never advance to COMPLETE with a red E2E or an open blocking question on a cutover
segment (`orchestration-state-machine.md` §6).

## 8. Cross-segment end-to-end

Because the seam routes per `(market, product)` and the graph spans the whole rule
set, INTEGRATE composes **all cutover segments at once** in one Podman topology and
replays cross-segment production journeys through the single `RuleEngineFacade` —
proving the *engine as a whole*, not just each segment in isolation, is equivalent to
the old engine before the run completes.
