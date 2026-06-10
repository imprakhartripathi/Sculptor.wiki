# FAQ

## What routing styles are supported?

Sculptor supports:

- decorator
- functional
- hybrid

## Can I use functional routes only?

Yes. The router package supports functional routes on their own, and the CLI can scaffold functional output with `--functional`, `-f`, `-fun`, or `--fun`, or by setting `routing.style = "functional"`.

## Can I combine controllers and routes?

Yes. The router package and runtime support controller-based routes and functional routes in the same app.

## Do I need packages?

No. Packages are first-class but optional.

You can keep unpackaged controllers and routes in a hybrid app, or you can package feature slices with `@Package({...})` when you want stronger ownership and rebuild metadata.

Package slices can also use functional services, repositories, and package factories when you want the generated package contract to stay explicit but lightweight.

## How does config loading work?

`@sculptor/config` reads `sculptor.json`, `props.json`, and `.env`, then merges them with framework defaults and runtime overrides.

## How are tests generated?

When `testing.generate = true`, the CLI writes spec files for scaffolded resources and maintains the `src/tests` harness.

## What packages should I install?

For a new app scaffold, use the CLI and let it install the framework packages it needs.

The runtime packages are:

- `@sculptor/core`
- `@sculptor/router`
- `@sculptor/config`
- `@sculptor/paws`
- `@sculptor/di`
- `@sculptor/template-registry`
- `@sculptor/cli`

These are the current `v0.3.x` pre-release packages, with `@sculptor/di` starting at `0.1.8`.

## Does `req.ctx` exist by default?

Yes. Sculptor-bootstrapped apps get a default request context on `req`.

## How does the runtime determine the port?

The runtime checks:

1. `startApp({ port })`
2. `PORT`
3. `props.json`
4. default `3000`

If the port is `0`, the runtime reports the actual bound port.

## What does `sc update` do?

`sc update` updates the globally installed `@sculptor/cli` only.

It does not update runtime packages globally.
It also prints a clean message instead of a raw stack trace when run outside an app root.

## How do package registry commands behave?

- `sc reg`, `sc ureg`, and `sc rm` resolve exact file paths
- `sc reg pkg <name>` and `sc rm pkg <name>` manage packages in the central registry
- package names are exact and are not normalized by pluralization rules
- helper-tagged files are preserved in the registry so they do not create sync noise

## Where do I start reading the code?

Start with:

- `readme.md`
- `docs/framework-lifecycle.md`
- `docs/error-handling.md`
- `docs/architecture.md`
- `docs/application-patterns.md`
- `packages/core/README.md`
- `packages/router/README.md`
- `packages/config/README.md`
- `packages/cli/README.md`
- `packages/di/README.md`
