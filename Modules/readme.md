---
order: 600
---

# Modules

Discremy modules are optional and shipped as separate packages.

## Available Modules

- [`@discremy/mongodb`](/Modules/mongodb.md)
- [`@discremy/mysql`](/Modules/mysql.md)

## Install

```bash
npm i @discremy/mongodb
npm i @discremy/mysql
```

## Configure in `config.discremy.js`

```js
module.exports = {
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

## Behavior

- If a module is enabled, Discremy validates that dependency before startup.
- If dependency/config is missing, CLI preflight shows a clear actionable error.
- If module is disabled, no extra package is required.
