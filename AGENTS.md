# FastAPI to Axum Skill for Humans and Agents Codex and Agent Guide

Use this repository when you need a higher-signal explanation, migration pattern, or review aid for this topic.

## Preferred workflow

1. Read `docs/decision-guide.md` when the user needs a migration path, tradeoff call, or phased plan.
2. Read `docs/mental-model-map.md` when the user needs the big picture first.
3. Read `examples/worked-example.md` when the user would benefit from an end-to-end example.
4. Read `docs/review-checklist.md` when reviewing a migration, implementation, or design.
5. Read `official-references.md` when the user wants citations or deeper study.
6. Use the repo-local skill folders when the agent environment supports them.

## Primary local references

- Decision guide: `docs/decision-guide.md`
- Worked example: `examples/worked-example.md`
- Mental-model diagram: `docs/mental-model-map.md`
- Review checklist: `docs/review-checklist.md`
- Official reference pack: `official-references.md`
- Copilot skill entrypoint: `.github/skills/fastapi-axum-atlas/SKILL.md`
- Antigravity skill entrypoint: `.agent/skills/fastapi-axum-atlas/SKILL.md`

## Output shape

- Start with the target-side or corrected approach in one sentence.
- Explain the mental shift in plain language.
- Use the worked example or checklist when it sharpens the answer.
- Call out the biggest traps explicitly.
- Add official links only when useful.

## Guardrails

- Trying to recreate `Depends` literally instead of using state, middleware, or purpose-built extractors.
- Treating deserialization and business validation as the same thing.
- Using one giant app state object that grows into a junk drawer.
- Relying on ad-hoc tuple responses where an explicit error type would be clearer.
