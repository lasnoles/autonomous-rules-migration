# Tooling & Provisioning

How the autopilot's tools — a JS parser/AST, the old-engine runtime (GraalJS) that
serves as the oracle, the JDK + build tool for the generated Java, the graph DB,
Podman, and a trace-store reader — get onto whatever machine a run executes on,
**portably across environments without sacrificing reproducibility.** The rule that
makes both possible:

> **Declare the *what* (pinned), adapt the *how* (per environment), and verify.**
> The install *mechanism* varies by host; the resulting toolchain never does.

This matters more here than in most migrations: the oracle's behavior **is** the
spec (`equivalence-and-replay.md` §1). If the GraalJS runtime version drifts, the
oracle's output can drift, and a parity claim becomes meaningless. Pinning the
oracle is pinning the ground truth.

## 1. Why not a fixed install script, and why not "let the agent install anything"

- A single `setup.sh` assumes one OS, one package manager, network access, and no
  corporate proxy — it breaks for half of all users. Not portable.
- Letting the agent ad-hoc install "latest" breaks the system's core guarantee:
  deterministic generation + reproducible parity verdicts. Two machines with two
  GraalJS versions could produce two different oracle outputs → a parity result
  that can't be reproduced by `replay` or audited.

The resolution is to split the two concerns:

| Concern | Environment-specific? | Where it lives |
|---------|----------------------|----------------|
| **What tools + pinned versions** | No | `tooling/manifest.yaml` |
| **How to install on this host** | Yes | the INTAKE preflight step (adapted by the agent) |
| **Proof it worked** | No | the per-tool `verify` command in the manifest |

## 2. The pinned toolchain (`tooling/manifest.yaml`)

The tools this project needs, each pinned and each with an `image` (container-first)
and a `verify`:

| Tool | Role in the pipeline | Stage(s) `usedBy` |
|------|---------------------|-------------------|
| **JS parser / AST** (e.g. `@babel/parser` / acorn, or GraalJS's parser) | parse each `RawRule.js`; extract `READS`/`WRITES`/`GUARDED_BY`/`Effect` for L1 | ANALYZE |
| **Old-engine runtime — GraalJS** | the **oracle**: runs the exact rule snapshot to produce authoritative output HashMaps | INTAKE (reachability), EXECUTE (validate/shadow), INTEGRATE |
| **JDK** (pinned, e.g. 21) | compile + run the generated common core / segment modules | EXECUTE, INTEGRATE |
| **Build tool — Maven or Gradle** (pinned) | build the generated Java target repo | EXECUTE, INTEGRATE |
| **Graph DB — Neo4j** (or in-mem driver) | the L0–L5 rule semantic graph | HARVEST → PLAN (all) |
| **Podman** | run the oracle, the Java engine, the graph DB, and dependents as rootless containers | INTAKE → INTEGRATE |
| **Trace-store reader** | read captured production input/output traces (the corpus) keyed by `(market,product)` | SEGMENT (cross-check), EXECUTE (golden-replay), INTEGRATE |

```yaml
# tooling/manifest.yaml  (excerpt — what, pinned; how, adapted at preflight)
tools:
  - name: js-ast
    version: "babel-parser@7.24.x"
    image: docker.io/library/node:20-alpine
    usedBy: [ANALYZE]
    verify: "node -e \"require('@babel/parser').parse('1')\" && echo OK"
    install: { npm: "npm i -g @babel/parser@7.24.x" }
  - name: oracle-graaljs            # THE ORACLE — behavior ground truth, pinned hard
    version: "graaljs@23.1.x (graalvm-ce 21)"
    image: localhost/old-engine-oracle:run-xyz   # built from the rule snapshot, see devops
    usedBy: [INTAKE, EXECUTE, INTEGRATE]
    verify: "js --version | grep 23.1"
    install: { sdkman: "sdk install java 21.0.x-graalce" }
  - name: jdk
    version: "21.0.x-tem"
    image: docker.io/library/eclipse-temurin:21
    usedBy: [EXECUTE, INTEGRATE]
    verify: "java -version 2>&1 | grep 21.0"
    install: { sdkman: "sdk install java 21.0.x-tem", winget: "EclipseAdoptium.Temurin.21.JDK" }
  - name: build
    version: "maven@3.9.x"
    image: docker.io/library/maven:3.9-eclipse-temurin-21
    usedBy: [EXECUTE, INTEGRATE]
    verify: "mvn -v | grep 3.9"
    install: { sdkman: "sdk install maven 3.9.x", apt: "apt-get install -y maven" }
  - name: graph
    version: "neo4j@5.x"
    image: docker.io/library/neo4j:5
    usedBy: [HARVEST, ANALYZE, SEGMENT, DECOMPOSE, PLAN]
    verify: "cypher-shell -v | grep 5."
  - name: podman
    version: "podman@5.x"
    usedBy: [INTAKE, EXECUTE, INTEGRATE]      # no image — it IS the runtime
    verify: "podman --version | grep ' 5.'"
    install: { brew: "brew install podman", apt: "apt-get install -y podman", winget: "RedHat.Podman" }
  - name: trace-reader
    version: "trace-store-cli@1.x"
    image: localhost/trace-store-cli:run-xyz
    usedBy: [SEGMENT, EXECUTE, INTEGRATE]
    verify: "trace-store-cli ping"
oracleSnapshot:
  ruleSnapshotHash: "sha256:…"      # the oracle image is built FOR this snapshot; both must match
```

## 3. The provisioning policy

1. **Pinned, never floating.** Every tool's version comes from
   `tooling/manifest.yaml`. The agent installs *that* version, not "latest". The
   GraalJS oracle is pinned hardest — it defines behavior.
2. **Prefer containers.** When a tool has an `image`, run it via Podman so host
   differences collapse — the most portable path, and it usually avoids host
   installs entirely (the `devops` role already runs the oracle, Java engine, graph
   DB, and dependents in Podman, `integration-and-environments.md`).
3. **Adapt the host install when needed.** If a tool must run on the host and is
   missing, the agent picks the install mechanism that fits the **detected
   environment** (brew / apt / dnf / winget / sdkman / npm), using the manifest's
   `install:` hints, then re-runs `verify`.
4. **Verify, always.** A tool counts as available only when its `verify` command
   passes at the pinned version. *How* it got there is irrelevant; the version is
   what matters.
5. **No ad-hoc / unpinned installs.** The agent may choose the mechanism, not the
   version, and never installs tools absent from the manifest.
6. **Record it.** Resolved versions + a `toolchainHash` go into provenance
   (`node-types.md` node `provenance`; the run config from
   `orchestration-state-machine.md` §1 INTAKE), so a run is reproducible and
   auditable. The `toolchainHash` is bound alongside `ruleSnapshotHash`,
   `oracleImageDigest`, and `recipeVersions` in every parity result
   (`equivalence-and-replay.md` §7).
7. **Can't install or verify → raise a Question.** Surface it via the
   `RAISES_QUESTION` / `BLOCKS` machinery (`edge-types.md`) — never silently skip a
   stage or guess a substitute. An unresolved **oracle** is always blocking: with no
   oracle there is no ground truth, so HARVEST/EXECUTE cannot proceed.

## 4. INTAKE preflight — runs before any tool is used

At **INTAKE** (the run-machine entry, `orchestration-state-machine.md` §1) — and at
the start of any later stage that needs tools — the orchestrator runs **preflight**
against the manifest, filtered to the tools that stage `usedBy`:

```
for each required tool in tooling/manifest.yaml (filtered by stage):
  1. run `verify`  → present at pinned version? ✅ done.
  2. else if it has an `image` and a container runtime (podman) exists → use the image. ✅
  3. else install the pinned version via the mechanism that fits THIS host
     (manifest `install:` hints), then re-run `verify`. ✅
  4. else → raise a blocking Question and wait. ⏸
verify the oracle separately: GraalJS reachable AND loaded at oracleSnapshot.ruleSnapshotHash
verify the rule-DB snapshot is reachable (read-only)
record resolved versions + toolchainHash → provenance / run config
```

This is the INTAKE guard from `orchestration-state-machine.md` §1: *"preflight green;
rule-DB snapshot + oracle reachable"*. Preflight is **idempotent** (a present,
correct tool is left alone) and **cached** (verified once per environment per run),
matching the idempotent-resume property of the rest of the run.

## 5. Two run modes

The same manifest serves both ends of the spectrum:

| Mode | How tools arrive | Determinism |
|------|------------------|-------------|
| **Dev machine / Claude Code skill** (varied envs) | preflight: verify → container → adapt-install → verify | guaranteed by pin + verify |
| **Autonomous fleet / CI** | **pre-baked pinned images** (including the oracle image built for the snapshot); preflight just verifies (no install) | guaranteed by the image digest |

A user on Windows, macOS, or Linux gets a working toolchain (the agent adapts), while
a production fleet uses immutable images (no install). Both converge to the
manifest's pinned versions — and to the same `oracleImageDigest`.

## 6. The oracle is a special tool

The GraalJS oracle is the one tool whose *data* (the loaded rule snapshot) is as
pinned as its version:

- The oracle **image** is built by `devops` from the rule-DB snapshot at the run's
  `ruleSnapshotHash` (`integration-and-environments.md`, `equivalence-and-replay.md`
  §1) and tagged with `oracleImageDigest`.
- Preflight verifies not just "GraalJS 23.1 present" but "GraalJS loaded with
  *this* `ruleSnapshotHash`". A mismatch is blocking — comparing Java against an
  oracle on a different snapshot would silently corrupt every parity verdict.
- The same oracle image serves the live oracle (validate), the shadow comparator
  (`cutover-and-seams.md` §7), and INTEGRATE's end-to-end replay — one pinned
  behavior source across all of EXECUTE and INTEGRATE.

## 7. Offline / air-gapped

Point the manifest at an **internal mirror/registry** (artifact proxy for images +
packages). Preflight then resolves the same pinned versions — including the oracle
and JDK images — without public internet. Workers have no/limited outbound network
except package mirrors.

## 8. How `tooling/manifest.yaml` is resolved (summary)

1. INTAKE reads the manifest, filters to the current stage's `usedBy` tools.
2. For each: `verify` → else container `image` → else adapt host install → else
   blocking Question.
3. The oracle gets an extra check: reachable **and** at `oracleSnapshot.ruleSnapshotHash`.
4. Resolved versions + `toolchainHash` + `oracleImageDigest` are written to
   provenance and bound into every downstream parity result.

## 9. Invariants

- A stage never runs a tool that didn't pass `verify` at its pinned version.
- The agent chooses the install *mechanism*, never the *version*, and never installs
  a tool absent from the manifest.
- Every resolved toolchain is recorded in provenance (`toolchainHash`).
- The oracle is pinned by **version and snapshot**; a snapshot mismatch is blocking,
  because the oracle defines the spec.
- An unresolvable tool — above all an unresolvable oracle — is a blocking Question,
  not a skipped step.
- Container-first: if an `image` exists and Podman is available, prefer it over a
  host install.
