# FastAPI to Axum Concepts

## Router composition

- FastAPI habit: declare routes with decorators on a shared app or router object.
- Axum equivalent: compose `Router` values with explicit nesting and state.
- Mental shift: route structure is data you can compose, not only decorator side effects.
- Watchouts:
  - State type must line up across nested routers.
  - Prefer small route modules instead of one giant app file.

## Request bodies and validation

- FastAPI habit: rely on Pydantic models for coercion and validation.
- Axum equivalent: deserialize into Rust structs, then validate with domain logic or dedicated validators.
- Mental shift: decoding and validation are separate layers more often.
- Watchouts:
  - Missing or malformed JSON is not the same as semantically invalid data.
  - Serde defaults and optional fields should be chosen deliberately.

## Dependencies vs shared state

- FastAPI habit: inject dependencies per route through `Depends`.
- Axum equivalent: use `State`, middleware, or extractors for request-scoped data.
- Mental shift: shared resources are part of app wiring, not runtime magic.
- Watchouts:
  - Avoid turning state into a global junk drawer.
  - Authentication and authorization often belong in middleware or dedicated extractors.
