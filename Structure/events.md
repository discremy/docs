# Events

Event files are loaded automatically from `src/events`.

## Event format

```js
module.exports = {
  name: 'interactionCreate',
  run: async (client, interaction) => {
    // Optional MongoDB usage
    const guildData = await client.database({ guildId: interaction.guildId }, 'guilds');

    if (interaction.isButton() && interaction.customId === 'save-name') {
      guildData.ownerName = interaction.user.username;
      await guildData.save();

      await interaction.reply({ content: 'Name saved successfully.' });
    }
  }
};
```

## Notes

- `client.config` gives access to all values from `config.discremy.js`.
- Optional helpers like `client.database()` are available when module is enabled and installed.
- Keep event files focused: validate input, call services, respond.
