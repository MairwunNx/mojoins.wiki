## Commands

| Command | Who can use it | What it does |
|---|---|---|
| `/mojoins language` | Every player | Lists the languages by their own names: click one to switch |
| `/mojoins language <code>` | Every player | Picks a language, like `ru` or `pt_BR` |
| `/mojoins language auto` | Every player | Hands the choice back to the plugin |
| `/mojoins silent` | `mojoins.silent` | Turns silent mode on or off for you |
| `/mojoins reload` | `mojoins.admin` | Reloads `config.yml` and the language files |
| `/mojoins locale [player]` | `mojoins.admin` | Shows a player’s language, country, and game language |

`/mojoins locale` without a name shows your own. In the console, `reload` and `locale <player>` work, while `language` and `silent` need a player.

## Permissions

| Permission | Default | Gives |
|---|---|---|
| `mojoins.admin` | operators | `/mojoins reload` and `/mojoins locale` |
| `mojoins.silent` | operators | `/mojoins silent`, and silent mode itself |

`/mojoins language` needs no permission.

## Silent mode

Silent mode hides your joins and quits from everyone else: no chat lines, sounds, or particles. You get a short note when you join, so you know it’s on. You still show up in the player list.

It stays on across restarts and works only while you hold `mojoins.silent`. Take the permission away, and the player’s joins show again.

## Vanished players

A player hidden by SuperVanish, PremiumVanish, Essentials, or any plugin that marks them `vanished` joins and leaves without a line, sound, or particle. `<online>` doesn’t count them, so the number doesn’t give them away. This needs no command or permission.

**Next:** [Messages](Messages)
