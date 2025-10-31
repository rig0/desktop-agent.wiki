# API 

## Overview
An optional module that sends system info and receives commands via REST API.

## Features
- Fetch system info via GET REST requests
- Run whitelisted commands via POST REST requests


## Configuration
The relevant `config.ini` section:
```ini
[api]
port = 5555
```
the default port is `5555` but you can override it in this section of the config


## Examples

### Fetch system status
GET:
```bash
curl http://localhost:5555/status
```

Response:
```json
{
    "coretemp_Core 0": 45.0,
    "coretemp_Core 1": 50.0,
    "coretemp_Core 2": 47.0,
    "coretemp_Core 3": 52.0,
    "coretemp_Core 4": 49.0,
    "coretemp_Core 5": 47.0,
    "coretemp_Core 6": 44.0,
    "coretemp_Core 7": 46.0,
    "coretemp_Package id 0": 51.0,
    "cpu_cores": 16,
    "cpu_frequency_mhz": 4800,
    "cpu_model": "Intel(R) Core(TM) i9-9900K CPU @ 3.60GHz",
    "cpu_usage": 18,
    "disk_total_gb": 173.1,
    "disk_usage": 80,
    "disk_used_gb": 138.8,
    "gpu0_load_percent": 10,
    "gpu0_memory_total_gb": 11264,
    "gpu0_memory_used_gb": 2395,
    "gpu0_name": "NVIDIA GeForce GTX 1080 Ti",
    "gpu0_temperature_c": 55,
    "hostname": "Rambo-PC",
    "jc42": 44.562,
    "memory_total_gb": 31.2,
    "memory_usage": 44,
    "memory_used_gb": 13.7,
    "network_recv_bytes": "9.83 GB",
    "network_sent_bytes": "658.96 MB",
    "nvme_Composite": 53.85,
    "os": "Linux",
    "os_release": "6.16.4-116.bazzite.fc42.x86_64",
    "os_version": "Bazzite 42",
    "uptime_seconds": 14225
}

```

### Running a command
POST:
```bash
curl -X POST http://localhost:5555/run \
     -H "Content-Type: application/json" \
     -d '{"command": "command_name"}'
```

Result:
```json
{
  "success": true,
  "output": "Command 'command_name' executed."
}
```

> Commands module must be enabled and command must be defined in `commands.ini`. See [Commands](Modules-Commands)