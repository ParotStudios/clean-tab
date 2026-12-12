# Clean TAB Configuration

A clean tablist setup for the **TAB** plugin, with 3 color themes.
Made by **Parot Studios**.

![Parrot theme](screenshots/parrot-full.jpg)

| Parrot | Ocean | Sunset |
|---|---|---|
| ![Parrot](screenshots/parrot-tab.png) | ![Ocean](screenshots/ocean-tab.png) | ![Sunset](screenshots/sunset-tab.png) |


This is a **config pack**, not a plugin. It is two files for TAB, and no plugin jars are included.

## Requirements

| What | Link |
|---|---|
| Paper 1.21 - 1.21.11 | https://papermc.io/downloads/paper |
| TAB 6.2.1 or newer (by NEZNAMY) | https://modrinth.com/plugin/tab-was-taken |
| LuckPerms (ranks) | https://luckperms.net/download |

**Pick the right TAB file:** on Paper 1.21 - 1.21.4 use the file with `Paper 1.20.5 - 1.21.4` in its name. On 1.21.5 - 1.21.11 use the normal one.

## Install

1. Install TAB and LuckPerms. Start the server once, then stop it.
2. Back up your old `plugins/TAB/config.yml` and `plugins/TAB/groups.yml`.
3. Copy our `config.yml` and `groups.yml` into `plugins/TAB/`.
4. Start the server.
5. Create your ranks, for example `/lp creategroup owner`, then `/lp user <name> parent set owner`.
   Rank names we support: owner, admin, mod, helper, builder, mvp, vip.

## Themes

| Theme | Colors |
|---|---|
| **parrot** (default) | green + teal, dark lines |
| **ocean** | blue + cyan |
| **sunset** | orange + pink |

To switch: open `config.yml`, search for `ACTIVE THEME`, write `parrot`, `ocean` or `sunset` after `true:`, save, then run `/tab reload`.

## Change the text and colors

Open `plugins/TAB/config.yml`, save your edit, then run `/tab reload`.

| I want to change... | Search for |
|---|---|
| Server name | `YOUR SERVER` |
| Server address | `play.yourserver.net` |
| Greeting | `Welcome` |
| Theme colors | `THEME:` (colors look like `#3DDC6E`) |
| Rank prefixes | open `groups.yml` |
| Rank order | `sorting-types` |
| Sidebar scoreboard (off by default) | `scoreboard:` and set `enabled: true` |

Only change text inside the quotes, and do not use the Tab key for spaces.

## Other plugins

The scoreboard, bossbar and below-name text are off by default, so they do not get in the way of other plugins.
If another plugin also changes the tablist or the names above heads, turn that feature off in one of the two:

- names above heads and sorting: `scoreboard-teams` in `config.yml`
- text above and below the player list: `header-footer` in `config.yml`

## Something is wrong?

- **Wrong theme shows:** check the word after `true:` under `ACTIVE THEME`, then run `/tab reload`.
- **Nothing changed:** run `/tab reload` and look for `[TAB]` messages in the console.
- **No rank prefix:** the LuckPerms group name must match `groups.yml`.

## Tested on

- Paper 1.21 and 1.21.11 with TAB 6.2.1 and LuckPerms 5.5.95
- In game: a 1.21.11 client, and a 1.21.4 client through ViaVersion
- Not tested yet: many players at once. Please report what you find in Issues.

## How it was made

We used AI tools (Claude) to help write the config and this README.
We tested it on our own server and chose the design and colors ourselves.
The screenshots are real, from the game.

## Rules

See `LICENSE.txt`. You can use and edit this on your own servers. Please do not re-upload or sell it.

Questions or bugs? Open an Issue on this page.
