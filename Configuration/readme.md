---
order: 800
---

# Configuration

By default, Discremy reads configuration from `config.discremy.js` in your project root. You can also pass configuration programmatically via `new Discremy({ config })`.

## Full Example

```js
const { GatewayIntentBits } = require('discord.js');

module.exports = {
  bot: {
    token: process.env.DISCORD_TOKEN || 'YOUR_BOT_TOKEN',
    clientId: process.env.DISCORD_CLIENT_ID || 'YOUR_CLIENT_ID',
    // Optional: deploy commands to a single guild for instant testing
    guildId: process.env.DISCORD_GUILD_ID || undefined,
    avatar: null
  },
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages
    // Privileged intents (enable in Discord Developer Portal before using):
    // GatewayIntentBits.GuildMembers,
    // GatewayIntentBits.MessageContent
  ],
  allowedMentions: {
    parse: ['users', 'roles'],
    repliedUser: false
  },
  commands: {
    autoDeploy: true,
    autoHandleInteractions: true
  },
  api: {
    enabled: false,
    port: 3000,
    host: '0.0.0.0',
    routesDir: 'src/api'
  },
  modules: {
    mongodb: {
      enabled: false,
      uri: process.env.MONGODB_URI || 'mongodb://127.0.0.1:27017',
      name: 'discremy_db'
    },
    mysql: {
      enabled: false,
      host: process.env.MYSQL_HOST || '127.0.0.1',
      port: 3306,
      user: process.env.MYSQL_USER || 'root',
      password: process.env.MYSQL_PASSWORD || '',
      database: 'discremy_db'
    }
  }
};
```

## Required Keys

- `bot.token`: Discord bot token.
- `bot.clientId`: Discord application client ID.

## Optional Core Keys

- `bot.guildId` / `commands.guildId`: Deploy commands to a specific guild instead of globally (ideal for development).
- `intents`: Defaults to `[GatewayIntentBits.Guilds]` (non-privileged safe default).
- `allowedMentions`: Defaults to `{ parse: ['users', 'roles'], repliedUser: false }` to prevent accidental `@everyone` pings.
- `commands.autoDeploy`: Set to `false` if you want to call `bot.deployCommands()` manually.
- `commands.autoHandleInteractions`: Set to `false` to disable Discremy's built-in `interactionCreate` dispatcher.
- `api`: Controls the built-in Express 5 REST server (`enabled`, `port`, optional `host` and `routesDir`).

## Programmatic Configuration

Useful for tests or custom environments:

```js
const Discremy = require('discremy');

const bot = new Discremy({
  baseDir: __dirname,
  config: {
    bot: {
      token: process.env.DISCORD_TOKEN,
      clientId: process.env.DISCORD_CLIENT_ID
    }
  }
});

await bot.connect();
```

## Module Keys

- `modules.mongodb`: `enabled`, `uri`, `name`
- `modules.mysql`: `enabled`, `host`, `user`, `database`
