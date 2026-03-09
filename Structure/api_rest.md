# API REST

The REST API service is started after the bot receives the ready event.

## Route file example

```js
/*
Type: GET
*/
module.exports = (req, res) => {
  return res.status(200).json({ status: 'ok' });
};
```

## HTTP Method declaration

- Add `Type: GET`, `Type: POST`, etc. in the top comment block.
- If method is not declared, route defaults to `GET`.

## Notes

- Dynamic route params use file names like `[id].js`.
- `index.js` maps to its folder root path.
- API server starts when `api.enabled` is `true` in config.

!!!
It is important that you keep the comment above where the type of request that route accepts is indicated. If you do not want to filter the type of requests, you can set `Type: ALL`
!!!