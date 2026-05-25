# Getting Started

SculptorTS is organized as a small set of packages that work together:

- `@sculptor/core` boots the runtime
- `@sculptor/router` handles controller decorators and functional routers
- `@sculptor/config` loads framework and runtime config
- `@sculptor/paws` prints logs
- `@sculptor/cli` scaffolds apps and generates resources

The fastest way to get started is to scaffold an app and run it from the app root.

```bash
sc new demo
cd demo
sc dev
```

If you are working in the repository itself, the root scripts are also available:

```bash
npm install
npm run build
npm test
```

Next:

- [[Installation]]
- [[Creating Your First App]]
- [[Package Overview]]
