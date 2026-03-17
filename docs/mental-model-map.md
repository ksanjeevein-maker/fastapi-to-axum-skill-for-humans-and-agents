# Request flow map

Use this map to explain how an HTTP request moves through Axum compared with decorator-driven FastAPI routing.

```mermaid
flowchart LR
  A["HTTP request"] --> B["Router and route match"]
  B --> C["Extractors"]
  C --> D["Handler"]
  D --> E["Service or repository"]
  E --> F["Domain result"]
  F --> G["IntoResponse mapping"]
```
