# Configuration

## Data Structure
The app stores all logs, data and configs in the `data` folder

Example:
```plaintext
Agent/
└── data/
    ├── media_monitor/
    ├── game_monitor/
    ├── updater/
    ├── config.ini
    └── commands.ini
```
---

## Config.ini

The configuration file uses INI format with multiple sections for different aspects of the application.

### Complete Example:
```ini
; ================== DESKTOP AGENT CONFIG ==================
; Documentation: https://github.com/rig0/desktop-agent/wiki

; General Notes:
; - Intervals are in seconds
; - Optional modules are disabled by default
; - See documentation for detailed explanations of each option

; ==========================================================

; [device]
; name = Human-readable device name (e.g., "Gaming PC")
; interval = Publishing interval in seconds for system metrics
[device]
name = My-PC
interval = 10

; [mqtt] - REQUIRED
; broker = MQTT broker hostname or IP address
; port = MQTT broker port (typically 1883)
; username = MQTT authentication username
; password = MQTT authentication password
; max_connection_retries = Maximum connection attempts before failure (optional)
; min_reconnect_delay = Initial reconnection delay in seconds (optional)
; max_reconnect_delay = Maximum reconnection delay in seconds (optional)
; connection_timeout = Timeout for initial connection in seconds (optional)
[mqtt]
broker = homeassistant-ip-or-hostname
port = 1883
username = username
password = password
; Optional connection settings (defaults shown):
max_connection_retries = 10
min_reconnect_delay = 1
max_reconnect_delay = 60
connection_timeout = 30

; [modules] - Enable/disable optional features
; api = Enable REST API server (default: false)
; commands = Enable MQTT command execution (default: false)
; media_monitor = Enable media monitoring (default: false)
; game_monitor = Enable game monitoring (default: false)
; updates = Enable automatic update checks (default: false)
[modules]
api = false
commands = false
media_monitor = false
game_monitor = false
updates = false

; [api] - REST API configuration (if enabled)
; port = API server port (default: 5555)
; auth_token = Bearer token for API authentication
;
; Security Note: Generate a secure token using:
;   python -c "import secrets; print(secrets.token_urlsafe(32))"
;
; Usage:
;   - Header: Authorization: Bearer <token>
;   - Query param: ?auth_token=<token>
[api]
port = 5555
auth_token =

; [updates] - Update manager configuration (if enabled)
; interval = Update check interval in seconds (default: 3600)
; auto_install = Automatically install updates when available (default: false)
; channel = Update channel: stable, beta, or nightly (default: beta)
;
; Channels explained:
;   - stable: Official releases (tested and stable) - for production use
;   - beta: Pre-release candidates (mostly stable, new features) - recommended
;   - nightly: Development builds (may have bugs) - developers only
[updates]
interval = 3600
auto_install = false
channel = beta

; [igdb] - IGDB API credentials (required for game_monitor)
; client_id = IGDB API client ID
; token = IGDB API access token (not client secret!)
;
; Get credentials: https://api-docs.igdb.com/#authentication
[igdb]
client_id =
token =
```

### Section Details

#### [device] - REQUIRED
- **name**: Device name shown in Home Assistant. Use a descriptive name for your PC.
- **interval**: How often (in seconds) to publish system metrics. Default: 10 seconds.

#### [mqtt] - REQUIRED
Connection settings for your MQTT broker. The app will not run without valid MQTT configuration.

**Required settings**:
- **broker**: Hostname or IP address of your MQTT broker
- **port**: MQTT broker port (typically 1883)
- **username**: MQTT authentication username
- **password**: MQTT authentication password

**Optional connection settings** (defaults provided if omitted):
- **max_connection_retries**: Maximum connection attempts before failure (default: 10)
- **min_reconnect_delay**: Initial reconnection delay in seconds (default: 1)
- **max_reconnect_delay**: Maximum reconnection delay in seconds (default: 60)
- **connection_timeout**: Timeout for initial connection in seconds (default: 30)

#### [modules] - OPTIONAL
Enable or disable optional features. All modules are disabled by default.

- **api**: Enable REST API server for HTTP access to system data and commands
- **commands**: Enable remote command execution via MQTT or API
- **media_monitor**: Enable media playback monitoring
- **game_monitor**: Enable game monitoring with IGDB metadata
- **updates**: Enable automatic update checks and installation

#### [api] - OPTIONAL
Configuration for the REST API server (only used if `api` module is enabled).

- **port**: Port number for the API server (default: 5555)
- **auth_token**: Bearer token for API authentication (REQUIRED - API will not start without it)

> [!IMPORTANT]
> API authentication is MANDATORY. The API module requires a configured auth_token to start. All API requests must include a valid Bearer token.

Generate a secure token using:
```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Authentication methods:
- Header: `Authorization: Bearer <token>`
- Query parameter: `?auth_token=<token>`

#### [updates] - OPTIONAL
Configuration for the automatic update system (only used if `updates` module is enabled).

- **interval**: How often to check for updates in seconds (default: 3600 - 1 hour)
- **auto_install**: Automatically install updates when detected (default: false)
- **channel**: Update channel to subscribe to (default: beta)

**Update Channels**:
- **stable**: Official releases (tested and stable) - for production use
- **beta**: Pre-release candidates (mostly stable, new features) - recommended for most users
- **nightly**: Development builds (may have bugs) - for developers only

#### [igdb] - REQUIRED FOR GAME MONITOR
IGDB API credentials for game metadata. Only required if `game_monitor` module is enabled.

- **client_id**: Your IGDB API client ID
- **token**: Your IGDB API access token (NOT the client secret!)

To get IGDB credentials:
1. Create account at [IGDB.com](https://www.igdb.com/)
2. Follow [IGDB Authentication Guide](https://api-docs.igdb.com/#authentication)
3. Fill in your credentials in the config

### First Run - Interactive Configuration Wizard

**Desktop Agent now includes an interactive configuration wizard that runs automatically on first launch.**

When you run Desktop Agent for the first time (`python main.py`), it will:

1. **Detect missing configuration** and launch the interactive wizard
2. **Prompt for required settings**:
   - Device name (defaults to your hostname)
   - MQTT broker hostname/IP
   - MQTT port (default: 1883)
   - MQTT username and password
3. **Ask about optional modules**:
   - REST API (with auto-generated secure token)
   - Remote commands
   - Media monitoring
   - Game monitoring (with IGDB credentials prompt)
   - Automatic updates
4. **Auto-generate security tokens** if you enable the REST API
5. **Create `data/config.ini`** with your settings
6. **Continue running** Desktop Agent immediately

**Manual Configuration (Optional)**:
You can skip the wizard by pre-creating `data/config.ini` before first run. Use the example below as a template, or copy from `resources/config_example.ini` if available.

**Non-Interactive Environments**:
For automation or CI/CD, set the `DA_NON_INTERACTIVE` environment variable. Desktop Agent will use environment variables or defaults instead of prompting:
- `DA_MQTT_BROKER`, `DA_MQTT_PORT`, `DA_MQTT_USER`, `DA_MQTT_PASS`
- `DA_DEVICE_NAME` 

---

## Commands.ini

The commands configuration file defines whitelisted commands that can be executed remotely via MQTT or REST API. This whitelist approach ensures security by explicitly defining allowed commands.

### Configuration Format
```ini
[command_name]
cmd = <command>                    ; The command to execute (required)
platforms = <list>                 ; Comma-separated: linux, win (optional)
wait = <bool>                      ; Wait for completion and capture output (default: false)
shell_features = <bool>            ; Allow shell features like pipes, redirects (default: false)
```

### Security Levels

**1. Simple Commands (Secure - No Shell)**

Use for basic commands that don't need shell features. These are executed securely without shell interpretation.
```ini
[firefox]
cmd = firefox
platforms = linux
wait = false
```

**2. Commands with Shell Features (Requires Explicit Opt-in)**

Required for pipes (`|`), redirects (`>`, `<`), command chains (`&&`, `;`), environment variables, or command substitution.

**SECURITY WARNING**: Only use `shell_features = true` for trusted commands from safe sources.

```ini
[check_python]
cmd = ps aux | grep python
platforms = linux
wait = true
shell_features = true
```

### Built-in Commands
The following commands are built-in and work on both Windows and Linux:

```ini
[reboot]
cmd = reboot
platforms = linux, win

[shutdown]
cmd = shutdown
platforms = linux, win
```

### Configuration Options

- **command_name**: Unique identifier (alphanumeric, underscore, dash only)
- **cmd**: The command to execute (required)
- **platforms**: Target platforms (linux, win, or both as comma-separated list)
- **wait**:
  - `false` (default): Launch and detach - ideal for GUI applications
  - `true`: Wait for completion and return output - ideal for scripts
- **shell_features**:
  - `false` (default): Execute without shell - secure for simple commands
  - `true`: Execute with shell features - required for pipes, redirects, etc.

### Example Commands

```ini
; Simple GUI Application (Secure)
[firefox]
cmd = firefox
platforms = linux
wait = false

; GUI App with Arguments (Secure)
[firefox_google]
cmd = firefox https://google.com
platforms = linux
wait = false

; Windows Application (Secure)
[notepad]
cmd = notepad.exe
platforms = win
wait = false

; Simple Script with Output (Secure)
[check_uptime]
cmd = uptime
platforms = linux
wait = true

; Command with Pipes (Requires shell_features)
[check_python]
cmd = ps aux | grep python
platforms = linux
wait = true
shell_features = true

; Command with Redirect (Requires shell_features)
[list_to_file]
cmd = ls -la > /tmp/filelist.txt
platforms = linux
wait = true
shell_features = true
```

### Security Best Practices

1. Use simple commands without `shell_features` whenever possible
2. Only enable `shell_features` for trusted commands
3. Validate command sources before adding to commands.ini
4. Use platform targeting to prevent cross-platform errors
5. Review audit logs regularly (all command executions are logged)

> For more details, usage examples, and integration guides, see [Commands Module](Modules-Commands)