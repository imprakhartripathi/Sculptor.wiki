# Framework Lifecycle

This page describes how Sculptor boots an app, composes packages, and attaches runtime behavior.

## Application Startup

```mermaid
flowchart TD
    A[Load sculptor.json] --> B[Load props.json]
    B --> C[Load .env]
    C --> D[Merge Config]
    D --> E[Load Registry]
    E --> F[Flatten Packages]
    F --> G[Validate DI]
    G --> H[Register Routes]
    H --> I[Detect Collisions]
    I --> J[Attach Middleware]
    J --> K[Attach Error Layer]
    K --> L[Start Server]
```

## What Happens

1. `sculptor.json` and `props.json` are loaded and merged with `.env`.
2. The registry is resolved from the app root.
3. Package indexes are flattened into runtime arrays.
4. DI providers are validated before the server starts.
5. Routes and middleware are attached.
6. The framework error layer is attached so runtime errors become JSON responses.
7. The server starts listening unless `listen: false` is requested.

## Why This Matters

- package indexes stay the source of truth
- route collisions are caught before startup
- `req.ctx` is available before handlers run
- runtime errors stay inside the framework error pipeline

Next:

- [[Error Handling]]
- [[Architecture]]
