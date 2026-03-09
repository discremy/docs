---
order: 700
---

# CLI Preflight

Discremy validates your project before starting the bot.

## What it checks

- `config.discremy.js` exists.
- Optional module dependencies are installed when enabled.
- Required config fields for enabled modules are present.

## Example output

```txt
DISCREMY  CLI Preflight
============================================================
[OK] Config file loaded
[OK] MongoDB module dependency
[OK] MongoDB module config
[OK] Startup validation
============================================================
```

## Common errors

- Missing package:
  - `Please install the dependency @discremy/mongodb before enabling modules.mongodb.`
  - `Please install the dependency @discremy/mysql before enabling modules.mysql.`
- Missing module config:
  - MongoDB requires `modules.mongodb.uri` and `modules.mongodb.name`.
  - MySQL requires `modules.mysql.host`, `modules.mysql.user`, and `modules.mysql.database`.

## Install commands

```bash
npm i @discremy/mongodb
npm i @discremy/mysql
```
