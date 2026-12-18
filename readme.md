---
order: 1000
---

# Discremy Documentation

Build Discord bots quickly, with optional modules, built-in REST API routing, and a scalable architecture.

Discremy is a framework for Discord bot development based on JavaScript and `discord.js` v14, focused on productivity, safety, and extensibility.

!!!info Requirements
Use **Node.js v20 or higher**.
!!!

## Why Discremy

- Fast project bootstrap with `npx discremy create my-bot` or `npx discremy init`.
- Built-in `interactionCreate` dispatcher with `userPerms` enforcement (overridable by your own event).
- Automatic slash, user, and message command loading (including nested folders).
- Startup preflight in CLI with dependency and config validation plus graceful shutdown (`SIGINT`/`SIGTERM`).
- Optional module ecosystem (`@discremy/mongodb`, `@discremy/mysql`).
- Built-in Express 5 file-based REST API routing with `req.client` access.
- TypeScript `.d.ts` definitions included for full IDE autocompletion.

## Quick Start

Create a new project interactively:

```bash
npx discremy create my-bot
```

Or install manually:

```bash
npm i discremy
```

Optional modules:

```bash
npm i @discremy/mongodb
npm i @discremy/mysql
```

## Next Steps

- [Getting Started](/Getting-Started/readme.md)
- [Configuration](/Configuration/readme.md)
- [CLI Reference](/CLI/readme.md)
- [Project Structure](/Structure/readme.md)
- [Modules](/Modules/readme.md)
- [Troubleshooting](/Troubleshooting/readme.md)
