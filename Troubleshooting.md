# Troubleshooting Guide

This guide helps you diagnose and resolve common issues with Desktop Agent.

## General Troubleshooting Steps

Before diving into specific issues, try these general steps:

1. **Check the logs**: Desktop Agent logs to the `data/` directory - review for errors
2. **Verify configuration**: Ensure `data/config.ini` has correct settings
3. **Test connectivity**: Verify network access to MQTT broker
4. **Check module status**: Confirm required modules are enabled
5. **Review recent changes**: Did the issue start after a configuration change?

## Connection Issues

### Desktop Agent Won't Connect to MQTT Broker

**Symptoms**:
- Device doesn't appear in Home Assistant
- Connection errors in logs
- "Connection refused" or timeout messages

**Solutions**:

1. **Verify MQTT broker is running**
   ```bash
   # Check if broker is accessible
   ping your-broker-hostname

   # Test MQTT port
   telnet your-broker-hostname 1883
   ```

2. **Check credentials in config.ini**
   ```ini
   [mqtt]
   broker = correct-hostname-or-ip
   port = 1883
   username = correct-username
   password = correct-password
   ```

3. **Verify firewall rules**
   - Ensure port 1883 is open
   - Check both local and broker-side firewalls
   - Try disabling firewall temporarily to test

4. **Review connection logs**
   - Look for specific error messages
   - Check for authentication failures
   - Note any timeout patterns

5. **Test with MQTT client**
   ```bash
   # Install mosquitto-clients (Linux)
   sudo apt install mosquitto-clients  # Debian/Ubuntu
   sudo dnf install mosquitto          # Fedora

   # Test connection
   mosquitto_sub -h your-broker -p 1883 -u username -P password -t test/#
   ```

### Connection Drops Frequently

**Symptoms**:
- Intermittent "offline" status
- Connection lost messages in logs
- Data gaps in Home Assistant

**Solutions**:

1. **Check network stability**
   - Test network connection reliability
   - Monitor for packet loss
   - Check WiFi signal strength if applicable

2. **Adjust connection settings** in `config.ini`:
   ```ini
   [mqtt]
   max_reconnect_delay = 60
   connection_timeout = 30
   ```

3. **Review broker logs**
   - Check for broker-side issues
   - Look for resource constraints
   - Verify broker configuration

4. **Monitor system resources**
   - Ensure Desktop Agent isn't being killed
   - Check for memory/CPU constraints
   - Review system logs for crashes

## Module-Specific Issues

### System Monitor Not Publishing Data

**Symptoms**:
- No sensor updates in Home Assistant
- `status` topic has no data
- Sensors show "unavailable"

**Solutions**:

1. **Verify MQTT connection** (see Connection Issues above)

2. **Check interval setting**
   ```ini
   [device]
   interval = 10  # Must be > 0
   ```

3. **Review sensor availability**
   - Some sensors require specific hardware
   - GPU metrics need GPU drivers
   - Temperature sensors vary by platform

4. **Check logs for sensor errors**
   - Look for permission issues
   - Note any platform-specific errors
   - Check for missing dependencies

### Game Monitor Not Detecting Games

**Symptoms**:
- Game state always shows "idle"
- No game metadata in Home Assistant
- Cover art not loading

**Solutions**:

1. **Verify IGDB credentials**
   ```ini
   [igdb]
   client_id = your_client_id
   token = your_access_token  # Not client secret!
   ```

   Test credentials at [IGDB API](https://api-docs.igdb.com/)

2. **Check helper scripts are configured**
   - Lutris Native: Verify pre-launch/post-exit scripts are set
   - Lutris Steam Proton: Use the steam tracker script
   - See [Game Monitor](Modules-Game-Monitor) for setup

3. **Verify `current_game` file is being updated**
   ```bash
   # Check if file exists and is writable
   ls -l ~/DesktopAgent/data/game_monitor/current_game

   # Monitor file for changes
   watch cat ~/DesktopAgent/data/game_monitor/current_game
   ```

4. **Check IGDB API rate limits**
   - IGDB has rate limits
   - Wait a few minutes and retry
   - Check logs for API errors

5. **Review game name format**
   - Game name should match IGDB database
   - Check logs for search results
   - Try exact game title from IGDB

### Media Monitor Not Detecting Playback

**Symptoms**:
- Media state always shows "idle"
- No metadata for playing media
- Thumbnails not appearing

**Solutions**:

1. **Verify module is enabled**
   ```ini
   [modules]
   media_monitor = true
   ```

2. **Platform-specific checks**:

   **Linux (MPRIS)**:
   ```bash
   # Check for MPRIS players
   dbus-send --session --print-reply --dest=org.freedesktop.DBus \
   /org/freedesktop/DBus org.freedesktop.DBus.ListNames | grep mpris

   # Verify media player supports MPRIS
   # Most modern players do (Spotify, Firefox, Chrome, VLC, etc.)
   ```

   **Windows**:
   - Ensure Windows Media Control API is available (Windows 10 1903+)
   - Check media player supports Windows media integration
   - Test with known-compatible app (Chrome, Spotify)

3. **Check session access**
   - Media monitoring requires access to user session
   - On Windows, Media Monitor must run after login
   - See [System Services](System-Services) for setup

4. **Review logs for media detection errors**

### Commands Not Executing

**Symptoms**:
- Command returns "not allowed" error
- Command doesn't start
- No response from command execution

**Solutions**:

1. **Verify commands module is enabled**
   ```ini
   [modules]
   commands = true
   ```

2. **Check command is defined in commands.ini**
   ```ini
   [your_command]
   cmd = your_command_here
   platforms = linux, win
   ```

3. **Test command manually**
   ```bash
   # Run the exact command from commands.ini
   your_command_here
   ```

4. **Check platform compatibility**
   ```ini
   platforms = linux  # Must match your OS
   ```

5. **Review permissions**
   - Some commands need elevated privileges
   - Configure sudo/admin access if needed
   - See [Commands](Modules-Commands) security section

6. **Check shell features requirements**
   - Pipes, redirects need `shell_features = true`
   - Environment variables need shell
   - See [Commands](Modules-Commands) configuration

7. **Review command execution logs**
   - Check for specific error messages
   - Note exit codes
   - Look for permission denials

### API Not Accessible

**Symptoms**:
- Connection refused errors
- 401 Unauthorized responses
- Timeout when accessing endpoints

**Solutions**:

1. **Verify API module is enabled**
   ```ini
   [modules]
   api = true

   [api]
   port = 5555
   ```

2. **Check API is running**
   - Review logs for API startup messages
   - Verify no port conflicts
   - Check if another app uses the same port

3. **Test locally first**
   ```bash
   curl http://localhost:5555/status
   ```

4. **Verify authentication** (if configured)
   ```bash
   curl -H "Authorization: Bearer your_token" http://localhost:5555/status
   ```

5. **Check firewall rules**
   - Ensure API port is open
   - Test from same machine first
   - Then test from network

6. **Review API logs for errors**

### Updates Not Working

**Symptoms**:
- No update notifications
- Update check fails
- Installation doesn't complete

**Solutions**:

1. **Verify updates module is enabled**
   ```ini
   [modules]
   updates = true
   ```

2. **Check network connectivity to GitHub**
   ```bash
   # Test GitHub access
   curl https://api.github.com/repos/rig0/hass-desktop-agent/releases
   ```

3. **Review update interval**
   ```ini
   [updates]
   interval = 3600  # Check every hour
   ```

4. **Try different channel**
   ```ini
   channel = beta  # or stable, nightly
   ```

5. **Check file permissions**
   - Desktop Agent must be able to write to its directory
   - Verify permissions on installation folder

6. **Review update logs**
   - Look for download errors
   - Check for extraction failures
   - Note any file permission issues


## Platform-Specific Issues

### Linux

**systemd service won't start**:
```bash
# Check service status
sudo systemctl status desktop-agent

# View detailed logs
sudo journalctl -u desktop-agent -n 50

# Check service file permissions
ls -l /etc/systemd/system/desktop-agent.service
```

**Permission denied errors**:
- Check file ownership
- Verify execute permissions on main.py
- Ensure user has required access

**MPRIS not detecting media**:
- Verify D-Bus is running
- Check media player MPRIS support
- Test with known-compatible player (Firefox, Spotify)

### Windows

**Task Scheduler task not running**:
- Verify Python is in PATH
- Check task runs whether user is logged in (Desktop Agent)
- Ensure task runs only when logged in (Media Monitor)
- Review Task Scheduler history

**Media Monitor not working**:
- Must run after user login
- Requires Windows 10 1903 or later
- Test with Windows Media integration-compatible app

**PowerShell execution policy**:
```powershell
# If scripts won't run
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## Diagnostic Information to Gather

When seeking help, provide:

1. **Version information**:
   - Desktop Agent version
   - Operating system and version
   - Python version

2. **Configuration** (redact sensitive data):
   - Relevant sections from config.ini
   - Enabled modules list

3. **Log output**:
   - Recent log entries showing the issue
   - Full error messages
   - Stack traces if present

4. **Steps to reproduce**:
   - What you were doing
   - What you expected
   - What actually happened

5. **Environment details**:
   - Installation method (installer/manual)
   - Running as service or manually
   - Any containers or virtualization

## Getting More Help

- **Review module documentation**: Each module has specific troubleshooting guidance
- **Check FAQ**: [FAQ](FAQ) covers common questions
- **Search issues**: GitHub issues may have solutions
- **Create issue**: Provide diagnostic information above

## Related Documentation

- [Installation](Installation)
- [Configuration](Configuration)
- [Architecture](Architecture)
- [Security](Security)
- [FAQ](FAQ)
