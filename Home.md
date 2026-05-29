# SculptorTS

SculptorTS is a TypeScript-first, Express-based framework for building APIs with decorator controllers, functional routers, or both together.

The current `v0.3.x` pre-release line is package-aware, registry-aware, scanner-aware, AI-aware, DI-enabled, and still lightweight.

Expect minor changes and fixes until `v1.0.0`.

## What It Includes

- package indexes with `@Package({...})`
- explicit DI through `@sculptor/di`
- registry-backed package tracking through `sculptor.packages.json`
- decorator routing, functional routing, and hybrid routing
- CLI scaffolding and generators
- `AGENTS.md` generation for AI coding agents
- config loading from `sculptor.json`, `props.json`, and `.env`
- `@sculptor/paws` logging with dog mode personalities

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
```

## Start Here

- [[Getting Started]]
- [[Installation]]
- [[Creating Your First App]]

## Core Docs

- [[Package Overview]]
- [[Architecture]]
- [[Runtime Lifecycle]]
- [[Controllers]]
- [[Routes]]
- [[Middleware]]
- [[Configuration]]
- [[CLI]]
- [[Generators]]
- [[Testing]]
- [[FAQ]]
