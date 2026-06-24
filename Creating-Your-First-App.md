# Creating Your First App

Start with the scaffold:

```bash
npm i -g @sculptor/cli
sc new demo
cd demo
sc dev
```

The scaffolded app includes the framework wiring you need to start building:

- `package.json`
- `sculptor.json`
- `props.json`
- `src/main.ts`
- `src/registry.ts`
- `src/<package>/index.ts` for package-owned features
- `sculptor.packages.json`
- `AGENTS.md` when generated
- `src/tests/...` when test generation is enabled
- helper-linked file metadata for any helper files you intentionally register

New `v1.1.0` scaffolds use the native Express builder startup style in `src/main.ts`, while legacy startup remains supported for older apps.

## Typical Workflow

1. Scaffold the app with `sc new`.
2. Open `sculptor.json` and `props.json` to set routing, logging, port, and test generation.
3. Add package indexes with `sc g pkg <name>` or keep simple features unpackaged when you want a lighter app.
4. Use `--functional`, `-f`, `-fun`, or `--fun` when you want functional output instead of class-based defaults.
5. Use `createApp()` in `src/main.ts` when you want to configure native Express middleware, settings, or locals.
6. Run `sc dev` while editing.
7. Run `sc sync` to keep the package registry aligned.
8. Run `sc doctor` if you want a calm compatibility and health report.
9. Run `sc test` before you publish or share the app.

## Example

The default scaffold boots the app through `@sculptor/core`, a registry export, and the native Express builder:

```ts
import compression from "compression";
import helmet from "helmet";

import { paws } from "@sculptor/paws";
import { createApp, startApp } from "@sculptor/core";
import { registry } from "./registry.js";

const app = createApp();

paws.boot();

app.disable("x-powered-by");
app.use(compression());
app.use(helmet());

void startApp({ registry, app });
```

Next:

- [[Controllers]]
- [[Routes]]
- [[Testing]]
