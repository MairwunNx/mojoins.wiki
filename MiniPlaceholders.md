[MiniPlaceholders](https://modrinth.com/plugin/miniplaceholders) works both ways with Mo’Joins. Install it and restart the server; the log says “MiniPlaceholders found”.

## Its tags in your messages

Join and quit lines take MiniPlaceholders’ tags as they are, for the player who joined or left:

```yaml
join: "<luckperms_prefix><player> <gray>joined</gray>"
```

## Mo’Joins’ tags in other plugins

Mo’Joins adds three tags for TAB, scoreboards, and other plugins, each about the player they’re shown for:

| Tag | What it shows |
|---|---|
| `<mojoins_language>` | The language their messages come in, like `ru` |
| `<mojoins_country>` | The country of their IP address, or nothing |
| `<mojoins_silent>` | `true` while their joins go unannounced |

The tags know only players who are online.

**Next:** [Plan](Plan)
