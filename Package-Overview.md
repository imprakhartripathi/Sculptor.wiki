# Package Overview

SculptorTS is split into small packages with clear responsibilities.

This page describes the current `v1.2.0` release package line.

## Packages

### `@sculptor/core`

- boots the HTTP server
- loads config
- discovers the app root automatically when `rootDir` is omitted
- exposes a native Express builder through `createApp()`
- mounts controllers, routes, and package-composed runtime pieces
- exposes `req.ctx` and error hooks
- supports `bootstrapApp({ listen: false })` for validation and CI flows
- supports `startApp({ app })` for builder-based startup
- keeps functional package exports as package metadata rather than DI providers
- emits normalized JSON error responses through the framework error pipeline

### `@sculptor/di`

- defines `@Service()`, `@Repository()`, `@Middleware()`, `@Package()`, and `@AutoInject()`
- resolves singleton providers lazily
- supports constructor and property injection
- exposes package metadata for package-aware runtime composition
- supports functional package, service, repository, controller, and handler types for generated package indexes

### `@sculptor/router`

- defines controller decorators, including request parameter decorators
- defines `FunctionalRouter(prefix)`
- scans decorated controllers
- resolves decorated parameters with codecs, validators, and optional handling
- validates keyed request parameters against full controller route patterns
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
- generates controllers, services, repositories, middleware, types, routes, packages, codecs, and validators
- manages config commands
- manages package registry sync and diagnostics
- generates `AGENTS.md`
- recovers missing template-registry installs when needed
- supports exact file registry flows, package registry commands, and class/functional/hybrid generator modes
- supports `sc update project` for version-aware project upgrades
- provides clean app-root and runtime error messages without raw stack traces

### `@sculptor/template-registry`

- stores scaffold templates and generator templates
- keeps template text out of CLI command code
- organizes templates under `src/registry/templates/`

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
  -> @sculptor/di

@sculptor/paws
  -> @sculptor/config

@sculptor/router
  -> express
  -> reflect-metadata

@sculptor/config
  -> no internal Sculptor dependencies

@sculptor/template-registry
  -> no internal Sculptor dependencies

@sculptor/di
  -> no internal Sculptor dependencies
```

## Package Groups

Sculptor ships these packages together:

- runtime and app startup
- routing and route assembly
- config loading
- explicit injection and package metadata
- logging
- CLI and scaffold templates

Next:

- [[Architecture]]
- [[Runtime Lifecycle]]
