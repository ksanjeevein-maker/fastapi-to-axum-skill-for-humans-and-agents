# FastAPI to Axum Skill for Humans and Agents

A backend migration pack for engineers moving API services from FastAPI into Rust with Axum. It covers routing, extraction, shared state, validation, error handling, testing, and async runtime choices.

Most migration pain is not syntax. It is the shift from Python runtime convenience to Rust types, extractors, and explicit response boundaries.

## Best use

- porting an internal FastAPI service into Rust for latency or resource efficiency
- teaching backend teams how Pydantic models map to serde structs and extractors
- rewriting dependency injection habits into shared Axum state and middleware
- reviewing error-handling and test patterns during a service migration

## Core topics

- routing and extractor-based request parsing
- Pydantic and validation equivalents with serde and typed structs
- dependency injection vs shared state and middleware
- custom error types and `IntoResponse`
- testing and runtime composition with Tokio

## Questions this pack should answer well

- What is the Axum equivalent of a FastAPI dependency?
- How do I port a Pydantic request body model into Rust?
- How should I model `HTTPException` in Axum?
- Where should shared database pools or config live in an Axum app?

## When not to use this pack

- framework popularity debates
- deep Tower internals or hyper server internals
- non-HTTP protocol design

## Agent formats

- Codex and generic portable guide: `AGENTS.md`
- Copilot repo instructions: `.github/copilot-instructions.md`
- Copilot skill: `.github/skills/fastapi-axum-atlas/`
- Cursor rule: `.cursor/rules/fastapi-axum-atlas.mdc`
- Antigravity-style rule: `.agent/rules/fastapi-axum-atlas.md`
- Antigravity-style skill: `.agent/skills/fastapi-axum-atlas/`

## Source policy

- Prefer official framework and library docs first.
- Prefer official GitHub org repos second.
- Re-check official docs when framework behavior may have changed.
