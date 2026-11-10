# Generators

The CLI generator layer is backed by `@sculptor/template-registry`.

## Package-Aware Generation

Package-aware generation creates or updates a package index and package-local files together.

```bash
sc g pkg user
sc g pkg user in src/app/pkgs
sc g pkg user -p=user
```

Rules:

- with `-p`, `-pkg`, `-package`, `--p`, `--pkg`, or `--package`, the target is package-relative
- without a package flag, `in` is project-relative
- package names are exact and are not singularized or pluralized
- path fragments supplied to `in` can use `/` or `.` separators and are normalized before writing
- generated package indexes use marker blocks so manual code outside generated regions survives regeneration
- package registry entries track `registered` state and helper tags

Generated package output includes:

- `index.ts`
- controller
- service
- repository
- dto/types support
- functional package factories when functional mode is selected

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
- `--functional`, `-f`, `-fun`, and `--fun` add paired functional files
- generated services and repositories use explicit decorators in the current release line
- functional generation emits function-based services, repositories, route handlers, and package factories

## Codec and Validator

```bash
sc g codec uuid
sc g validator isPositive
```

Outside a package, codecs are generated under `codec/` and validators under `validator/` at the project root. With a package target, each helper is generated directly in the detected package root.

## Service

```bash
sc generate service user
sc g s user
```

Generated file:

- `src/app/services/user.service.ts`

Services are generated with `@Service()` in the `v1.1.0` release line.

## Repository

```bash
sc generate repository user
sc g repo user
```

Generated file:

- `src/app/repositories/user.repository.ts`

Repositories are generated with `@Repository()` in the `v1.1.0` release line.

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

Default generation stays functional:

- middlewares are generated as normal request handlers by default
- class-based middleware can be layered later, but it is not the default scaffold style
- `@Middleware()` is still available as a semantic decorator for package metadata and future extensibility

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
When controller generation uses `--functional`, the CLI emits paired functional route and handler files instead of only the controller class.

## Output Rules

- `in <path>` writes to a custom output directory
- types default to `src/app/types`
- route generation uses `FunctionalRouter(prefix)`
- generated specs are added to the test harness when test generation is enabled
- generated package indexes only mutate the generated marker blocks, not the surrounding hand-written code
- functional package indexes use `handlers`, `services`, `repositories`, and `customLinkedHelper` in the emitted package contract
- new scaffolds generate the native Express builder startup style for `v1.1.0`

Next:

- [[Testing]]
- [[Controllers]]
