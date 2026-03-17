# Worked example: create-user endpoint migration

This example shows how a simple FastAPI JSON endpoint becomes an Axum route with typed extraction, shared state, and a dedicated error type.

## FastAPI

```python
@app.post("/users")
async def create_user(payload: CreateUser, repo: Repo = Depends(get_repo)):
    user = await repo.create_user(payload.email, payload.name)
    return {"id": user.id, "email": user.email}
```

## Axum

```rust
async fn create_user(
    State(app): State<AppState>,
    Json(payload): Json<CreateUser>,
) -> Result<Json<UserResponse>, ApiError> {
    let user = app.repo.create_user(payload.email, payload.name).await?;
    Ok(Json(UserResponse::from(user)))
}
```

## What to notice

- Request parsing is explicit through `Json` and `State` extractors.
- The return type makes success and failure contracts visible.
- The service boundary is easier to test without framework magic.
