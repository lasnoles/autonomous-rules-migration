# Equivalence & Replay

This is the contract for proving the generated Java does **exactly what the old
engine does** — the spine of the whole migration's safety. It is owned by the
`validation` and `replay` skills and consumed at the VALIDATE and CUTOVER gates.

## 1. The oracle

The legacy engine is the **source of truth for behavior** (`SOURCES_OF_TRUTH.md`):
there is no trustworthy spec, so *what the engine outputs is the spec*. We run the
old engine as a live **oracle**:

- The old JS engine is stood up (GraalJS in a Podman container, `devops`) loaded
  with the **exact rule snapshot** (`ruleSnapshotHash`) being migrated.
- Given an input HashMap, the oracle returns the authoritative output HashMap.
- The Java is correct for an input **iff** its output HashMap equals the oracle's,
  key-by-key, on the keys the unit owns (`compareKeys`).

## 2. Three proof modes (per unit)

| Mode | What it does | Used for |
|------|--------------|----------|
| **golden-replay** | Replay **captured production traces** (input→output pairs) through Java; assert equality vs the recorded output | every unit with a trace corpus — the primary proof |
| **differential** | Generate inputs, run **both** old engine (live) and Java, compare outputs | filling gaps the trace corpus misses; conflict/order-sensitive units |
| **property** | Assert invariants the rule text implies (monotonicity, bounds) when neither traces nor oracle cover a path | last resort; always paired with one of the above |

A unit's `equivalence.corpus` lists which apply. Most units = golden-replay (traces)
+ differential (generated) together.

## 3. Trace corpus

- Production input/output traces are captured per segment and stored keyed by
  `(market, product)`. The gate `minTraceCorpusPerSegment` (default 1000) requires
  enough coverage before a segment can be declared parity-proven.
- Each trace is `{input: Map, output: Map, ts, segment}`. Sensitive fields are
  masked at capture; masking must be deterministic so replay is stable.
- **Coverage analysis:** the validator measures which rules/branches the corpus
  actually exercises. Rules the corpus never fires are covered by **differential**
  generation instead (don't assume untested = correct).

## 4. Differential input generation

Where traces are thin, generate inputs that exercise the unit:

- **Segment-targeted:** hold `(market,product)` to the unit's segment, vary the
  keys the unit reads across boundary values (the guard thresholds, null, zero,
  max).
- **Property-based:** fuzz over inferred field domains; shrink on divergence to a
  minimal failing input.
- Every generated input is run through the **live oracle** to get the expected
  output — generation never invents expected values.

## 5. Comparison semantics

- Compare only the unit's `compareKeys` (the output keys it owns); ignore
  intermediates unless they are themselves outputs.
- `tolerance`: `exact` for strings/enums/booleans; `numeric:1e-9` (configurable)
  for decimals to absorb representation differences — but a *systematic* numeric
  drift is a divergence, not noise.
- Key-set mismatch (Java writes a key the oracle didn't, or omits one) is always a
  divergence.
- **Authorized divergences:** the *only* legitimate output difference is a
  consciously **dropped dead rule** whose verdict is `drop`. Such a divergence must
  match a registered `DeadRule`; any unexplained divergence fails the gate.

## 6. Shadow execution (the cutover safety net)

Before a segment is flipped to Java, it runs in **shadow** (`seam.shadow`):

1. Real traffic hits the **old engine** (serves the response — no user impact).
2. The same input is run through Java in parallel; outputs are compared live.
3. Divergences stream to the run wiki + alert. The gate `requireShadowGreenHours`
   (default 24) + `maxDivergenceRate: 0.0` must hold before CUTOVER.
4. After cutover, shadow can invert (Java serves, old engine shadows) for a
   trailing window, so rollback is instant and evidence-backed.

## 7. Reproducibility

A parity result records `{ruleSnapshotHash, oracleImageDigest, corpusHash,
generatorSeed, recipeVersions, modelVersion?}`. Re-running with the same inputs
reproduces the same verdict — this is what lets a paused run resume without
re-proving, and what makes a parity claim auditable.

## 8. Gate summary

- VALIDATE: green build AND parity over the bound corpus (golden-replay +
  differential) AND coverage ≥ floor. Else FAILED → re-plan/re-generate.
- CUTOVER: shadow green for the required window at zero divergence. Else stay
  SHADOWING; never flip on red.
- Any open `CALLS_EXTERNAL` placeholder must be mocked deterministically in the
  oracle and Java identically, or the unit cannot be parity-proven (it stays
  blocked on the Gap).
