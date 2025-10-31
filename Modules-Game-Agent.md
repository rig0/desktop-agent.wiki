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

You need to create a igdb.com account and fill your api credentials before enabling the game agent.

See [IGDB - Account Creation & Authentication](https://api-docs.igdb.com/#authentication)

## Preview & Example Cards
(coming soon)