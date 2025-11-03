# Game Agent

## Overview
An optional module that tracks running games and sends metadata via [MQTT](Modules-MQTT).

## Features
- Gets running games
- Queries [IGDB](https://igdb.com) for game details 
- Serves status, title, cover image, artwork and game metadata

## Configuration
The relevant `config.ini` section:
```ini
[modules]
game_agent = true

; Required for game_agent
[igdb]
client_id = your_igdb_client_id
token = your_igdb_access_token
```

## IGDB API key

You need to create a igdb.com account and fill your API credentials before enabling the game agent.

See [IGDB - Account Creation & Authentication](https://api-docs.igdb.com/#authentication)

## How it works
1. The game agent polls a file named `current_game` inside `desktop-agent/data/game_agent` for a game name.
2. Requests game metadata from IGDB's servers.
3. Caches images and metadata locally for subsequent calls (30 days.)
4. Serves to Home Assistant via MQTT.

> The `current_game` file needs to be modified with just the name of the game on launch. Then cleared once the game closes.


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
- For steam proton games: Set `lutris_steam_tracker.py` as *Pre-launch Script*

> We use a different method for steam games because Lutris has limitations with detecting proton games correctly.


## Example card
![Preview-1](https://i.imgur.com/VDKl67n.png) 