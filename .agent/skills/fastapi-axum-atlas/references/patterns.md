# FastAPI to Axum Patterns

## Path and query parameters

FastAPI:

```python
@app.get("/users/{user_id}")
async def get_user(user_id: int, include_posts: bool = False):
    ...
```

Axum:

```rust
async fn get_user(
    Path(user_id): Path<i64>,
    Query(params): Query<GetUserParams>,
) -> Json<UserResponse> {
    ...
}
```

## JSON request body

FastAPI:

```python
class CreateUser(BaseModel):
    email: EmailStr
    name: str
```

Axum:

```rust
#[derive(Deserialize)]
struct CreateUser {
    email: String,
    name: String,
}
```

## Shared application state

FastAPI:

```python
async def route(repo: Repo = Depends(get_repo)):
    ...
```

Axum:

```rust
async fn route(State(app): State<AppState>) -> Result<Json<Item>, ApiError> {
    ...
}
```
