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

### `sc agents` / `sc agents refresh`

Generates `AGENTS.md` for AI coding agents and refreshes it when the framework surface changes.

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

Behavior:

- validates package metadata before compiling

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

### `sc sync`

Synchronizes `sculptor.packages.json` and validates package ownership.

```bash
sc sync
sc sync -p=health
```

### `sc ls` / `sc list`

Prints tree and package diagnostics.

```bash
sc ls
sc ls -t
sc list -t -package=health
```

### `sc pkg` / `sc package`

Prints package diagnostics.

```bash
sc pkg health
sc package health
```

### `sc reg` / `sc register` / `sc r`

Registers a file in the package registry.

```bash
sc reg src/app/temp/temp.middleware.ts
```

### `sc ureg` / `sc unreg` / `sc unregister` / `sc ur`

Unregisters a file from the package registry.

```bash
sc unregister src/app/temp/temp.middleware.ts
```

### `sc rm` / `sc remove`

Deletes a file and syncs the registry.

```bash
sc remove src/app/temp/temp.middleware.ts
```

### `sc config`

Reads, writes, and lists app config.

```bash
sc config get logging
sc config set logging.dogMode=false
sc config list
```

### `sc install deps` / `sc i deps`

Replays dependency installation inside a Sculptor app after an interrupted setup.

### `sc doctor`

Runs diagnostics for the current app or the current environment.

It checks:

- CLI version and package-manager detection
- package registry health
- package index metadata
- legacy registry shapes
- compatibility warnings

### `sc update`

Updates the globally installed `@sculptor/cli` only.

It does not update runtime packages globally.

## App Root Rule

The CLI only allows certain commands outside a Sculptor app root:

- `sc new`
- `sc agents`
- `sc agents refresh`
- `sc help`
- `sc version`
- `sc doctor`
- `sc update`

The runtime commands require `sculptor.json` in the current app root.

### `sc generate` / `sc g`

Generates framework resources.

```bash
sc generate controller user
sc g r user
sc g pkg user
```

## Aliases

- `sc g` -> `sc generate`
- `pkg` -> `package`
- `ls` -> `list`
- `reg` -> `register`
- `ureg` -> `unreg` -> `unregister` -> `ur`
- `rm` -> `remove`

## Package Targets

Package-targeting flags accept exact package names and do not singularize or pluralize them.

Supported forms:

- `-p`
- `--p`
- `-pkg`
- `--pkg`
- `-package`
- `--package`

Each flag accepts either `=value` or a separated value:

```bash
sc g pkg health -p=health
sc g pkg health --pkg health
sc ls -t --package=health
```

## App Root Rule

The CLI only allows certain commands outside a Sculptor app root:

- `sc new`
- `sc help`
- `sc version`
- `sc doctor`
- `sc update`

The runtime commands require `sculptor.json` in the current app root.

If `sc` conflicts with another command on your system, the package also exposes a `sculptor` binary.

Next:

- [[Generators]]
- [[Testing]]
