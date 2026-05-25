# FAQ

## What routing styles are supported?

Sculptor supports:

- decorator
- functional
- hybrid

## Can I use functional routes only?

Yes. The router package supports functional routes on their own, and the CLI can scaffold functional output with `--functional` or `routing.style = "functional"`.

## Can I combine controllers and routes?

Yes. The router package and runtime support controller-based routes and functional routes in the same app.

## How does config loading work?

`@sculptor/config` reads `sculptor.json`, `props.json`, and `.env`, then merges them with framework defaults and runtime overrides.

## How are tests generated?

When `testing.generate = true`, the CLI writes spec files for scaffolded resources and maintains the `src/tests` harness.

## What packages should I install?

For a new app scaffold, use the CLI and let it install the framework packages it needs. The runtime packages are:

- `@sculptor/core`
- `@sculptor/router`
- `@sculptor/config`
- `@sculptor/paws`
- `@sculptor/cli`
- `@sculptor/template-registry`

## How does the runtime determine the port?

The runtime checks:

1. `startApp({ port })`
2. `PORT`
3. `props.json`
4. default `3000`

If the port is `0`, the runtime reports the actual bound port.

## Where do I start reading the code?

Start with:

- `readme.md`
- `packages/core/README.md`
- `packages/router/README.md`
- `packages/config/README.md`
- `packages/cli/README.md`
