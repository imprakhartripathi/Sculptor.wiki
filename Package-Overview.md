# Package Overview

SculptorTS is split into small packages with clear responsibilities.

## Packages

### `@sculptor/core`

- boots the HTTP server
- loads config
- mounts controllers and routes
- exposes request context and error hooks
- supports `bootstrapApp({ listen: false })` for validation and CI flows

### `@sculptor/router`

- defines controller decorators
- defines `FunctionalRouter(prefix)`
- scans decorated controllers
- assembles Express routers
- detects duplicate route registrations before startup

### `@sculptor/config`

- reads `sculptor.json`
- reads `props.json`
- reads `.env`
- merges framework and runtime config
- resolves `${VAR}` interpolation
- redacts sensitive values

### `@sculptor/paws`

- prints logs
- supports dog mode output
- reads logging settings from `sculptor.json`

### `@sculptor/cli`

- scaffolds apps
- runs app commands
- generates controllers, services, modules, middleware, types, and routes
- manages config commands
- recovers missing template-registry installs when needed

## Package Relationships

```text
@sculptor/cli
  -> @sculptor/config
  -> @sculptor/core
  -> @sculptor/template-registry

@sculptor/core
  -> @sculptor/config
  -> @sculptor/paws
  -> @sculptor/router

@sculptor/paws
  -> @sculptor/config

@sculptor/router
  -> express
  -> reflect-metadata

@sculptor/config
  -> no internal Sculptor dependencies

@sculptor/template-registry
  -> no internal Sculptor dependencies
```

## Package Groups

Sculptor ships these packages together:

- runtime and app startup
- routing and route assembly
- config loading
- logging
- CLI and scaffold templates

Next:

- [[Architecture]]
- [[Runtime Lifecycle]]
