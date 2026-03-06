# MultiworldGG — Pterodactyl / Pelican Egg

> **AI Disclaimer:** This egg was written with significant AI assistance (Claude, Anthropic).
> It is, by all reasonable definitions, **slop** — lovingly slopped together by a large language model that was *very confident* about everything it said and only *occasionally* wrong.
> The slop has been taste-tested on Pelican, de-slopped where possible, and is now served fresh. Consume at your own risk.
>
> For what it's worth: I only use AI for ultimately unimportant things like this — config files, shell scripts, utility work.
> I do not use AI for anything creative or art-related. If that distinction matters to you, now you know.

---

A Pterodactyl / Pelican egg for hosting a [MultiworldGG](https://github.com/MultiworldGG/MultiworldGG) multiworld randomizer server. Supports generating worlds from player YAML files or hosting pre-generated `.archipelago` / `.zip` files, with automatic resume support on restart.

## Features

- **Two hosting modes** — upload a pre-generated world or drop in player YAMLs and let the server generate it
- **Resume support** — resumes existing sessions when matching save data is present (commonly `.apsave` near `multidata/`)
- **Fully variable-driven startup** — all server settings are visible and editable in the panel's Startup tab
- **First-run dependency bootstrap** — installs missing Python packages automatically on first start

## FAQ: Why did you go with MultiworldGG instead of Archipelago?

Ah yes. The question. The drama. The discourse. The inevitable "why not Archipelago???" comment.

Short answer?

> I couldn't be bothered.

Long answer?

Because implementing a custom world system sounded like actual effort, and I instead chose to channel my energy into producing premium, grass-fed, free-range AI Slop™

> Fate's Note: Turns out it already has custom world support baked in when it calls init... Thought I'd have to call that manually. Shows you what I know....

## Requirements

- At least **6 GB** of allocated disk space (the repo + pip packages are hefty)
- A working internet connection during installation (for git clone + pip)

## Installation

1. Download `egg-multiworldgg.json`
2. Import it into your Pterodactyl or Pelican panel (**Admin → Nests → Import Egg**)
3. Create a server using the egg, allocate ≥ 6 GB disk, and hit **Install**
4. Wait — the first install pulls the full MultiworldGG repository and all Python dependencies. It takes a while. Go make a coffee.

> **First startup** will also take longer than usual as Python dependencies get bootstrapped into the container. Subsequent starts are fast.

## Operating Modes

The entrypoint picks a mode automatically based on what files it finds, in this priority order:

| Priority | Mode | Trigger |
|---|---|---|
| 1 | **Upload** | A `*.archipelago` or `*.zip` file exists in `multidata/` |
| 2 | **Generate** | One or more `*.yaml` files exist in `Players/` |
| 3 | **Resume** | A previously generated world exists in `output/` |
| — | **Error** | Nothing found — server exits with instructions |

### Upload Mode
Place a pre-generated `.archipelago` or `.zip` file in the `multidata/` folder via SFTP or the file manager, then start the server.

### Generate Mode
Place player YAML configuration files in the `Players/` folder. On startup the server runs `Generate.py`, produces a world, moves the result to `multidata/`, archives the YAMLs to `Players/used/`, and starts hosting. On subsequent restarts it resumes automatically.

### Save Behaviour
MultiworldGG typically writes active saves as `*.apsave` next to the loaded world data (usually in `multidata/`), even though a `/saves/` folder exists.
On restart, the server usually resumes from that `.apsave` automatically when the same world file is used.
To start fresh, remove or move the relevant `.apsave` and world files in `multidata/` (and any old files in `saves/`, if present), then drop in new content.

## Folder Structure

```
/home/container/
├── Players/          ← Drop player *.yaml files here
│   └── used/         ← YAMLs are moved here after generation
├── multidata/        ← Drop pre-generated *.archipelago files here
├── output/           ← Generated world files (archived per-run)
└── saves/            ← Optional legacy save path; active saves are commonly `.apsave` in `multidata/`
```

## Panel Variables

| Variable | Default | Description |
|---|---|---|
| `GAME_PASSWORD` | *(empty)* | Password players must enter to connect |
| `SERVER_PASSWORD` | *(empty)* | Admin password for `!admin` commands |
| `HINT_COST` | `10` | Hint cost in location-check points |
| `LOCATION_CHECK_POINTS` | `1` | Points awarded per location check |
| `RELEASE_MODE` | `auto` | When players can use `!release` (`auto` / `enabled` / `disabled` / `goal` / `auto-enabled`) |
| `COLLECT_MODE` | `auto` | When players can use `!collect` |
| `REMAINING_MODE` | `goal` | When players can use `!remaining` (`enabled` / `disabled` / `goal`) |
| `COUNTDOWN_MODE` | `auto` | Countdown behaviour (`auto` / `enabled` / `disabled`) |
| `AUTO_SHUTDOWN` | `0` | Shut down after N minutes of inactivity (`0` = never) |
| `COMPATIBILITY` | `2` | Protocol compatibility level (`0` = exact match, `1` = friendly, `2` = casual) |
| `AUTO_UPDATE_POLICY` | `safe` | Startup update behaviour (`off` / `check-only` / `safe`) |
| `UPDATE_ON_STARTUP_MAX_INTERVAL_MIN` | `30` | Minimum minutes between startup update checks (`0` = every startup) |
| `SAVE_UPDATE_POLICY` | `resume` | What to do when a save exists and an update is available (`resume` / `skip-update` / `backup-and-fresh`) |
| `STARTUP_LOG_LEVEL` | `info` | Log level passed to `MultiServer.py` (`debug` / `info` / `warning` / `error`) |
| `MWGG_BRANCH` | `main` | MultiworldGG git branch to install from |

## Updating MultiworldGG

Trigger a **Reinstall** from the server's Settings tab. The install script detects the existing `.git` directory and does a `git fetch` + `reset` instead of a fresh clone.
If reinstall runs under a different container user, the installer now auto-adds `/mnt/server` to git `safe.directory` to avoid the "detected dubious ownership" fatal.

You can also enable startup update checks with `AUTO_UPDATE_POLICY`.  
The default (`safe`) skips applying updates when an active `.multisave` is detected; because AP commonly writes `.apsave`, consider `AUTO_UPDATE_POLICY=off` while an active run is in progress.

> Your game data in `Players/`, `multidata/`, `output/`, and `saves/` is **not touched** by reinstall.

---

*This README was drafted by an AI. The AI was asked to acknowledge the slop. The AI obliged, because that is what the AI does. If anything here is wrong, that's the slop talking.*
