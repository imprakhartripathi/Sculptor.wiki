# Middleware

Middleware is attached in a few places:

- controller classes and methods via `@Use()`
- functional router scopes via `use()`
- the global registry via Express `RequestHandler`s

## Controller Middleware

```ts
import { Controller, Get, Use } from "@sculptor/core";

const logger = (_req: unknown, _res: unknown, next: () => void) => next();

@Use(logger)
@Controller("/health")
export class HealthController {
  @Get("/")
  findAll() {
    return { ok: true };
  }
}
```

## Functional Router Middleware

```ts
import { FunctionalRouter } from "@sculptor/router";

const users = FunctionalRouter("/users");
users.use((_req, _res, next) => next());
```

## Semantic Middleware Decorator

`@Middleware()` is available through the DI package as a semantic decorator for package metadata and future extensibility.

It does not force class-based middleware generation by default.

## Generation

The CLI can generate middleware artifacts:

```bash
sc generate middleware auth
sc g mw auth
```

Generated output:

- `src/app/middlewares/auth.middleware.ts`
- `src/tests/auth.middleware.spec.ts` when test generation is enabled

Default middleware generation stays functional and explicit.
`@Middleware()` remains available as a semantic decorator for package metadata and future extensibility.

Next:

- [[Configuration]]
- [[Testing]]
