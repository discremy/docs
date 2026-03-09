---
order: 400
---

# Troubleshooting

## Bot does not start

- Verify `config.discremy.js` exists in the project root.
- Run startup from the same project directory where config exists.
- Check CLI preflight output for exact failing check.

## Missing optional dependency

If you enabled a module and see a dependency error, install the matching package:

```bash
npm i @discremy/mongodb
npm i @discremy/mysql
```

## MongoDB enabled but connection fails

- Confirm `modules.mongodb.uri` and `modules.mongodb.name`.
- Confirm MongoDB is reachable from your machine.
- Check credentials and network allowlist.

## MySQL enabled but connection fails

- Confirm `modules.mysql.host`, `modules.mysql.user`, and `modules.mysql.database`.
- Verify `port`, `password`, and server access.
- Test with a direct MySQL client to isolate app vs infrastructure issues.

## Loader notices about missing folders

Messages like optional command folders not found are informational and safe.
Create the folders only if your bot uses those command types.
