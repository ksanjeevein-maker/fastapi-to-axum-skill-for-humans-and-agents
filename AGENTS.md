# FastAPI to Axum Atlas Codex and Agent Guide

Use this repository when a task involves:

- porting an internal FastAPI service into Rust for latency or resource efficiency
- teaching backend teams how Pydantic models map to serde structs and extractors
- rewriting dependency injection habits into shared Axum state and middleware
- reviewing error-handling and test patterns during a service migration

## Preferred workflow

1. Identify the source habit, framework concept, or failure mode first.
2. Translate the mental model before jumping to code.
3. Use the local skill references instead of inventing mappings from memory.
4. Prefer native target-platform patterns over transliteration.
5. Add official links when the user wants citations or deeper study.

## Primary local references

- Skill entrypoint: `.github/skills/fastapi-axum-atlas/SKILL.md`
- Antigravity-style skill entrypoint: `.agent/skills/fastapi-axum-atlas/SKILL.md`
- Concept mappings: `.github/skills/fastapi-axum-atlas/references/concepts.md`
- Rewrite patterns: `.github/skills/fastapi-axum-atlas/references/patterns.md`
- Official links: `.github/skills/fastapi-axum-atlas/references/official-links.md`
- Human reference pack: `official-references.md`

## Output shape

- Start with the target-side equivalent in one sentence.
- Explain the mental shift in plain language.
- Show a concise mapping, pattern, or checklist.
- Call out 1-3 practical watchouts.
- Add official links only when useful.

## Guardrails

- Prefer typed extractors over ad-hoc request parsing.
- Make error responses explicit with dedicated error enums or response wrappers.
- Keep app state small and intentional.
- Do not transliterate dependency injection trees one-to-one when middleware or state is clearer.

## Source preference

1. Official docs
2. Official organization repos
3. Local reference files in this repository
