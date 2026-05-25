# Creating Your First App

Start with the scaffold:

```bash
sc new demo
cd demo
sc dev
```

The scaffolded app includes:

- `package.json`
- `sculptor.json`
- `props.json`
- `src/main.ts`
- `src/registry.ts`
- `src/app/...`
- `src/tests/...` when test generation is enabled

## Typical Workflow

1. Scaffold the app with `sc new`.
2. Open the generated `sculptor.json` and `props.json`.
3. Add controllers or functional routes.
4. Run `sc dev` while editing.
5. Run `sc test` before you commit.

## Example

The default scaffold boots the app through `@sculptor/core` and a registry export:

```ts
import { paws } from "@sculptor/paws";
import { startApp } from "@sculptor/core";
import { fileURLToPath } from "node:url";
import { registry } from "./registry.js";

const appRoot = fileURLToPath(new URL("..", import.meta.url));

process.env.SCULPTOR_ROOT_DIR = appRoot;
paws.boot();

void startApp({ registry, rootDir: appRoot });
```

Next:

- [[Controllers]]
- [[Routes]]
- [[Testing]]
