# Architecture

SculptorTS keeps framework behavior split across a small runtime and a set of focused packages.

## Startup Flow

1. the app entrypoint loads the registry
2. `startApp()` or `bootstrapApp()` loads config
3. runtime config determines the port and router prefix
4. controller metadata and functional routes are assembled into an Express router
5. middleware is attached
6. the server starts listening unless `listen: false` is requested

## Registry

The registry is the app-level route inventory used by the runtime.

The repo docs show it as the place where:

- controllers are exported
- routes are exported
- services are available to the app

## Routing Assembly

`@sculptor/router` turns decorated controllers and functional routers into an Express router.

- controller classes are scanned for route metadata
- functional routers are mounted directly
- duplicate route registrations are rejected before startup

## Config Loading

`@sculptor/config` reads and merges:

- framework defaults
- `sculptor.json`
- `props.json`
- `.env`
- runtime overrides

Interpolation resolves `${VAR}` values recursively.

## Runtime Bootstrapping

`@sculptor/core`:

- loads config
- creates the app router
- attaches middleware
- binds the server
- logs the listening port and localhost URL

It also exposes `bootstrapApp({ listen: false })` for flows that only need validation.

## Request Lifecycle

- the request gets a lightweight context object
- middleware can extend that request context
- handlers can return or write a response directly
- framework errors pass through the shared error hook when configured

Next:

- [[Runtime Lifecycle]]
- [[Controllers]]
