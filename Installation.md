# Installation

## Requirements

- Node.js
- npm

## Install the CLI

```bash
npm i -g @sculptor/cli
```

That gives you the `sc` command for scaffolding and running Sculptor apps.

## Create a New App

Create an app with the CLI:

```bash
sc new demo
cd demo
```

The scaffold creates a working Sculptor app with the framework packages wired in, including:

- `@sculptor/core`
- `@sculptor/router`
- `@sculptor/config`
- `@sculptor/paws`

## Start the App

```bash
sc dev
```

## Verify the CLI

You can check the installed CLI with:

```bash
sc --version
```
