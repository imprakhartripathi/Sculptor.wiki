# Application Patterns

Sculptor supports three application styles without forcing one on every project.

## Small Functional API

Use this when you want a lightweight Express-style app with minimal ceremony.

Typical shape:

- functional routes
- functional services and repositories
- package factories when you want package ownership
- explicit `@AutoInject()` only where needed

Best for:

- small services
- prototypes that still want package awareness
- teams that prefer direct function composition

## Standard Class API

Use this when you want decorator-based controllers and class-based services.

Typical shape:

- `@Controller()` classes
- `@Service()` services
- `@Repository()` repositories
- explicit DI through `@AutoInject()`

Best for:

- teams that like structured class ownership
- APIs with clear controller boundaries
- applications that benefit from decorator metadata

## Hybrid Application

Use this when you want both styles in the same app.

Typical shape:

- class-based controllers
- functional routes alongside them
- package indexes for feature ownership
- generated functional routes under `/r/<package>` when needed to avoid collisions

Best for:

- incremental migration
- mixed team preferences
- apps that need explicit package ownership and flexible routing

## Choosing a Style

- choose functional when simplicity matters most
- choose class-based when decorators and class boundaries matter most
- choose hybrid when you need both styles together

Next:

- [[Framework Lifecycle]]
- [[Architecture]]
