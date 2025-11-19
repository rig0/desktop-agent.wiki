# Game Monitor

## Overview
An optional module that tracks running games and sends metadata via [MQTT](Modules-MQTT).

## Features
- Detects running games via helper scripts
- Queries IGDB (Internet Game Database) for game details
- Serves status, title, cover image, artwork and game metadata

## Configuration
The relevant `config.ini` section:
```ini
[modules]
game_monitor = true

; Required for game_monitor
[igdb]
client_id = your_igdb_client_id
token = your_igdb_access_token
```

## IGDB API Key

You need to create an IGDB.com account and fill your API credentials before enabling the game monitor.

See [IGDB - Account Creation & Authentication](https://api-docs.igdb.com/#authentication)

## How it works
1. The game monitor polls a file named `current_game` inside `desktop-agent/data/game_monitor` for a game name.
2. Requests game metadata from IGDB's servers.
3. Caches images and metadata locally for subsequent calls (30 days.)
4. Serves to Home Assistant via MQTT.

> [!IMPORTANT]
> The `current_game` file needs to be updated with the game name on launch and cleared when the game closes. This requires helper scripts - see below for Lutris integration.

## MQTT Topics

**Data Topics:**
- `desktop/<device_id>/game/state` — Game session state (`playing`, `idle`)
- `desktop/<device_id>/game/attrs` — JSON metadata (name, summary, genres, rating, release date, etc.)
- `desktop/<device_id>/game/cover` — Binary image data (game cover art)
- `desktop/<device_id>/game/artwork` — Binary image data (game artwork/screenshot)
- `desktop/<device_id>/availability` — Online/offline status

**Home Assistant Discovery:**
- `homeassistant/sensor/<device_id>/game_status/config` — Game status sensor
- `homeassistant/camera/<device_id>/game_cover/config` — Cover art camera entity
- `homeassistant/camera/<device_id>/game_artwork/config` — Artwork camera entity

The game sensor includes JSON attributes with detailed metadata from IGDB, while both cover and artwork images are exposed as separate camera entities in Home Assistant.

See [MQTT](Modules-MQTT) for more details about topic structure and discovery.

## Helper scripts
I currently provide some scripts to use with Lutris on Linux. Lutris provides a `$GAME_NAME` environment variable we use to detect the running game.

The scripts are located in `desktop-agent/helpers`

**Scripts**
```
lutris_pre.sh
lutris_post.sh
lutris_steam_tracker.py
```
**Usage**
- For emulator and native games: Set `lutris_pre.sh` as *Pre-launch Script* and `lutris_post.sh` as *Post-exit Script*
- For Steam Proton games: Set `lutris_steam_tracker.py` as *Pre-launch Script*

> [!NOTE]
> Steam Proton games use a different script because Lutris has limitations with detecting proton games correctly. The steam tracker monitors the game process to detect when it closes.


## Example card
![Preview-1](https://i.imgur.com/VDKl67n.png) 