# Testing

SculptorTS uses Vitest in scaffolded apps.

## App Tests

Run the test suite from the app root:

```bash
sc test
```

## Generated App Tests

Scaffolded apps can generate a test harness under `src/tests`.

Generated files include:

- `src/tests/main.spec.ts`
- `src/tests/health.controller.spec.ts` in decorator or hybrid mode
- `src/tests/health.route.spec.ts` in functional or hybrid mode
- `src/tests/registry.ts`
- `src/tests/runner.ts`
- `src/tests/runner.spec.ts`

## Test Registry

`src/tests/registry.ts` collects generated spec entrypoints.

`src/tests/runner.ts` imports the registry entries.

`src/tests/runner.spec.ts` is the Vitest entrypoint used by `sc test`.

## `sc test`

Run the app test suite from the app root:

```bash
sc test
```

If `src/tests/runner.spec.ts` exists, the CLI runs that entrypoint. Otherwise it falls back to `vitest run`.

## Test Generation Behavior

- `testing.generate = true` generates test files for scaffolded apps and generated resources
- `testing.generate = false` disables generated test files
- the test harness rewrites itself when new generated specs are added
- package-aware generation keeps tests aligned with package indexes and generated marker blocks
- class, functional, and hybrid smoke apps can be used to validate the framework release line end-to-end

Next:

- [[Runtime Lifecycle]]
- [[FAQ]]
