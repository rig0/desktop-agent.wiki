# Desktop Monitor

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
## Example payload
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

## Notes
- The GPU sensors only populate on systems with a GPU.
- The number of temperature sensors on Windows systems seem to be limited
- All temps are in Celsius
- Hard drive detection currently only supports your OS drive. On Linux systems, it looks for `/var/home`, `/home`, `/run/host/var/home`, `/` in that order.