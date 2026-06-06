# Getting Started

SculptorTS is organized as a small set of packages that work together:

- `@sculptor/core` boots the runtime
- `@sculptor/router` handles controller decorators and functional routers
- `@sculptor/config` loads framework and runtime config
- `@sculptor/di` provides explicit injection and package metadata
- `@sculptor/paws` prints logs
- `@sculptor/cli` scaffolds apps, generates resources, and keeps package metadata in sync
- `@sculptor/template-registry` owns scaffold and generator templates

The fastest way to get started is to install the CLI globally, scaffold an app, and run it from the app root.

```bash
npm i -g @sculptor/cli
sc new demo
cd demo
sc dev
```

Next:

- [[Installation]]
- [[Creating Your First App]]
- [[Package Overview]]
