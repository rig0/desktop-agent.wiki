# MQTT 

## Overview
A core component of the app. Sends system info and receives commands from Home Assistant.

## Features
- Publish info provided by the various modules to Home Assistant's MQTT broker
- Receive `run` commands and execute whitelisted commands
- Adjustable publishing interval

## Configuration
The relevant `config.ini` section:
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
```

## How It Works

If you have MQTT discovery enabled in Home Assistant, the **Desktop Agent** and its sensors appear automatically.
Otherwise, you can manually configure MQTT sensors pointing to topics under:

`desktop/<device_name>/`

### MQTT Topics Reference

**System Monitoring**:
- `desktop/<device_id>/status` — Combined JSON with all system metrics
- `desktop/<device_id>/availability` — Connection status (`online` / `offline`)

All system sensors extract their values from the combined JSON status message using Home Assistant's MQTT discovery with value templates.

**Commands** (if commands module enabled):
- `desktop/<device_id>/run` — Command execution input
- `desktop/<device_id>/run_result` — Command execution result

**Media Monitoring** (if media monitor enabled):
- `desktop/<device_id>/media/state` — Playback state
- `desktop/<device_id>/media/attrs` — Media metadata (JSON)
- `desktop/<device_id>/media/thumbnail` — Album/media artwork (binary)

**Game Monitoring** (if game monitor enabled):
- `desktop/<device_id>/game/state` — Game session state
- `desktop/<device_id>/game/attrs` — Game metadata (JSON)
- `desktop/<device_id>/game/cover` — Game cover image (binary)
- `desktop/<device_id>/game/artwork` — Game artwork (binary)

**Updates** (if updates module enabled):
- `desktop/<device_id>/update/state` — Update status (JSON)
- `desktop/<device_id>/update/install` — Trigger manual update

### Home Assistant MQTT Discovery Topics

Desktop Agent uses Home Assistant's MQTT discovery protocol to automatically create entities. Discovery topics follow the pattern:

`homeassistant/<component>/<device_id>/<entity_id>/config`

**System Sensors**:
- `homeassistant/sensor/<device_id>/hostname/config`
- `homeassistant/sensor/<device_id>/cpu_usage/config`
- `homeassistant/sensor/<device_id>/memory_usage/config`
- `homeassistant/sensor/<device_id>/disk_usage/config`
- And more... (all system sensors)

**Media Monitor**:
- `homeassistant/sensor/<device_id>/media_status/config`
- `homeassistant/camera/<device_id>/media_thumbnail/config`

**Game Monitor**:
- `homeassistant/sensor/<device_id>/game_status/config`
- `homeassistant/camera/<device_id>/game_cover/config`
- `homeassistant/camera/<device_id>/game_artwork/config`

All sensors are automatically grouped under a single device in Home Assistant based on the `device_id`.

## Examples

### Typical system info message 
Topic: `desktop/<device_id>/status`
```json
{
  "hostname": "My-PC",
  "uptime_seconds": 39727,
  "os": "Linux",
  "os_version": "Bazzite",
  "cpu_model": "Intel(R) Core(TM) i9-9900K CPU @ 3.60GHz",
  "cpu_usage": 15,
  "cpu_cores": 16,
  "cpu_frequency_mhz": 4551,
  "cpu_temperature_c": 69,
  "memory_usage": 44,
  "memory_total_gb": 31.2,
  "memory_used_gb": 11.3,
  "disk_usage": 93,
  "disk_total_gb": 173.1,
  "disk_used_gb": 160.7,
  "network_sent_bytes": "22.0 GB",
  "network_recv_bytes": "7.4 GB",
  "gpu0_name": "NVIDIA GeForce GTX 1080 Ti",
  "gpu0_load_percent": 8,
  "gpu0_temperature_c": 54,
  "gpu0_memory_used_gb": 1487,
  "gpu0_memory_total_gb": 11264
}
```

### Example discovery payload

Topic: `homeassistant/sensor/<device_id>/cpu_usage/config`
```json
{
  "name": "CPU Usage",
  "state_topic": "desktop/<device_id>/status",
  "value_template": "{{ value_json.cpu_usage }}",
  "unit_of_measurement": "%",
  "unique_id": "<device_id>_cpu_usage",
  "object_id": "<device_id>_cpu_usage",
  "device": {
    "identifiers": ["<device_id>"],
    "name": "My PC",
    "manufacturer": "Desktop Agent",
    "model": "System Monitor"
  },
  "availability_topic": "desktop/<device_id>/availability",
  "icon": "mdi:chip",
  "entity_category": "diagnostic",
  "state_class": "measurement"
}
```

All system sensors use the same `state_topic` (`desktop/<device_id>/status`) and extract their specific value using a `value_template` like `{{ value_json.cpu_usage }}`. This means all sensor values update atomically from a single JSON message.

### Running a command
Publish a message to: `desktop/my-pc/run`

With the payload set to:
```json
{"command": "command_name"}
```

Response is published here: `desktop/my-pc/run_result`

Result:
```json
{
  "success": true,
  "output": "Command 'command_name' executed."
}
```

### Home Assistant Example

Test with developer tools `Developer Tools > Actions > mqtt.publish`

```yaml
action: mqtt.publish
data:
  topic: desktop/my-pc/run
  payload: "{\"command\": \"command_name\"}"
  qos: 1
```

> Commands module must be enabled and command must be defined in `commands.ini`. See [Commands](Modules-Commands)