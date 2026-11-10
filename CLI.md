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

Package targets accept exact names only and support `-p`, `--p`, `-pkg`, `--pkg`, `-package`, and `--package`.

### `sc ls` / `sc list`

Prints tree and package diagnostics.

```bash
sc ls
sc ls -t
sc list -t -package=health
```

Tree view aliases also include `-tree` and `--t`.

### `sc pkg` / `sc package`

Prints package diagnostics.

```bash
sc pkg health
sc package health
```

Package diagnostics use exact package names and can inspect package ownership, index paths, and tracked files.

### `sc reg` / `sc register` / `sc r`

Registers a file in the package registry.

```bash
sc reg src/app/temp/temp.middleware.ts
```

`sc reg pkg <name>` registers a package entry in the central registry, while `sc reg <file>` resolves exact file names and confirms the target before mutating anything.

### `sc ureg` / `sc unreg` / `sc unregister` / `sc ur`

Unregisters a file from the package registry.

```bash
sc unregister src/app/temp/temp.middleware.ts
```

The same exact-path behavior applies here. Files are resolved before confirmation, and missing files fail cleanly.

### `sc rm` / `sc remove`

Deletes a file and syncs the registry.

```bash
sc remove src/app/temp/temp.middleware.ts
```

`sc rm pkg <name>` removes a package and its registry entry. The CLI refuses to delete package index files directly.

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
- functional package and helper metadata

### `sc update`

Updates the globally installed `@sculptor/cli` only.

It does not update runtime packages globally.
It also prints clean errors without raw stack traces when run outside an app root.

### `sc help`

Prints terminal-friendly help output instead of raw markdown.

Behavior:

- highlights headings and inline code for readability in TUI terminals
- includes links to the GitHub wiki, npm org page, and public guide

### `sc report`

Prints support and reporting links for the current release line.

Behavior:

- shows the GitHub issues page
- shows the support email address
- shows the learn-more page
- includes the wiki, npm org page, and guide links

### `sc update project`

Updates the current Sculptor project to the latest available Sculptor release line.

Behavior:

- queries the latest published `@sculptor/core` version
- compares it with the current project version
- requires `--force` for major upgrades
- warns before minor and patch upgrades and asks for confirmation
- updates the project-local Sculptor package versions and then reinstalls dependencies

Examples:

```bash
sc update project
sc update project --force
```

## App Root Rule

The CLI only allows certain commands outside a Sculptor app root:

- `sc new`
- `sc agents`
- `sc agents refresh`
- `sc help`
- `sc version`
- `sc doctor`
- `sc update`
- `sc report`
- `sc update project` when you are inside a Sculptor app root

The runtime commands require `sculptor.json` in the current app root.

### `sc generate` / `sc g`

Generates framework resources.

```bash
sc generate controller user
sc g r user
sc g pkg user
sc g codec uuid
sc g validator isPositive
```

Codec and validator helpers are written directly to the detected package root when a package target is supplied. Outside a package, they are written under project-root `codec/` and `validator/` directories, created automatically when needed.

## Aliases

- `sc g` -> `sc generate`
- `pkg` -> `package`
- `ls` -> `list`
- `reg` -> `register`
- `ureg` -> `unreg` -> `unregister` -> `ur`
- `rm` -> `remove`
- `sc g c user --functional`, `-f`, `-fun`, and `--fun` opt into paired functional generation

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
- `sc report`
- `sc update project` when you are inside a Sculptor app root

The runtime commands require `sculptor.json` in the current app root.

If `sc` conflicts with another command on your system, the package also exposes a `sculptor` binary.

Next:

- [[Generators]]
- [[Testing]]
