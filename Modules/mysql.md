# MySQL Module

Package: `@discremy/mysql`

## Install

```bash
npm i @discremy/mysql
```

## Configure

```js
module.exports = {
  modules: {
    mysql: {
      enabled: true,
      host: '127.0.0.1',
      port: 3306,
      user: 'root',
      password: '',
      database: 'discremy_db'
    }
  }
};
```

## Use in Discremy

```js
await client.connectMySQL();

const [rows] = await client.querySQL('SELECT NOW() AS now');
const [result] = await client.executeSQL(
  'INSERT INTO logs(message) VALUES (?)',
  ['hello from discremy']
);

await client.closeMySQL();
```

## Standalone usage (without Discremy)

```js
const { createStandaloneClient } = require('@discremy/mysql');

const db = createStandaloneClient({
  host: '127.0.0.1',
  user: 'root',
  database: 'discremy_db'
});

await db.connect();
const [rows] = await db.query('SELECT 1 AS ok');
await db.close();
```

