# Error Handling

Sculptor normalizes runtime errors before they reach Express defaults.

## Error Flow

```mermaid
flowchart TD
    A[Controller] --> F[Normalize Error]
    B[Service] --> F
    C[Repository] --> F
    D[Middleware] --> F
    E[Functional Handler] --> F

    F --> G[Framework Hook]
    G --> H[Framework Middleware]
    H --> I[JSON Response]
```

## Runtime Behavior

- controller throws are wrapped by the router layer
- functional handler throws are wrapped by the functional router layer
- middleware throws are wrapped before they reach Express defaults
- bootstrap errors use framework error types instead of raw generic errors
- the framework sends a JSON error response even when no error hook is provided
- `CodecError`, `ValidationError`, and `MissingParameterError` represent invalid or missing request input and use HTTP 400

Parameter errors expose `kind`, `code`, `message`, `reason`, and `statusCode`. Core adapts `statusCode` into the existing framework `status` field while preserving the error kind and code.

## Response Shape

```json
{
  "error": {
    "code": "RUNTIME_ERROR",
    "message": "Something went wrong",
    "status": 500
  }
}
```

## Express Compatibility

Sculptor still uses Express under the hood.

The difference is that framework-owned routes do not fall back to HTML error pages or raw stack traces.

Next:

- [[Framework Lifecycle]]
- [[Architecture]]
