# Runtime Lifecycle

This is the lifecycle used by the runtime package.

For the full boot and request story, see [[Framework Lifecycle]] and [[Error Handling]].

## 1. App Startup

The app entrypoint calls `startApp()` from `@sculptor/core`.

Typical scaffolded entrypoint:

```ts
import { createApp, startApp } from "@sculptor/core";

const app = createApp();
app.disable("x-powered-by");

void startApp({ registry, app });
```

## 2. Config Loading

The runtime loads `sculptor.json`, `props.json`, and `.env` through `@sculptor/config`.

If `rootDir` is not supplied, Sculptor discovers the app root automatically by walking upward from `process.cwd()` and looking for `sculptor.json` first, then `props.json`.

The merged config drives:

- routing style
- dev server choice
- logging
- test generation
- port and prefix

## 3. Package Resolution

The runtime resolves package indexes first.

- package metadata is read from `@Package({...})`
- package ownership is tracked in `sculptor.packages.json`
- package composition is flattened into runtime arrays
- helper-tagged files stay tracked without creating sync noise
- functional package metadata is preserved as package metadata, while constructable providers are what enter the DI container

## 4. Registry Loading

The app registry provides the global composition for the app.

The runtime uses that registry instead of hard-wiring route registration in `src/main.ts`.

## 5. Router Creation

`@sculptor/router` assembles controllers and functional routes into an Express router.

It also rejects duplicate routes before the server starts.

## 6. Middleware Registration

Middleware can be attached:

- at controller class level
- at controller method level
- inside functional router scopes
- directly in the global registry

## 7. Server Startup

The runtime resolves the port in this order:

1. `startApp({ port })`
2. `process.env.PORT`
3. `props.json` `app.port`
4. `3000`

If `listen: false` is set, the runtime stops after bootstrapping and does not bind a socket.

## 8. Request Handling

- the request enters the Express app
- `req.ctx` is available
- middleware runs
- the matched route handler runs
- framework errors go through the configured error hook when present
- the runtime prints the bound port and localhost URL
- `sc dev` and `sc start` surface clean, user-facing errors when run outside an app root

Next:

- [[Architecture]]
- [[Testing]]
