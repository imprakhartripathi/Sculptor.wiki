# Generators

The CLI generator layer is backed by `@sculptor/template-registry`.

## Controller

```bash
sc generate controller user
sc g c user
```

Generated files:

- `src/app/controllers/user.controller.ts`
- `src/app/routes/user.route.ts` and `src/app/handlers/user.route.handler.ts` when `--functional` is used
- `src/tests/user.controller.spec.ts` when testing generation is enabled

Default behavior:

- controller-first output
- `--functional` adds paired route and handler files

## Service

```bash
sc generate service user
sc g s user
```

Generated file:

- `src/app/services/user.service.ts`

## Module

```bash
sc generate module user
sc g mo user
```

Generated file:

- `src/app/modules/user.module.ts`

## Middleware

```bash
sc generate middleware auth
sc g mw auth
```

Generated file:

- `src/app/middlewares/auth.middleware.ts`

Test generation:

- `src/tests/auth.middleware.spec.ts` when `testing.generate = true`

## Type

```bash
sc generate type user
sc g t user
sc g t user -i
sc g t user -c
sc g t user -e
```

Generated files:

- `src/app/types/user.type.ts`
- `src/app/types/user.interface.ts`
- `src/app/types/user.class.ts`
- `src/app/types/user.enum.ts`

## Route

```bash
sc generate route user
sc g r user
```

Generated files:

- `src/app/routes/user.route.ts`
- `src/app/handlers/user.route.handler.ts`
- `src/tests/user.route.spec.ts` when testing generation is enabled

Route generation always emits the paired functional route and handler files.

## Output Rules

- `in <path>` writes to a custom output directory
- types default to `src/app/types`
- route generation uses `FunctionalRouter(prefix)`
- generated specs are added to the test harness when test generation is enabled

Next:

- [[Testing]]
- [[Controllers]]
