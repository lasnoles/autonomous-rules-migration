# Recipe: llm-fallback (translate a gnarly rule when no deterministic recipe fits)

The **last resort** in the code-generator's strategy ladder, used only when no
deterministic recipe (`rule-to-step`, `cluster-to-decision-table`,
`guard-to-router`, `context-to-type`) can lower a rule. The LLM translates the
legacy JS into Java, but its output is a **candidate only** — it is **never**
trusted on its own. It is **ALWAYS** proven by the same differential oracle that
gates every other unit (`architecture/equivalence-and-replay.md`): the generated
Java must equal the old engine key-by-key, or it fails the parity gate. Units
generated this way carry the `llm-fallback-generated` kind and thus the
`requireHumanFor` review gate (`decomposition-ir.md` §5) and a lower
`parityConfidence` into risk scoring.

## When the generator falls back here

1. `strategy.preferred` (a deterministic recipe) had no match, OR
2. the preferred recipe ran but failed / produced no valid lowering, AND
3. `strategy.fallback == llm-fallback`.

Typical cases (from the other recipes' "falls back to llm" sections): dynamic JS the
AST translator can't cover (`eval`, computed member access, runtime-built keys); an
unusual `commonShape` a table can't render; an ambiguous guard DNF; a structurally
awkward `BoundaryAdapter` method or an un-inferable field type. Broad, repeatable
shapes should be promoted to a real recipe instead — see "Promotion" below.

## How it works

- **Prompt:** `prompts/rule-translator.md`, filled with the exact rule JS + `Effect`,
  the typed `ContextSchema` (so it targets `BillingContext`, not the map), the
  surrounding pipeline order, the `preserve` clause (the output keys that must match
  the oracle exactly), and the target style (`Step` purity, `BigDecimal`, copy-on-write).
- The model returns a **minimal Java `Step`** (or `blocked` if it cannot translate
  without breaking a `preserve` rule), a rationale, explicit **assumptions**, and a
  `confidence`. Assumptions become things the oracle must confirm.
- The generator drops the candidate into the unit's worktree, normalizes
  formatting/imports, and hands it to `validation` — golden-replay + differential
  against the live oracle, same `compareKeys`, same `tolerance` as any other unit.

## Catalog contract

```yaml
id: llm-fallback
appliesTo: ["*"]                       # any rule kind, as the last-resort fallback
engine: llm
model: claude-opus-4-8                  # pinned per run for reproducibility
templateVersion: "2026-06"
prompt: prompts/rule-translator.md
guardrails: [preserve-output-keys, pure-step-no-io, bigdecimal-not-double, minimal-code]
output: candidate-java                  # NEVER auto-cut-over
```

## Safety invariants

- Output is **candidate-only**: the VALIDATE parity gate and the RISK gate always run;
  a unit cannot reach SHADOWING, let alone CUTOVER, until it matches the oracle.
- The oracle is the backstop for *every* assumption the model made — a wrong
  translation diverges key-by-key and fails the gate; it never reaches a user.
- `model` + `templateVersion` are pinned and recorded in the parity result's
  provenance (`equivalence-and-replay.md` §7), so the `replay` skill can reproduce the
  exact candidate and verdict.
- No edits outside the unit's `COVERS` scope.
- A `blocked` return is a valid, expected outcome — a logged Gap + Question is far
  better than a wrong `Step`.
- `llm-fallback-generated` carries the `requireHumanFor` review gate regardless of the
  risk score — an LLM-translated rule is never shipped silently.

## Promotion to a deterministic recipe

If the same LLM translation shape recurs across rules/segments/runs, capture it as a
new deterministic recipe under `recipes/` and move it out of fallback. Track
fallback-frequency per rule shape; high-frequency shapes are recipe candidates — the
goal is to shrink the LLM's role toward zero as the recipe catalog matures.
