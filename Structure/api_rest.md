# REST API

Discremy includes a built-in Express 5 REST API server using file-based routing from `src/api` (or `src/api/routes`). The server starts automatically during `bot.connect()` when `api.enabled` is `true`.

## Route File Format (Recommended)

Export an object with `method`, optional `middlewares`, and `handler`:

```js
module.exports = {
  method: 'GET',
  handler: (req, res) => {
    return res.status(200).json({
      status: 'ok',
      botTag: req.client.user?.tag || null
    });
  }
};
```

## Legacy Comment Format (Supported)

Plain function exports with a top comment block are still supported:

```js
/*
Type: POST
*/
module.exports = (req, res) => {
  return res.status(200).json({ received: req.body });
};
```

## Accessing the Discord Client

Every request receives `req.client` (also available at `req.app.locals.client`), giving your HTTP endpoints direct access to guilds, commands, and `client.database()`.

## Routing Rules

- `index.js` maps to its folder root path (`src/api/routes/index.js` → `/`).
- Dynamic route params use bracket file names (`src/api/routes/users/[id].js` → `/users/:id`).
- Static routes are registered automatically before parameterized routes so `/users/me` is never shadowed by `/users/:id`.
- JSON request bodies are parsed automatically, `x-powered-by` is disabled, and unhandled errors return a safe JSON error response.
