# Slash & Context Commands

Command files are loaded recursively from `src/commands/slash`, `src/commands/user`, and `src/commands/message`. Nested subfolders (such as `src/commands/slash/admin/ban.js`) are supported automatically.

## Slash Command Format

```js
const { ApplicationCommandOptionType, MessageFlags } = require('discord.js');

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
      flags: isPublic ? undefined : MessageFlags.Ephemeral
    });
  }
};
```

## Permissions & Built-in Execution

- `userPerms` (or `defaultMemberPermissions`) is automatically mapped to Discord's `default_member_permissions` when commands are deployed.
- If you do not define a custom `src/events/interactionCreate.js`, Discremy registers a built-in interaction dispatcher that:
  - Routes `ChatInput`, `User`, and `Message` commands to their matching `run(client, interaction)` handler.
  - Enforces `userPerms` in guild interactions at runtime.
  - Catches command errors and replies safely with an ephemeral error message.

## Supported Options

- `name` and `run` are required for every command (`description` is used by slash commands).
- `dmPermission`, `nsfw`, `contexts`, and `integrationTypes` are forwarded to Discord when specified.
- Set `bot.guildId` in `config.discremy.js` during development to deploy commands instantly to a test server instead of waiting for global propagation.
