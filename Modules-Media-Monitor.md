# Media Monitor

## Overview
An optional module that sends media metadata via [MQTT](Modules-MQTT).

## Features
- Gets media info from user session
- Detects multiple media sources (browser, media player, etc)
- Serves Playback State, Title, Artist/Source, Album and Thumbnail
- Optional custom thumbnail override for media that doesn't provide one

## How It Works

The Media Monitor monitors active media players in your system:

**Linux**: Uses MPRIS (Media Player Remote Interfacing Specification), the standard D-Bus interface for media players. Works with browsers, Spotify, VLC, and most media applications.

**Windows**: Uses Windows Media Control APIs to detect and monitor media sessions from browsers, media players, and other applications.

The monitor polls for media changes and publishes updates to MQTT topics when playback state or metadata changes.

## Configuration
The relevant `config.ini` section:
```ini
[modules]
media_monitor = true
```

## MQTT Topics

**Data Topics:**
- `desktop/<device_id>/media/state` — Playback state (`playing`, `paused`, `idle`)
- `desktop/<device_id>/media/attrs` — JSON metadata (title, artist, album, status)
- `desktop/<device_id>/media/thumbnail` — Binary image data (album/media artwork)
- `desktop/<device_id>/availability` — Online/offline status

**Home Assistant Discovery:**
- `homeassistant/sensor/<device_id>/media_status/config` — Media status sensor
- `homeassistant/camera/<device_id>/media_thumbnail/config` — Thumbnail camera entity

The media sensor includes JSON attributes with detailed metadata, while the thumbnail is exposed as a camera entity in Home Assistant.

See [MQTT](Modules-MQTT) for more details about topic structure and discovery.

## Custom thumbnail
To add a custom thumbnail for media without one:
- Create a folder in the `data` directory named `media_monitor`
- Place a png thumbnail named `media_thumb.png` inside
- The default placeholder can be found inside of `resources` folder for reference

## Preview & Example Cards
(coming soon)