# Updates


## Overview
An optional module that fetches the latest update.

> Recommended to leave disabled until 1.0. Currently only works as an auto updater. Adding functionality to alert user of available update via Home Assistant for a less intrusive method of updating.


## Features
- Fetches the latest version and automatically updates the app
- Subscribes to stable(release), beta(tags) or nightly(latest main.zip)
- Adjustable update interval
- Only overwrites app files. Leaves your data untouched.


## Configuration
The relevant `config.ini` section:
```ini
[modules]
updates = true

; Channels: stable, beta, nightly(recommended for devs only)
[updates]
interval = 3600
channel = stable
```

## Notes
- Intervals are in seconds
- Defaults to hourly updates