# FastAPI to Axum Skill for Humans and Agents

A backend migration pack for engineers moving API services from FastAPI into Rust with Axum.

The real value is learning how request parsing, validation, shared state, and error mapping become explicit and type-driven in Rust.

## What makes this repo more useful now

- A stronger learning path for self-study and onboarding
- A worked example that shows the migration or debugging move end to end
- A mental-model diagram for fast orientation
- A review checklist for code review or design review
- Portable agent files for Codex, Copilot, Cursor, and Antigravity

## Learning path

- Start with routing and extractors instead of dependency injection trees.
- Then map Pydantic-style request models into serde structs and explicit validation steps.
- Learn shared state, middleware, and custom error types before porting bigger services.
- Finish with Tokio execution, testing, and rollout-safe service boundaries.

## High-signal traps

- Trying to recreate `Depends` literally instead of using state, middleware, or purpose-built extractors.
- Treating deserialization and business validation as the same thing.
- Using one giant app state object that grows into a junk drawer.
- Relying on ad-hoc tuple responses where an explicit error type would be clearer.

## Read this next

- Main portable guide: `AGENTS.md`
- Decision guide: `docs/decision-guide.md`
- Worked example: `examples/worked-example.md`
- Mental-model diagram: `docs/mental-model-map.md`
- Review checklist: `docs/review-checklist.md`
- Official references: `official-references.md`

## Agent formats

- Codex and generic portable guide: `AGENTS.md`
- Copilot repo instructions: `.github/copilot-instructions.md`
- Copilot skill: `.github/skills/fastapi-axum-atlas/`
- Cursor rule: `.cursor/rules/fastapi-axum-atlas.mdc`
- Antigravity-style rule: `.agent/rules/fastapi-axum-atlas.md`
- Antigravity-style skill: `.agent/skills/fastapi-axum-atlas/`
