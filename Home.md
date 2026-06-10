# SculptorTS

SculptorTS is a TypeScript-first, Express-based framework for building APIs with decorator controllers, functional routers, or both together.

The current `v1.0.2` release line is package-aware, registry-aware, scanner-aware, AI-aware, DI-enabled, and still lightweight.

Future changes should stay additive and backwards-conscious.

## What It Includes

- package indexes with `@Package({...})`
- functional package factories alongside class-based package indexes
- exact package names with no hidden singular/plural normalization
- exact file registration, unregistering, and removal flows
- explicit DI through `@sculptor/di`
- registry-backed package tracking through `sculptor.packages.json`
- decorator routing, functional routing, and hybrid routing
- CLI scaffolding and generators
- `AGENTS.md` generation for AI coding agents
- config loading from `sculptor.json`, `props.json`, and `.env`
- `@sculptor/paws` logging with dog mode personalities
- calm diagnostics with `sc doctor`
- `sc update` scoped to the global CLI only
- clean framework errors instead of raw Express HTML pages

## Quick Start

```bash
npm i -g @sculptor/cli
sc new demo
cd demo
sc dev
```

Then:

```bash
sc g pkg user
sc doctor
sc sync
sc reg pkg user
sc rm pkg user
```

## Start Here

- [[Getting Started]]
- [[Installation]]
- [[Creating Your First App]]

## Core Docs

- [[Package Overview]]
- [[Architecture]]
- [[Runtime Lifecycle]]
- [[Framework Lifecycle]]
- [[Error Handling]]
- [[Controllers]]
- [[Routes]]
- [[Middleware]]
- [[Configuration]]
- [[CLI]]
- [[Generators]]
- [[Application Patterns]]
- [[Testing]]
- [[FAQ]]
