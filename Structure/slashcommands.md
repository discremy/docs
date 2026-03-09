# Slash Commands

Slash command files are loaded from `src/commands/slash`.

## Command format

```js
const { ApplicationCommandOptionType } = require('discord.js');

module.exports = {
  name: 'ping',
  description: 'Check bot latency.',
  userPerms: ['SendMessages'],
  options: [
    {
      name: 'public',
      description: 'Send response in public channel',
      type: ApplicationCommandOptionType.Boolean,
      required: false
    }
  ],
  run: async (client, interaction) => {
    const isPublic = interaction.options.getBoolean('public') ?? false;
    await interaction.reply({
      content: `Pong! ${client.ws.ping}ms`,
      ephemeral: !isPublic
    });
  }
};
```

## Notes

- `name` and `description` are required.
- User and message command folders are optional.
- Commands are auto-registered on startup.
