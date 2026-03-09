---
order: 500
---

# Project Structure

Discremy follows a predictable file-based structure.

## Recommended tree

```txt
my-bot/
  config.discremy.js
  src/
    api/
      routes/
    commands/
      slash/
      user/
      message/
    events/
```

## Sections

- [Events](/Structure/events.md)
- [Slash Commands](/Structure/slashcommands.md)
- [REST API Routes](/Structure/api_rest.md)

## Notes

- `user` and `message` command folders are optional.
- Missing optional folders are now reported as non-blocking loader notices.

