---
order: 700
---

# CLI & Preflight

Discremy includes a built-in CLI for scaffolding projects and running preflight validation before booting your bot.

## Available Commands

```bash
discremy create [dir]   # Create a new Discremy project (use "." for current directory)
discremy init [dir]     # Alias of create
discremy start          # Run preflight checks and start your bot
```

## What `discremy start` checks

- `config.discremy.js` exists and loads cleanly.
- Optional module dependencies (`@discremy/mongodb`, `@discremy/mysql`) are installed when enabled.
- Required config fields for enabled modules are present.

## Example output

```txt
 DISCREMY  CLI Preflight
================================================================================
Checks before startup
================================================================================
[OK] Config file loaded
[OK] MongoDB module dependency
[OK] MongoDB module config
[OK] Startup validation
================================================================================
```

## Graceful Shutdown

When running via `discremy start`, sending `SIGINT` (Ctrl+C) or `SIGTERM` automatically triggers `bot.shutdown()`, closing the Discord gateway client, the Express API server (if enabled), and active database connections.

## Common preflight errors

- Missing package:
  - `Please install the dependency @discremy/mongodb before enabling modules.mongodb.`
  - `Please install the dependency @discremy/mysql before enabling modules.mysql.`
- Missing module config:
  - MongoDB requires `modules.mongodb.uri` and `modules.mongodb.name`.
  - MySQL requires `modules.mysql.host`, `modules.mysql.user`, and `modules.mysql.database`.

## Install optional modules

```bash
npm i @discremy/mongodb
npm i @discremy/mysql
```
