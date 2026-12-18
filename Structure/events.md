# Events

Event files are loaded recursively from `src/events`.

## Event Format

```js
module.exports = {
  name: 'ready',
  once: true,
  run: async (client) => {
    client.log(`Logged in as ${client.user.tag}`);
  }
};
```

## Built-in vs. Custom `interactionCreate`

Discremy automatically registers a built-in `interactionCreate` handler to execute your slash, user, and message commands.

If you create your own `src/events/interactionCreate.js` (for example, to handle buttons, modals, or custom middleware), Discremy detects it and skips the built-in handler so events are never executed twice:

```js
module.exports = {
  name: 'interactionCreate',
  run: async (client, interaction) => {
    if (interaction.isChatInputCommand()) {
      const command = client.slashCommands.get(interaction.commandName);
      if (command) await command.run(client, interaction);
      return;
    }

    if (interaction.isButton() && interaction.customId === 'save-name') {
      const guildData = await client.database({ guildId: interaction.guildId }, 'guilds');
      guildData.ownerName = interaction.user.username;
      await guildData.save();

      await interaction.reply({ content: 'Name saved successfully.' });
    }
  }
};
```

## Notes

- Set `once: true` for one-time lifecycle events like `ready`.
- Async errors thrown inside `event.run` are automatically caught and logged via `Logger` so they do not crash the bot.
- `client.config` gives access to all values from `config.discremy.js`.
- Optional helpers like `client.database()` are available when the matching module is enabled and installed.
