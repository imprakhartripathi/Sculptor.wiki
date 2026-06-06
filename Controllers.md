# Controllers

Controllers are the class-based routing model in SculptorTS.

The router package exposes:

- `@Controller(prefix)`
- `@Get(path)`
- `@Post(path)`
- `@Put(path)`
- `@Patch(path)`
- `@Delete(path)`
- `@Use(...middlewares)`

In the package-aware line, controllers often live alongside `@Service()` and `@Repository()` classes inside a package index. In functional mode, the generator emits functional routes and handlers instead of a controller class.

## Example

```ts
import { Controller, Get } from "@sculptor/core";

@Controller("/health")
export class HealthController {
  @Get("/")
  findAll() {
    return { resource: "health" };
  }
}
```

## Behavior

- `@Controller("/health")` groups routes under `/health`
- `@Get("/")` registers a `GET` route relative to the controller prefix
- `@Use()` can apply middleware at the class or method level
- `@AutoInject()` is the explicit way to inject package services and repositories
- the router scans controller metadata before the server starts

## Generation

The CLI can generate controller files:

```bash
sc generate controller user
sc g c user
```

By default, controller generation is controller-first.
Pass `--functional`, `-f`, `-fun`, or `--fun` if you want the paired functional route files too.

Next:

- [[Routes]]
- [[Middleware]]
