---
name: fastapi-axum-atlas
description: A backend migration pack for engineers moving API services from FastAPI into Rust with Axum. It covers routing, extraction, shared state, validation, error handling, testing, and async runtime choices. Use when an agent needs a concise reference, migration guide, or side-by-side pattern library for this topic.
---

# FastAPI to Axum Atlas

Use this skill to answer the practical question, "what is the target-platform way to do the thing I already know?"

## Quick Start

- Read `references/concepts.md` for conceptual mapping and mindset shifts.
- Read `references/patterns.md` for concrete rewrite or debugging patterns.
- Read `references/official-links.md` when official docs or source repos are needed.

## Workflow

1. Identify the source-side habit or failure mode.
2. Translate the mental model before changing code.
3. Prefer native target-platform patterns.
4. Show a small example or checklist instead of a giant transliteration.
5. Call out the main watchouts clearly.

## Output

- Start with the target-side equivalent in one sentence.
- Explain the mental shift in plain language.
- Show a concise mapping, snippet, or checklist.
- Mention 1-3 watchouts.
- Add official links only when useful.

## Guardrails

- Prefer typed extractors over ad-hoc request parsing.
- Make error responses explicit with dedicated error enums or response wrappers.
- Keep app state small and intentional.
- Do not transliterate dependency injection trees one-to-one when middleware or state is clearer.

## Extended references

- Read `references/decision-guide.md` when the user needs a migration path or sequence.
- Read `references/worked-example.md` when a concrete example would help.
- Read `references/review-checklist.md` when reviewing an implementation or plan.
