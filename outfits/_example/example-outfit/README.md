# example-outfit

Minimal template showing how a DressClaw community outfit is structured. Not intended to be worn in production — copy it and build on top.

## What it does

Sends a single "good morning" message to a configured Telegram chat at 09:00 every day.

## Required env vars

| Var | Description |
|-----|-------------|
| `TELEGRAM_CHAT_ID` | Target Telegram chat (negative integer for groups). |

## Install

```bash
dressclaw wear example-outfit --env TELEGRAM_CHAT_ID=-100123456789
```

## Example output

```
Morning! This is the example outfit reminding you that it works.
```

## Changelog

- `0.1.0` — initial example.

## License

MIT
