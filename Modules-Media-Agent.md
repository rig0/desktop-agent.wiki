# Media Agent

## Overview
An optional module that sends media metadata via [MQTT](Modules-MQTT).

## Features
- Gets media info from user session
- Detects multiple media sources (browser, media player, etc)
- Serves Playback State, Title, Artist/Source, Album and Thumbnail
- Optional custom thumbnail override for media that doesn't provide one


## Configuration
The relevant `config.ini` section:
```ini
[modules]
media_agent = true
```

## Custom thumbnail
To add a custom thumbnail for media without one:
- Create a folder in the `data` directory named `media_agent`
- Place a png thumbnail named `media_thumb.png` inside
- The default placeholder can be found inside of `resources` folder for reference

## Preview & Example Cards
(coming soon)