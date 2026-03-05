# MultiworldGG — Pterodactyl / Pelican Egg

> **Disclaimer:** This egg was written with significant AI assistance.
> It is, by all reasonable definitions, **slop** — lovingly slopped together by a large language model that was *very confident* about everything it said and only *occasionally* wrong.
> The slop has been taste-tested on Pelican, de-slopped where possible, and is now served fresh.
> Consume at your own risk.

---

A Pterodactyl / Pelican egg for hosting a [MultiworldGG](https://github.com/MultiworldGG/MultiworldGG) multiworld randomizer server. Supports generating worlds from player YAML files or hosting pre-generated `.zip` files, with save detection and automatic recovery options on restart.

## Features

- **Two hosting modes** — upload a pre-generated world or drop in player YAMLs and let the server generate it
- **Save detection** — warns you when an existing game is found on startup with configurable recovery behaviour
- **First-run dependency bootstrap** — installs missing Python packages automatically on first start
- **Fully configurable** via panel variables — passwords, hint costs, release/collect modes, and more

## Known Bugs
 - It currently ignores the "Remaining Value" and uses default
 > Workaround: Currently not possible since I was stupid and didn't notice that it writes the host.yaml EVERY TIME it starts up. This will be fixed soon(tm)
 - Prompt Mode doesn't work and fallsback to Resume Mode.
 > Workaround: If you want to start fresh. Delete the files in ./multidata and put the new .zip in OR .yamls in Players

## FAQ: Why did you go with Multiworld.gg instead of Archipelago?

Ah yes. The question. The drama. The discourse. The inevitable “why not Archipelago???” comment.

Short answer?

> I couldn’t be bothered.

Long answer?

Because implementing a custom world system sounded like actual effort, and I instead chose to channel my energy into producing premium, grass-fed, free-range AI Slop™

> Fate's Note: Turns out it already has custom world support baked in when it calls init... Thought I'd have to call that manually. Show's you what I know....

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
| 1 | **Upload** | A `*.zip` file exists in `multidata/` |
| 2 | **Generate** | One or more `*.yaml` files exist in `Players/` |
| 3 | **Resume** | A previously generated world exists in `multidata/` |
| — | **Error** | Nothing found — server exits with instructions |

### Upload Mode
Place a pre-generated `.zip` file in the `multidata/` folder via SFTP or the file manager, then start the server.

### Generate Mode
Place player YAML configuration files in the `Players/` folder. On startup the server runs `Generate.py`, produces a world, moves the YAMLs to `Players/used/`, and starts hosting. On the next restart it resumes the generated world automatically.

## Folder Structure

```
/home/container/
├── Players/          ← Drop player *.yaml files here
│   └── used/         ← YAMLs are moved here after generation
├── multidata/        ← Drop pre-generated *.archipelago files here
├── output/           ← Generated world files land here
└── saves/            ← Save files (.multisave) live here
```

## Panel Variables

| Variable | Default | Description |
|---|---|---|
| `GAME_PASSWORD` | *(empty)* | Password players must enter to connect |
| `SERVER_PASSWORD` | *(empty)* | Admin password for `!admin` commands |
| `AUTO_RESTART_BEHAVIOR` | `resume` | What to do when a save is found on startup (see below) |
| `PROMPT_TIMEOUT` | `30` | Seconds to wait before auto-resuming in `prompt` mode |
| `HINT_COST` | `10` | Hint cost in location-check points |
| `LOCATION_CHECK_POINTS` | `1` | Points awarded per location check |
| `RELEASE_MODE` | `auto` | When players can release items (`auto` / `enabled` / `disabled` / `goal`) |
| `COLLECT_MODE` | `auto` | When players can collect items |
| `REMAINING_MODE` | `goal` | When players can see remaining items |
| `COUNTDOWN_MODE` | `auto` | Countdown behaviour |
| `AUTO_SHUTDOWN` | `0` | Shut down after N seconds of inactivity (`0` = never) |
| `COMPATIBILITY` | `2` | Protocol compatibility level |
| `MWGG_BRANCH` | `main` | MultiworldGG git branch to install from |

### `AUTO_RESTART_BEHAVIOR` Options

| Value | Behaviour |
|---|---|
| `resume` | Re-host the existing game, progress preserved *(default)* |
| `fresh` | Back up the save file and start a new game |
| `prompt` | Print a warning, wait `PROMPT_TIMEOUT` seconds, then resume |

## Updating MultiworldGG

Trigger a **Reinstall** from the server's Settings tab. The install script detects the existing `.git` directory and does a `git pull` instead of a fresh clone.

> Your game data in `Players/`, `multidata/`, `output/`, and `saves/` is **not touched** by reinstall.

---

*This README was drafted by an AI. The AI was asked to mention "AI Slop". The AI obliged, because that is what the AI does. If anything here is wrong, that's the slop talking.*
