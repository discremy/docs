---
order: 900
---

# Getting Started

Create your first Discremy bot in minutes.

## 1) Create project with CLI

The fastest way is using the interactive CLI:

```bash
npx discremy init
```

This command will ask you:
- Project name
- Whether to include MongoDB module
- Whether to include MySQL module
- Whether to include REST API support
- Bot token and client ID (optional, can configure later)

!!!success Automated Setup
`discremy init` creates the full project structure, installs dependencies in `package.json`, and generates example commands/events.
!!!

## 2) Manual setup (alternative)

If you prefer manual setup:

```bash
mkdir my-bot
cd my-bot
npm init -y
npm i discremy
```

Create `config.discremy.js`:

```js
const { GatewayIntentBits } = require('discord.js');

module.exports = {
  bot: {
    token: 'YOUR_BOT_TOKEN',
    clientId: 'YOUR_CLIENT_ID'
  },
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages,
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

Create project structure:

```txt
my-bot/
  config.discremy.js
  src/
    commands/
      slash/
    events/
```

## 3) Start your bot

```bash
npm start
```

Or with discremy CLI:

```bash
npx discremy start
```

Discremy runs a preflight check before startup and reports any missing dependencies or config issues.
