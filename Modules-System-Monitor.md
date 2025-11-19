# System Monitor

## Overview
The core monitoring module of Desktop Agent. Collects system metrics and publishes them to Home Assistant via [MQTT](Modules-MQTT).

## Features
- Host name
- Uptime
- OS version
- CPU info & usage
- Memory info & usage
- Storage info & usage
- Network download/upload info
- GPU info & usage*
- Various temperature sensors (CPU, GPU, system, drives)*

> [!NOTE]
> Not all sensors are available on all systems. GPU metrics and temperature sensors depend on hardware and driver support.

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
## MQTT Topics

**Data Topics:**
- `desktop/<device_id>/status` — Combined JSON containing all system metrics
- `desktop/<device_id>/availability` — Online/offline status

**Home Assistant Discovery:**
- `homeassistant/sensor/<device_id>/hostname/config`
- `homeassistant/sensor/<device_id>/uptime_seconds/config`
- `homeassistant/sensor/<device_id>/cpu_usage/config`
- `homeassistant/sensor/<device_id>/memory_usage/config`
- `homeassistant/sensor/<device_id>/disk_usage/config`
- And more... (individual discovery configs for each sensor)

All sensors subscribe to the same `status` topic and use value templates to extract their specific values from the JSON payload. This ensures atomic updates where all sensor values come from the same snapshot.

See [MQTT](Modules-MQTT) for more details about topic structure and discovery.

## Example payload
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

## Notes
- The GPU sensors only populate on systems with a GPU.
- The number of temperature sensors on Windows systems seem to be limited
- All temps are in Celsius
- Hard drive detection currently only supports your OS drive. On Linux systems, it looks for `/var/home`, `/home`, `/run/host/var/home`, `/` in that order.