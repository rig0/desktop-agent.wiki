# Frequently Asked Questions

## General

### Do I need Home Assistant to use Desktop Agent?

While Desktop Agent is designed for Home Assistant integration, you don't strictly need it. You can use any MQTT broker and consume the data with any MQTT client. However, Home Assistant's MQTT discovery makes setup significantly easier.

### What's the performance impact?

Desktop Agent is lightweight with minimal resource usage:
- **Memory**: 50-100 MB (varies with enabled modules)
- **CPU**: <1% average with brief spikes during metric collection
- **Network**: Minimal MQTT messages, occasional API calls for updates/metadata
- **Disk**: <50 MB for application and cache

### Can I monitor multiple PCs?

Yes! Install Desktop Agent on each computer you want to monitor. Configure each with a unique device name in `config.ini`. Each device will appear separately in Home Assistant.

### Which platforms are supported?

- **Linux**: Fully supported (Debian, Ubuntu, Mint, Fedora, Fedora immutable variants)
- **Windows**: Fully supported (Windows 10/11)

Note: Some features like media monitoring use platform-specific APIs (MPRIS on Linux, Windows Media Control on Windows).

## Installation & Setup

### How do I change the update interval?

Edit the `interval` setting in the `[device]` section of `config.ini`:
```ini
[device]
name = My-PC
interval = 10  # seconds
```

Lower values = more frequent updates = higher resource usage.

### Where are the configuration files located?

All data is stored in the `data/` directory within your Desktop Agent installation:
- `data/config.ini` - Main configuration
- `data/commands.ini` - Command definitions
- `data/game_monitor/` - Game data and cache
- `data/media_monitor/` - Media thumbnails
- Log files

### Can I run Desktop Agent in a container?

Yes, Desktop Agent works in containers. Linux users can use:
- Toolbox containers (installer supports this)
- Docker containers (manual setup required)
- Podman containers (manual setup required)

Note: Media monitoring may require additional setup to access user session.

## Features & Modules

### Which modules should I enable?

Start with the default System Monitor and MQTT modules. Enable optional modules based on your needs:
- **Media Monitor**: If you want media playback tracking
- **Game Monitor**: If you want game monitoring (requires IGDB API key)
- **Commands**: If you need remote command execution
- **API**: If you want REST API access
- **Updates**: If you want automatic updates

### How does game detection work?

Game detection requires helper scripts that write the game name to a file (`data/game_monitor/current_game`). Desktop Agent monitors this file and fetches metadata from IGDB when a game is detected.

Currently, helper scripts are provided for Lutris on Linux. See [Game Monitor](Modules-Game-Monitor) for setup instructions.

### Can I add custom commands?

Yes! Add commands to `data/commands.ini`. Each command must be explicitly defined before it can be executed. See [Commands Module](Modules-Commands) for configuration details and security considerations.

### How do I enable automatic updates?

Configure the updates module in `config.ini`:
```ini
[modules]
updates = true

[updates]
interval = 3600
auto_install = true  # or false for manual updates
channel = beta  # stable, beta, or nightly
```

See [Updates Module](Modules-Updates) for details.

## Configuration

### Do I need to configure an API token?

Yes, API authentication is **MANDATORY**. The API module will not start without a configured `auth_token` in config.ini. All API requests require a valid Bearer token for authentication.

Generate a secure token:
```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

Add to `config.ini`:
```ini
[api]
port = 5555
auth_token = your_generated_token
```

### What update channel should I use?

- **stable**: Production environments requiring maximum stability
- **beta**: Recommended for most users - good balance of stability and features
- **nightly**: Developers and testers only - may have bugs

See [Updates Module](Modules-Updates) for channel details.

### Can I disable certain sensors?

Currently, all available sensors are published when the System Monitor is enabled. Future versions may add sensor-level configuration.

## Troubleshooting

### Desktop Agent isn't showing up in Home Assistant

**Check these common issues**:

1. Verify MQTT broker is running and accessible
2. Check MQTT credentials in `config.ini`
3. Confirm MQTT discovery is enabled in Home Assistant
4. Review Desktop Agent logs in `data/` directory
5. Check firewall isn't blocking MQTT port (usually 1883)
6. Verify device name is unique (no conflicts with other devices)

### Commands aren't executing

**Troubleshooting steps**:

1. Verify commands module is enabled in `config.ini`
2. Check command is defined in `data/commands.ini`
3. Review logs for error messages
4. Test command manually in terminal
5. Check platform compatibility (`platforms =` setting)
6. Verify required permissions (some commands need sudo/admin)

See [Commands Module](Modules-Commands) troubleshooting section.

### Game detection isn't working

**Common causes**:

1. IGDB credentials invalid or missing
2. Helper scripts not configured in Lutris
3. `current_game` file not being updated
4. IGDB API rate limiting (wait and retry)
5. Network connectivity issues

See [Game Monitor](Modules-Game-Monitor) for helper script setup.

### High CPU or memory usage

**Possible causes**:

1. Update interval set too low (increase `interval` in config.ini)
2. Too many modules enabled
3. Media/game monitoring scanning frequently
4. Check logs for errors causing repeated operations

### Update checks failing

**Troubleshooting steps**:

1. Verify network connectivity
2. Check GitHub is accessible from your network
3. Review logs for specific error messages
4. Try different update channel
5. Temporarily disable and re-enable updates module

## Home Assistant Integration

### How do I create automations with Desktop Agent?

Desktop Agent entities appear in Home Assistant like any other device. Use them in automations:

```yaml
automation:
  - alias: "Alert on high CPU"
    trigger:
      - platform: numeric_state
        entity_id: sensor.my_pc_cpu_usage
        above: 90
        for:
          minutes: 5
    action:
      - service: notify.mobile_app
        data:
          message: "CPU usage is high on My-PC"
```


### How do I customize the dashboard?

The screenshots in the documentation use various Home Assistant cards. You can create custom dashboards using:
- apexcharts-card for graphs
- mushroom cards for modern UI
- mini-graph-card for compact graphs
- Standard Home Assistant cards

Explore Home Assistant's dashboard editor and card options.

## Security

### Is it safe to expose the API to the internet?

Only with proper security measures:
1. **Always** enable authentication
2. Use a reverse proxy with HTTPS
3. Implement rate limiting
4. Restrict access with firewall rules
5. Use VPN when possible instead

See [Security](Security) for detailed guidance.

### How secure is command execution?

Desktop Agent uses multiple security layers:
- Command whitelisting (only predefined commands)
- Input validation
- Shell disabled by default
- Audit logging
- Platform targeting

However, security depends on your command configuration. Only add trusted commands. See [Security](Security) and [Commands](Modules-Commands).

### Should I run Desktop Agent as root/administrator?

**No, unless absolutely necessary**. Run as a regular user account. If specific commands require elevated privileges, grant them individually using sudo or Task Scheduler.

## Development

### How can I contribute?

Contributions are welcome! Areas for contribution:
- Bug fixes and improvements
- Documentation enhancements
- New features or modules
- Platform support improvements
- Testing and bug reports

> [!NOTE]
> To Do: Contributions guidelines.

### Can I add custom collectors or monitors?

Yes! Desktop Agent's modular architecture supports extensions. See [Architecture](Architecture) for details on:
- Adding new collectors (data gathering)
- Adding new monitors (publishing logic)
- Adding new features

### Where can I report bugs or request features?

File issues on the GitHub repository. Include:
- Desktop Agent version
- Operating system and version
- Configuration (redact sensitive data)
- Log output showing the issue
- Steps to reproduce

## Still Need Help?

- **Check the logs**: Detailed information in `data/` directory
- **Review module docs**: Each module has specific troubleshooting
- **Search issues**: Someone may have encountered the same problem
- **Create an issue**: Provide detailed information for best support
