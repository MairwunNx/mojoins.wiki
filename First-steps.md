On its first start Mo’Joins creates its folder, `plugins/MoJoins/`:

- `config.yml`: the settings, see [Configuration](Configuration).
- `lang/`: one file per language with every message: `en.yml`, `ru.yml`, `es.yml`, `pt.yml`, `de.yml`.
- `geoip/`: the country database, downloaded in the background.

## See it work

1. Join the server. Your join line greets you in your language, with a sound and a ring of particles.
2. On your very first join you get a personal welcome instead, and everyone else gets a “say hi” line.

## Change a line

1. Open `plugins/MoJoins/lang/en.yml`.
2. Change the `join` line:

   ```yaml
   join: "<green>+</green> <white><player></white> <gray>joined, <online> online</gray>"
   ```

3. Run `/mojoins reload` in the console or in the game.

The next join reads “+ Steve joined, 4 online”. Players who read another language still see the old line: change it in their file too, like `lang/ru.yml`.

Messages use [MiniMessage](https://docs.advntr.dev/minimessage/format): colors, gradients, clickable links. [Messages](Messages) lists every key and placeholder.

**Next:** [How a player gets their language](How-a-player-gets-their-language)
