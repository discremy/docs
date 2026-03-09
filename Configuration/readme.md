---
order: 800
---

# Configuration

Discremy reads configuration from `config.discremy.js` in your project root.

## Full Example

```js
const { GatewayIntentBits } = require('discord.js');

module.exports = {
  bot: {
    token: 'YOUR_BOT_TOKEN',
    clientId: 'YOUR_CLIENT_ID',
    avatar: null
  },
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
    GatewayIntentBits.GuildMembers,
    GatewayIntentBits.MessageContent
  ],
  api: {
    enabled: false,
    port: 3000
  },
  modules: {
    mongodb: {
      enabled: false,
      uri: 'mongodb://127.0.0.1:27017',
      name: 'discremy_db'
    },
    mysql: {
      enabled: false,
      host: '127.0.0.1',
      port: 3306,
      user: 'root',
      password: '',
      database: 'discremy_db'
    }
  }
};
```

## Required Keys

- `bot.token`
- `bot.clientId`

## Module Keys

- `modules.mongodb`: `enabled`, `uri`, `name`
- `modules.mysql`: `enabled`, `host`, `user`, `database`

## Notes

- Enable only the modules your bot actually uses.
- If a module is enabled, the matching package must be installed.
- CLI preflight validates dependencies and required module fields before boot.
