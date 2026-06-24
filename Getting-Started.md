# Getting Started

SculptorTS is organized as a small set of packages that work together:

- `@sculptor/core` boots the runtime and exposes the native Express builder
- `@sculptor/router` handles controller decorators and functional routers
- `@sculptor/config` loads framework and runtime config
- `@sculptor/di` provides explicit injection and package metadata
- `@sculptor/paws` prints logs
- `@sculptor/cli` scaffolds apps, generates resources, keeps package metadata in sync, and updates projects with version guards
- `@sculptor/template-registry` owns scaffold and generator templates

The fastest way to get started is to install the CLI globally, scaffold an app, and run it from the app root.

New `v1.1.0` apps use the Express builder startup style automatically, so new scaffolds need less `appRoot` boilerplate.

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
