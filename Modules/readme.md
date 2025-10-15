# Modules

The framework includes several built-in modules to improve the development experience. These are disabled by default, and if you want to use them, you must enable them from the config.powerdiscord.js file and add the corresponding parameters for each one.

```js
const { GatewayIntentBits } = require("discord.js")

module.exports = {
    bot: {
        token: "",
        clientId: "",
        clientSecret: "",
    },
    intents: [
        GatewayIntentBits.Guilds,
        GatewayIntentBits.GuildMessageReactions,
        GatewayIntentBits.GuildVoiceStates,
        GatewayIntentBits.GuildMessages,
        GatewayIntentBits.GuildMembers,
        GatewayIntentBits.DirectMessages,
        GatewayIntentBits.GuildInvites,
        GatewayIntentBits.MessageContent
    ],
    api: {
        enabled: false,
        port: 3000
    },
    modules: {
        mongodb: {
            enabled: false,
            uri: "mongodb+srv://<user>:<password>@<host>/",
            name: "powerdiscord" // Name of your database
        }
    }
}
```