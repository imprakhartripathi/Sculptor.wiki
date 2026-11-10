# Architecture

SculptorTS keeps framework behavior split across a small runtime and a set of focused packages.

## Startup Flow

1. the app entrypoint loads the registry
2. `startApp()` or `bootstrapApp()` loads config
3. the runtime resolves packages and flattens package composition
4. controller metadata, services, repositories, and functional routes are assembled into an Express router
5. middleware is attached
6. the server starts listening unless `listen: false` is requested

In `v1.1.0`, the app entrypoint can supply a native Express builder through `startApp({ app })`, or let Sculptor create one internally when no builder is provided.

## Package Index Contract

Package indexes are the primary package contract.

Each package owns:

- exports
- runtime composition
- scanner metadata
- package metadata
- rebuild metadata
- helper-linked file metadata

The package index is usually `src/<package>/index.ts` and is bound with `@Package({...})` or a functional package factory depending on the selected scaffold mode.

## Registry

The registry is the app-level composition inventory used by the runtime.

The `v1.1.0` release docs treat it as the place where:

- packages are registered
- exact file ownership is tracked
- helper-tagged files are treated as intentional extras, not registry noise
- controllers are exported
- services are exported
- repositories are exported
- routes are exported
- middleware is exported
- helper-linked files can stay registered without forcing sync noise

## Routing Assembly

`@sculptor/router` turns decorated controllers and functional routers into an Express router.

- controller classes are scanned for route metadata
- parameter decorators contribute metadata that the central resolver applies only at their argument indexes
- undecorated controller parameters retain the v1.1 `(req, res, next)` positions
- keyed route-parameter injection is checked against the controller prefix and method path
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
- discovers the app root automatically when `rootDir` is omitted
- exposes a native Express builder through `createApp()`
- flattens package and registry composition
- attaches middleware
- binds the server
- exposes `req.ctx`
- logs the listening port and localhost URL
- normalizes thrown errors into the framework error pipeline

It also exposes `bootstrapApp({ listen: false })` for flows that only need validation.

## Request Lifecycle

- the request gets a lightweight context object on `req`
- middleware can extend that request context
- handlers can return or write a response directly
- framework errors pass through the shared error hook when configured

Next:

- [[Runtime Lifecycle]]
- [[Controllers]]
