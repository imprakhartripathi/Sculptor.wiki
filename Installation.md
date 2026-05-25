# Installation

## Requirements

- Node.js
- npm

The repo is set up as an npm workspace monorepo.

## From Source

Clone the repository and install dependencies:

```bash
npm install
```

## Create a New App

Use the CLI to scaffold a new app:

```bash
sc new demo
```

That command creates a new Sculptor app with the default package set and scaffold files.

## Workspace Layout

The repository root includes:

- `app/`
- `packages/*`

Root scripts are available for build, lint, and test workflows:

```bash
npm run build
npm run lint
npm test
```
