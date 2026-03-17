# FastAPI to Axum Skill for Humans and Agents Decision Guide

Use this when you need to choose the next move instead of reading every reference front to back.

## When to use this guide

- Use it when the user is blocked by one of these traps: Trying to recreate `Depends` literally instead of using state, middleware, or purpose-built extractors., Treating deserialization and business validation as the same thing..
- Use it when you need to decide the order of migration work, not just the target syntax.
- Use it when you need a short review path before shipping or approving code.

## Recommended sequence

### Step 1: Orient

- Focus: Start with routing and extractors instead of dependency injection trees.
- Exit check: Are handlers using the right extractors for path, query, body, and state?

### Step 2: Translate

- Focus: Then map Pydantic-style request models into serde structs and explicit validation steps.
- Exit check: Is request validation clearly separated from domain logic?

### Step 3: Implement

- Focus: Learn shared state, middleware, and custom error types before porting bigger services.
- Exit check: Are error responses explicit and reviewable?

### Step 4: Harden

- Focus: Finish with Tokio execution, testing, and rollout-safe service boundaries.
- Exit check: Is shared state intentional and minimal?

## If the user is stuck, choose this next move

- If they are porting line by line, redirect to the mental model in `docs/mental-model-map.md` and call out: Relying on ad-hoc tuple responses where an explicit error type would be clearer.
- If they need proof, show `examples/worked-example.md` and explain what changed structurally.
- If they are ready to merge or publish, run the checklist in `docs/review-checklist.md`.

## Escalate when

- The implementation still violates this review check: Would this service still be understandable if the FastAPI source disappeared tomorrow?
- The chosen approach depends on preserving a source-side habit that keeps causing trouble: Trying to recreate `Depends` literally instead of using state, middleware, or purpose-built extractors.
