# Runtime Lifecycle

This is the lifecycle used by the runtime package.

## 1. App Startup

The app entrypoint calls `startApp()` from `@sculptor/core`.

Typical scaffolded entrypoint:

```ts
void startApp({ registry, rootDir: appRoot });
```

## 2. Config Loading

The runtime loads `sculptor.json`, `props.json`, and `.env` through `@sculptor/config`.

The merged config drives:

- routing style
- dev server choice
- logging
- test generation
- port and prefix

## 3. Registry Loading

The app registry provides the controllers and routes that belong to the app.

The runtime uses that registry instead of hard-wiring route registration in `src/main.ts`.

## 4. Router Creation

`@sculptor/router` assembles controllers and functional routes into an Express router.

It also rejects duplicate routes before the server starts.

## 5. Middleware Registration

Middleware can be attached:

- at controller class level
- at controller method level
- inside functional router scopes

## 6. Server Startup

The runtime resolves the port in this order:

1. `startApp({ port })`
2. `process.env.PORT`
3. `props.json` `app.port`
4. `3000`

If `listen: false` is set, the runtime stops after bootstrapping and does not bind a socket.

## 7. Request Handling

- the request enters the Express app
- middleware runs
- the matched route handler runs
- framework errors go through the configured error hook when present
- the runtime prints the bound port and localhost URL

Next:

- [[Architecture]]
- [[Testing]]
