# CLI

The CLI is the user-facing command line for SculptorTS.

Install it globally first:

```bash
npm i -g @sculptor/cli
```

## Commands

### `sc new <app>`

Creates a new app scaffold.

```bash
sc new demo
```

### `sc dev`

Starts the app from source.

```bash
sc dev
sc dev --port=4000
```

### `sc start`

Starts the app in production-style mode.

```bash
sc start
sc start --port=4000
sc start --watch
```

### `sc build`

Builds the current app.

```bash
sc build
```

### `sc lint`

Runs ESLint from the app root.

```bash
sc lint
```

### `sc test`

Runs the app test suite.

```bash
sc test
```

### `sc generate` / `sc g`

Generates framework resources.

```bash
sc generate controller user
sc g r user
```

## Aliases

- `sc g` -> `sc generate`
- `c` -> `controller`
- `s` -> `service`
- `m` / `mo` -> `module`
- `mw` -> `middleware`
- `t` -> `type`
- `r` -> `route`

## App Root Rule

The CLI only allows certain commands outside a Sculptor app root:

- `sc new`
- `sc help`
- `sc version`

The runtime commands require `sculptor.json` in the current app root.

If `sc` conflicts with another command on your system, the package also exposes a `sculptor` binary.

Next:

- [[Generators]]
- [[Testing]]
