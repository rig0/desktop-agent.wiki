# API

## Overview
The REST API module provides HTTP access to Desktop Agent's system information and command execution capabilities. It offers an alternative to MQTT for external integrations and requires secure authentication for all endpoints.

## Features
- **System status endpoint**: Query real-time system metrics via GET requests
- **Command execution endpoint**: Execute whitelisted commands via POST requests
- **Bearer token authentication**: Secure API access with token-based auth
- **Security headers**: Built-in security headers (X-Content-Type-Options, X-Frame-Options, X-XSS-Protection)
- **Multiple auth methods**: Header or query parameter authentication
- **Audit logging**: All API access logged with IP addresses
- **JSON responses**: Standard JSON format for all endpoints

## Security

### Authentication

> [!IMPORTANT]
> Authentication is MANDATORY. All API requests require a valid Bearer token.

The API enforces Bearer token authentication for all endpoints. Without a valid token, requests will receive a `401 Unauthorized` response.

**Generate a secure token**:
```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

**Configure in config.ini**:
```ini
[api]
port = 5555
auth_token = your_generated_token_here
```

### Authentication Methods

**Method 1: Authorization Header (Recommended)**:
```bash
curl -H "Authorization: Bearer your_token_here" http://localhost:5555/status
```

**Method 2: Query Parameter**:
```bash
curl http://localhost:5555/status?auth_token=your_token_here
```

### Security Features

1. **Mandatory authentication**: All requests require valid Bearer token
2. **Constant-time token comparison**: Prevents timing attacks
3. **Failed attempt logging**: All unauthorized attempts logged with IP
4. **Security headers**: Protection against XSS, clickjacking, MIME sniffing
5. **Comprehensive audit trail**: All API access logged with timestamps and IP addresses

## Configuration

### Enable in config.ini
```ini
[modules]
api = true

[api]
port = 5555
auth_token = your_secure_token_here
```

### Configuration Options

- **port**: Port number for API server (default: 5555)
- **auth_token**: Bearer token for authentication (REQUIRED - API will not start without it)


## API Endpoints

### GET /status
Returns current system information including CPU, memory, disk, network, GPU, and temperature sensors.

> [!NOTE]
> All requests require authentication. Use either the Authorization header (recommended) or query parameter.

**With authentication (header - recommended)**:
```bash
curl -H "Authorization: Bearer your_token_here" http://localhost:5555/status
```

**With authentication (query param)**:
```bash
curl "http://localhost:5555/status?auth_token=your_token_here"
```

**Response**:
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

### POST /run
Executes a predefined command from commands.ini. Requires commands module to be enabled.

> [!NOTE]
> All requests require authentication. Use either the Authorization header (recommended) or query parameter.

**With authentication (header - recommended)**:
```bash
curl -X POST http://localhost:5555/run \
     -H "Authorization: Bearer your_token_here" \
     -H "Content-Type: application/json" \
     -d '{"command": "command_name"}'
```

**With authentication (query param)**:
```bash
curl -X POST "http://localhost:5555/run?auth_token=your_token_here" \
     -H "Content-Type: application/json" \
     -d '{"command": "command_name"}'
```

**Request payload**:
```json
{"command": "command_name"}
```

**Success response**:
```json
{
  "success": true,
  "output": "Command 'command_name' executed."
}
```

**Failure responses**:
```json
{
  "success": false,
  "output": "Command 'command_name' failed to start."
}
```

```json
{
  "success": false,
  "output": "Command 'command_name' not allowed."
}
```

**Authentication error** (401 Unauthorized):
```json
{
  "error": "Unauthorized",
  "message": "Valid authentication token required. Use 'Authorization: Bearer <token>' header or '?auth_token=<token>' query parameter."
}
```

## Integration Examples

### Python Requests
```python
import requests

# Configuration
API_URL = "http://localhost:5555"
AUTH_TOKEN = "your_token_here"
HEADERS = {
    "Authorization": f"Bearer {AUTH_TOKEN}",
    "Content-Type": "application/json"
}

# Get system status
response = requests.get(f"{API_URL}/status", headers=HEADERS)
status = response.json()
print(f"CPU Usage: {status['cpu_usage']}%")

# Execute command
payload = {"command": "reboot"}
response = requests.post(f"{API_URL}/run", json=payload, headers=HEADERS)
result = response.json()
print(result["output"])
```

### Home Assistant REST Platform
```yaml
# configuration.yaml
sensor:
  - platform: rest
    name: "Desktop CPU"
    resource: "http://desktop-ip:5555/status?auth_token=your_token_here"
    value_template: "{{ value_json.cpu_usage }}"
    unit_of_measurement: "%"
    scan_interval: 10

  - platform: rest
    name: "Desktop Memory"
    resource: "http://desktop-ip:5555/status?auth_token=your_token_here"
    value_template: "{{ value_json.memory_usage }}"
    unit_of_measurement: "%"
    scan_interval: 10
```

### Home Assistant RESTful Command
```yaml
# configuration.yaml
rest_command:
  desktop_reboot:
    url: "http://desktop-ip:5555/run?auth_token=your_token_here"
    method: POST
    headers:
      Content-Type: "application/json"
    payload: '{"command": "reboot"}'

  desktop_shutdown:
    url: "http://desktop-ip:5555/run?auth_token=your_token_here"
    method: POST
    headers:
      Content-Type: "application/json"
    payload: '{"command": "shutdown"}'
```

### JavaScript/Node.js
```javascript
const axios = require('axios');

const API_URL = 'http://localhost:5555';
const AUTH_TOKEN = 'your_token_here';

// Get system status
async function getStatus() {
  const response = await axios.get(`${API_URL}/status`, {
    headers: { 'Authorization': `Bearer ${AUTH_TOKEN}` }
  });
  console.log(`CPU: ${response.data.cpu_usage}%`);
}

// Execute command
async function runCommand(command) {
  const response = await axios.post(`${API_URL}/run`,
    { command: command },
    { headers: {
      'Authorization': `Bearer ${AUTH_TOKEN}`,
      'Content-Type': 'application/json'
    }}
  );
  console.log(response.data.output);
}
```

## Troubleshooting

**401 Unauthorized error**:
- Verify auth_token is correctly configured
- Check token matches between config and request
- Ensure no extra spaces in token
- Try both header and query parameter methods

**Connection refused**:
- Verify API module is enabled in config.ini
- Check API is running (check logs)
- Verify correct port number
- Check firewall settings

**Command not executing**:
- Verify commands module is enabled
- Check command is defined in commands.ini
- Review command execution logs
- Test command via MQTT first

**Empty or error response**:
- Check Content-Type header is set
- Verify JSON payload is valid
- Review API server logs
- Test with curl to isolate client issues

## Security Best Practices

1. **Generate strong, random tokens** using the provided command
2. **Use HTTPS/reverse proxy** for internet exposure
3. **Restrict API access** via firewall (allow only trusted IPs)
4. **Monitor access logs** for suspicious activity (all unauthorized attempts are logged)
5. **Rotate tokens periodically** for enhanced security
6. **Never commit tokens** to version control
7. **Store tokens securely** in config.ini with appropriate file permissions (chmod 600)

> For command configuration and security, see [Commands Module](Modules-Commands)