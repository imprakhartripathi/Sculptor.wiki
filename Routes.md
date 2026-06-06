# Routes

SculptorTS supports functional routes through `FunctionalRouter(prefix)`.

The router package also supports combining controllers and functional routes in the same app.

## Example

```ts
import { FunctionalRouter } from "@sculptor/router";

const users = FunctionalRouter("/users");

users.get((req, res) => res.json([]));
users.at("/verify-token").patch((req, res) => res.json({ ok: true }));
```

## Behavior

- `FunctionalRouter("/users")` creates a route scope
- `users.get(handler)` registers `GET /users`
- `users.at("/verify-token").patch(handler)` registers a nested scoped route
- `users.use(...)` attaches middleware in the current scope
- functional routes coexist with package-based controller trees

## Route Generation

The CLI generates paired route files:

```bash
sc generate route user
sc g r user
```

Generated output:

- `src/app/routes/user.route.ts`
- `src/app/handlers/user.route.handler.ts`

The route generator always emits both files and uses `FunctionalRouter(prefix)`.
When controller generation uses `--functional`, the CLI emits paired functional route and handler files instead of only the controller class.

Next:

- [[Middleware]]
- [[Architecture]]
