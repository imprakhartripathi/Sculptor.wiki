# Middleware

Middleware is attached in two places:

- controller classes and methods via `@Use()`
- functional router scopes via `use()`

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

## Generation

The CLI can generate middleware artifacts:

```bash
sc generate middleware auth
sc g mw auth
```

Generated output:

- `src/app/middlewares/auth.middleware.ts`
- `src/tests/auth.middleware.spec.ts` when test generation is enabled

Next:

- [[Configuration]]
- [[Testing]]
