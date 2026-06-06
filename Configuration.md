# Configuration

SculptorTS reads framework and runtime config from the app root.

## Files

- `sculptor.json`
- `props.json`
- `.env`

## `sculptor.json`

Framework behavior is declared here.

Common settings documented in the repo:

- `project.srcRoot`
- `project.entryFile`
- `project.devServer`
- `routing.style`
- `testing.generate`
- `testing.framework`
- `logging.enabled`
- `logging.dogMode`
- `frameworkLock`

Example:

```json
{
  "project": {
    "srcRoot": "src",
    "entryFile": "main.ts",
    "devServer": "tsx"
  },
  "logging": {
    "enabled": true,
    "dogMode": true
  },
  "routing": {
    "style": "hybrid"
  },
  "testing": {
    "generate": true,
    "framework": "vitest"
  },
  "frameworkLock": true
}
```

## `props.json`

Runtime settings live here.

Example:

```json
{
  "app": {
    "port": 3000,
    "prefix": "/api"
  }
}
```

## Merge Behavior

The config package merges values in this order:

1. framework defaults
2. `sculptor.json`
3. `props.json`
4. `.env`
5. runtime overrides

Later values overwrite earlier values. Nested objects are merged recursively.

## Lookup

Use `getConfig(pathExpression, rootDir?)` for dot-path lookups.

```ts
getConfig("app.port");
```

`loadConfig(rootDir?)` returns the merged config shape used by the runtime and CLI.

## Routing Settings

- `routing.style = "decorator"` uses class-based controllers
- `routing.style = "functional"` uses functional routing
- `routing.style = "hybrid"` supports both
- generation flags such as `--functional`, `-f`, `-fun`, and `--fun` opt into functional output when the CLI generates resources

## Testing Settings

- `testing.generate = true` generates test files for scaffolded resources
- `testing.generate = false` disables generated test files
- `testing.framework = "vitest"`

## Logging Settings

`@sculptor/paws` reads logging from `sculptor.json`.

- `logging.enabled = false` disables logging
- `logging.dogMode = true` enables the dog mode personalities

Next:

- [[Runtime Lifecycle]]
- [[Testing]]
