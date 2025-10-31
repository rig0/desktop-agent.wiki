# Configuration

## Data Structure
The app stores all logs, data and configs in the `data` folder

Example:
```plaintext
Agent/
└── data/
    ├── media_agent/
    ├── game_agent/
    ├── updater/
    ├── config.ini
    └── commands.ini
```
---

## Config.ini

Example:
```ini
; Set device name for home assistant and how often it sends information (seconds)
[device]
name = My-PC
interval = 10

; Required!
[mqtt]
broker = homeassistant-ip-or-hostname
port = 1883
username = username
password = password

; Optional
[modules]
api = false
commands = false
media_agent = false
game_agent = false
updates = false

; Module Options
[api]
port = 5555

; Channels: stable, beta, nightly(recommended for devs only)
[updates]
interval = 3600
channel = stable

; Required for game_agent
[igdb]
client_id = your_igdb_client_id
token = your_igdb_access_token
```
### Notes
- Device name should be your PC name. This will be set as the device name in Home Assistant.
- MQTT details are **required**. App will not run without valid details.
- Optional modules are disabled by default.
- All intervals are in seconds.
- If you wish to enable the game_agent, you need to create a igdb.com account and fill your api credentials beforehand. See [IGDB Authentication](https://api-docs.igdb.com/#authentication) 

---

## Commands.ini
### Default
```ini
[reboot]
cmd = reboot
platforms = linux, win

[shutdown]
cmd = shutdown
platforms = linux, win
```
- The `reboot` and `shutdown` commands are built-in commands that work on both windows and linux systems.

### Adding a command:
```ini
[command_name]
cmd = Command to run
platform = Which os it is intended for
wait = If the command should wait for a response, default: false.
```
- Define unique command name inside the brackets []
- Leave `wait` as `false` (or undefined) for gui apps. Set to `true` for scripts that return values.


> For more details and examples, see [Commands](Modules-Commands#configuration)