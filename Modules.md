# Modules Overview

This app is composed of modules that expand the features of the app.

The `System Monitor` and `MQTT` modules are enabled by default and can't be disabled as they are the core function of the app.

All other modules are disabled by default and can be toggled on install or by modifying the `config.ini`

| Module | Description | Default |
|---------|--------------|----------|
| [System Monitor](Modules-System-Monitor) | Collects system information, temperature sensors, and hardware metrics | True |
| [MQTT](Modules-MQTT) | Handles communication with MQTT brokers and Home Assistant | True |
| [API](Modules-API) | Provides REST endpoints for data access and command control | False |
| [Commands](Modules-Commands) | Run predefined commands and scripts | False |
| [Media Monitor](Modules-Media-Monitor) | Manages media metadata and thumbnails | False |
| [Game Monitor](Modules-Game-Monitor) | Tracks running games and fetches IGDB data | False |
| [Updates](Modules-Updates) | Subscribe to different update channels | False |

