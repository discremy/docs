---
order: 300
---

# Changelog

## 26.5.31

### Added

- Built-in `interactionCreate` command dispatcher with runtime `userPerms` checks.
- Recursive command loading across subfolders in `src/commands/{slash,user,message}`.
- Support for `once: true` events and automatic async error catching in event listeners.
- Programmatic configuration (`new Discremy({ config })`), guild-scoped command deployment (`bot.guildId`), and `bot.shutdown()` graceful lifecycle handling (`SIGINT`/`SIGTERM`).
- TypeScript definitions (`types/index.d.ts`) and automated unit tests (`node --test`).
- Access to `req.client` / `app.locals.client` and structured `{ method, middlewares, handler }` exports in the REST API.

### Changed

- Moved config loading from module import time into `Core` constructor (`DISCREMY_CONFIG_NOT_FOUND`).
- Safer default `allowedMentions` (no `@everyone` by default) and non-privileged default `intents` (`[GatewayIntentBits.Guilds]`).
- Mapped `userPerms` / `defaultMemberPermissions` properly to Discord's `default_member_permissions` REST field.
- `connect()` now awaits enabled database adapters before logging into Discord and starting the API server.
- Removed `moment` dependency in `Logger` in favor of native timestamp formatting and shared terminal utilities.
- Updated `discremy create` / `init` scripts to use `"discremy start"` and safe `process.env` fallbacks.

## 2026-03

### Added

- Optional MySQL module support via `@discremy/mysql`.
- Standalone API for external usage in `@discremy/mysql`.
- Premium CLI preflight style with structured checks.

### Changed

- MongoDB integration moved to `@discremy/mongodb` optional package.
- Core boot process validates optional modules before startup.
- Loader notices for missing command folders are clearer and less noisy.
- Logger output upgraded with professional visual style.
