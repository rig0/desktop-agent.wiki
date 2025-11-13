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
- `desktop/<device_id>/<sensor>/state` — Individual sensor values (cpu_usage, memory_usage, disk_usage, etc.)
- `desktop/<device_id>/availability` — Connection status (`online` / `offline`)

The Desktop Monitor publishes system data to both the combined `status` topic and individual sensor state topics for maximum compatibility.

**Commands** (if commands module enabled):
- `desktop/<device_id>/run` — Command execution input
- `desktop/<device_id>/run_result` — Command execution result

**Media Monitoring** (if media agent enabled):
- `desktop/<device_id>/media/state` — Playback state
- `desktop/<device_id>/media/attrs` — Media metadata (JSON)
- `desktop/<device_id>/media/thumbnail` — Album/media artwork (binary)

**Game Monitoring** (if game agent enabled):
- `desktop/<device_id>/game/state` — Game session state
- `desktop/<device_id>/game/attrs` — Game metadata (JSON)
- `desktop/<device_id>/game/cover` — Game cover image (binary)
- `desktop/<device_id>/game/artwork` — Game artwork (binary)

**Updates** (if updates module enabled):
- `desktop/<device_id>/update/state` — Update status (JSON)
- `desktop/<device_id>/update/install` — Trigger manual update

## Examples

### Typical system info message 
Topic: `desktop/<device_id>/status`
```json
{
  "hostname": "My-PC",
  "uptime_seconds": 13104,
  "os": "Linux",
  "os_release": "6.16.4-116.bazzite.fc42.x86_64",
  "os_version": "Bazzite 42",
  "cpu_model": "Intel(R) Core(TM) i9-9900K CPU @ 3.60GHz",
  "cpu_usage": 17,
  "cpu_cores": 16,
  "cpu_frequency_mhz": 1600,
  "memory_usage": 41,
  "memory_total_gb": 31.2,
  "memory_used_gb": 12.7,
  "disk_usage": 80,
  "disk_total_gb": 173.1,
  "disk_used_gb": 138.7,
  "network_sent_bytes": "652.85 MB",
  "network_recv_bytes": "9.64 GB",
  "gpu0_name": "NVIDIA GeForce GTX 1080 Ti",
  "gpu0_load_percent": 9,
  "gpu0_memory_total_gb": 11264,
  "gpu0_memory_used_gb": 2287,
  "gpu0_temperature_c": 54,
  "nvme_Composite": 53.85,
  "coretemp_Package id 0": 44,
  "coretemp_Core 0": 42,
  "coretemp_Core 1": 40,
  "coretemp_Core 2": 42,
  "coretemp_Core 3": 41,
  "coretemp_Core 4": 39,
  "coretemp_Core 5": 39,
  "coretemp_Core 6": 44,
  "coretemp_Core 7": 40
}

```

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