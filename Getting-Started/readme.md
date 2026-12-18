---
order: 900
---

# Getting Started

Create your first Discremy bot in minutes.

## 1) Create project with CLI

The fastest way is using the interactive CLI:

```bash
npx discremy create my-bot
```

Or initialize inside an empty current directory:

```bash
npx discremy init .
```

The wizard will ask you for:
- Project name (if not passed as an argument)
- Whether to include the MongoDB module
- Whether to include the MySQL module
- Whether to include REST API support
- Bot token and client ID (optional, can be set later or via environment variables)

!!!success Automated Setup
`discremy create` generates `package.json`, `config.discremy.js`, `index.js`, `.gitignore`, and starter command/event files. A built-in `interactionCreate` handler runs your slash commands automatically.
!!!

## 2) Manual setup (alternative)

If you prefer setting up a project manually:

```bash
mkdir my-bot
cd my-bot
npm init -y
npm i discremy
```

Create `index.js`:

```js
const Discremy = require('discremy');

const bot = new Discremy();
bot.connect();
```

Create `config.discremy.js`:

```js
const { GatewayIntentBits } = require('discord.js');

module.exports = {
  bot: {
    token: process.env.DISCORD_TOKEN || 'YOUR_BOT_TOKEN',
    clientId: process.env.DISCORD_CLIENT_ID || 'YOUR_CLIENT_ID'
  },
  intents: [
    GatewayIntentBits.Guilds,
    GatewayIntentBits.GuildMessages
  ],
  api: {
    enabled: false,
    port: 3000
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

Create the project folders:

```txt
my-bot/
  config.discremy.js
  index.js
  package.json
  src/
    commands/
      slash/
    events/
```

In `package.json`, set your start script:

```json
{
  "scripts": {
    "start": "discremy start"
  }
}
```

## 3) Start your bot

```bash
npm start
```

Or directly via the CLI:

```bash
npx discremy start
```

Discremy runs a preflight check before startup, connects any enabled database adapters, deploys your application commands, and logs into Discord.
