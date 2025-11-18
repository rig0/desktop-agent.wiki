# Updates

## Overview
The update manager provides automatic update functionality for Desktop Agent, keeping your installation current with the latest features, fixes, and improvements. It supports multiple release channels and integrates with Home Assistant for update notifications.

## Features
- **Automatic update checking** from GitHub releases
- **Multiple release channels**: stable, beta, and nightly
- **Manual or automatic installation**: Choose your update strategy
- **Safe update process**: Only overwrites app files, preserves your data and configuration
- **Home Assistant integration**: Update status published via MQTT
- **Remote update control**: Trigger updates via MQTT or Home Assistant
- **Rollback safety**: Preserves version tracking with signature validation
- **Configurable check interval**: Control how often to check for updates

## How It Works

The update manager runs as a background thread, periodically checking for new versions based on your configured channel. When an update is detected:

1. **Automatic mode** (`auto_install = true`): Update downloads and installs automatically
2. **Manual mode** (`auto_install = false`): Update status published to MQTT, you trigger installation when ready

### Update Process
1. Checks GitHub for latest version based on channel
2. Compares with currently installed version
3. If newer version available, downloads release archive
4. Extracts and verifies the update
5. Applies update by copying files (preserves data/ directory)
6. Updates VERSION file and signature tracking
7. Makes helper scripts executable (Linux)
8. Updates pip requirements
9. Publishes success/failure status via MQTT

### MQTT Integration

The update manager publishes to these topics:

- `desktop/{device_id}/update/state` - Update status (JSON)
- `desktop/{device_id}/update/install` - Trigger manual installation

**Status payload example**:
```json
{
  "installed_version": "0.10.5",
  "available_version": "0.11.0",
  "channel": "beta",
  "update_available": true,
  "last_check": "2025-11-12T10:30:00Z"
}
```

## Configuration

### Enable in config.ini
```ini
[modules]
updates = true

[updates]
interval = 3600
auto_install = false
channel = beta
```

### Configuration Options

- **interval**: Update check interval in seconds (default: 3600 - 1 hour)
- **auto_install**: Automatically install updates when detected (default: false)
- **channel**: Update channel to follow (default: beta)

### Update Channels

| Channel | Source | Description | Recommended For |
|---------|--------|-------------|-----------------|
| **stable** | GitHub Releases | Official releases (tested and stable) | Production use |
| **beta** | Git Tags | Pre-release candidates (mostly stable, new features) | Early adopters and testers |
| **nightly** | Latest Commit | Development builds (may have bugs) | Developers only |

**Channel Details**:
- **stable**: Tested and stable official releases. Updates less frequently but most reliable.
- **beta**: Pre-release versions with new features. Good balance of stability and features. Recommended for most users.
- **nightly**: Bleeding edge development. May contain bugs or incomplete features. For testing and development only.

## Usage Examples

### Automatic Updates (Hands-off)
```ini
[updates]
interval = 3600
auto_install = true
channel = beta
```
Desktop Agent automatically checks hourly and installs updates from beta channel.

### Manual Updates (You Control)
```ini
[updates]
interval = 7200
auto_install = false
channel = stable
```
Desktop Agent checks every 2 hours, publishes update status to MQTT. You trigger installation when ready.

### Trigger Update from Home Assistant

**Via Developer Tools**:
```yaml
action: mqtt.publish
data:
  topic: desktop/my-pc/update/install
  payload: ""
  qos: 1
```

**Via Automation**:
```yaml
automation:
  - alias: "Update Desktop Agent"
    trigger:
      - platform: mqtt
        topic: desktop/my-pc/update/state
    condition:
      - condition: template
        value_template: "{{ trigger.payload_json.update_available }}"
    action:
      - service: mqtt.publish
        data:
          topic: desktop/my-pc/update/install
          payload: ""
```

## What Gets Updated

**Updated** (overwritten with new versions):
- All Python source files (`*.py`)
- Module directories (`modules/`, `helpers/`)
- VERSION file
- requirements.txt files

**Preserved** (never touched):
- `data/` directory (config, logs, cache)
- `data/config.ini`
- `data/commands.ini`
- All user configuration and data

## Safety Features

1. **Signature Tracking**: Tracks installed version to prevent redundant updates
2. **Version Verification**: Compares versions before downloading
3. **Safe Extraction**: Downloads to temp directory first
4. **Atomic Updates**: Copies files in single operation
5. **Data Preservation**: Never touches user data or configuration
6. **Logging**: Full audit trail of update attempts and results

## Notes

- First run after enabling will check for updates immediately
- Update checks respect the configured interval
- Network errors during update check are logged but don't stop the app
- Failed updates don't affect current installation (safe to retry)
- Version tracking prevents re-installing same version
- On Linux, helper scripts automatically made executable after update

## Troubleshooting

**Updates not detected**:
- Check network connectivity
- Verify GitHub is accessible from your network
- Review logs for error messages
- Try manually checking: temporarily reduce interval to 60 seconds

**Update fails to install**:
- Check file permissions in installation directory
- Ensure adequate disk space
- Review logs for specific error
- Restart app and retry update

**Want to skip a version**:
- Disable updates module temporarily
- Or switch to a different channel