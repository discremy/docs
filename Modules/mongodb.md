# MongoDB Module

Package: `@discremy/mongodb`

## Install

```bash
npm i @discremy/mongodb
```

## Configure

```js
module.exports = {
  modules: {
    mongodb: {
      enabled: true,
      uri: 'mongodb://127.0.0.1:27017',
      name: 'discremy_db'
    }
  }
};
```

## Use in Discremy

```js
const profile = await client.database({ guildId: '1234567890' }, 'guilds');

profile.prefix = '!';
await profile.save();

await profile.reload();
await profile.delete();
```

## Notes

- `client.database(query, collection)` returns a document-like object.
- If no document exists, a new one is created from the provided query.
- The returned object includes helper methods: `save`, `reload`, `delete`.
