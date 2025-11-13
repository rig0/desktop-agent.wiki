# Commands

## Overview
The commands module provides secure remote command execution for Desktop Agent. It uses a security-first design with multiple layers of protection to ensure safe operation.

## Features
- **Command whitelisting**: Only explicitly defined commands can be executed
- **Security layers**: Multiple validation checks and safe execution defaults
- **Shell feature control**: Explicit opt-in required for shell metacharacters
- **Platform targeting**: Define commands for specific operating systems
- **Flexible execution**: Launch-and-detach for GUI apps, wait for script output
- **Multiple interfaces**: Execute via [MQTT](Modules-MQTT) or [REST API](Modules-API)
- **Built-in commands**: Pre-configured `shutdown` and `reboot` for both Windows and Linux
- **Audit logging**: All command executions logged with full context


## Security Design

The commands module implements defense in depth with multiple security layers:

1. **Command Whitelisting**: Only commands defined in `commands.ini` can be executed
2. **Key Validation**: Command keys must be alphanumeric with underscores/dashes only
3. **Content Validation**: Commands validated before execution
4. **Shell Feature Control**: `shell=True` requires explicit opt-in via `shell_features` flag
5. **Safe Parsing**: Uses `shlex.split()` for proper argument parsing
6. **Audit Logging**: All executions logged with full context
7. **Platform Separation**: Different implementations for Linux and Windows

### Security Principle: Deny by Default

By default, commands execute without shell interpretation. This prevents:
- Command injection attacks
- Unintended shell metacharacter interpretation
- Environment variable expansion exploits
- Command chaining vulnerabilities

Shell features must be explicitly enabled per-command when needed.

## Configuration

### Enable in config.ini
```ini
[modules]
commands = true
```

### Define commands in commands.ini

**Built-in commands** (pre-configured, multi-platform):
```ini
[reboot]
cmd = reboot
platforms = linux, win

[shutdown]
cmd = shutdown
platforms = linux, win
```

### Command Configuration Format
```ini
[command_name]
cmd = <command>                    ; The command to execute (required)
platforms = <list>                 ; Comma-separated: linux, win (optional)
wait = <bool>                      ; Wait for completion and capture output (default: false)
shell_features = <bool>            ; Allow shell features like pipes, redirects (default: false)
```

### Configuration Options

- **command_name**: Unique identifier (alphanumeric, underscore, dash only)
- **cmd**: The command to execute (required)
- **platforms**: Target platforms - `linux`, `win`, or both as comma-separated list
- **wait**:
  - `false` (default): Launch and detach - ideal for GUI applications
  - `true`: Wait for completion and return output - ideal for scripts
- **shell_features**:
  - `false` (default): Execute without shell - secure for simple commands
  - `true`: Execute with shell features - required for pipes, redirects, etc.

### Security Levels

#### Level 1: Simple Commands (Recommended)

Use for basic commands that don't need shell features. Most secure option.

```ini
; Launch application
[firefox]
cmd = firefox
platforms = linux
wait = false

; Application with arguments
[firefox_google]
cmd = firefox https://google.com
platforms = linux
wait = false

; Windows application
[notepad]
cmd = notepad.exe
platforms = win
wait = false

; Simple script with output
[check_uptime]
cmd = uptime
platforms = linux
wait = true
```

#### Level 2: Shell Features (Use with Caution)

Required for pipes (`|`), redirects (`>`, `<`), command chains (`&&`, `;`), environment variables, or command substitution.

> [!WARNING]
> Only use `shell_features = true` for trusted commands from safe sources. Shell features enable powerful but potentially dangerous command execution.

```ini
; Command with pipe
[check_python]
cmd = ps aux | grep python
platforms = linux
wait = true
shell_features = true

; Command with redirect
[list_to_file]
cmd = ls -la > /tmp/filelist.txt
platforms = linux
wait = true
shell_features = true

; Command with environment variable
[show_home]
cmd = echo $HOME
platforms = linux
wait = true
shell_features = true

; Command chain
[update_and_upgrade]
cmd = apt-get update && apt-get upgrade -y
platforms = linux
wait = true
shell_features = true
```

### Platform-Specific Examples

**Linux**:
```ini
[launch_steam]
cmd = steam
platforms = linux
wait = false

[system_info]
cmd = uname -a
platforms = linux
wait = true

[disk_usage]
cmd = df -h | grep /home
platforms = linux
wait = true
shell_features = true
```

**Windows**:
```ini
[launch_explorer]
cmd = explorer.exe
platforms = win
wait = false

[system_info]
cmd = systeminfo
platforms = win
wait = true

[check_processes]
cmd = tasklist | findstr python
platforms = win
wait = true
shell_features = true
```

**Cross-Platform**:
```ini
[open_browser]
cmd = firefox
platforms = linux, win
wait = false
```

## How it works
### Endpoints

- API endpoint: `http://localhost:5555/run`

- MQTT run endpoint: `desktop/my-pc/run`

- MQTT result endpoint: `desktop/my-pc/run_result`


### JSON payload
```json
{"command": "command_name"}
```

### Results
- Result on Success
```json
{
  "success": true,
  "output": "Command 'command_name' executed."
}
```

- Result on failed run
```json
{
  "success": false,
  "output": "Command 'command_name' failed to start."
}
```

- Result when command is not defined in `commands.ini`
```json
{
  "success": false,
  "output": "Command 'command_name' not allowed."
}
```

- Result when command module is not enabled
```json
{
  "success": false,
  "output": "Command 'command_name' not allowed."
}
```


## Examples

### Running a command via MQTT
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
  "output": "Command 'command_name' launched."
}
```

---

### Running a command via REST API
Send run command (POST):
```bash
curl -X POST http://localhost:5555/run \
     -H "Content-Type: application/json" \
     -d '{"command": "command_name"}'
```

Result:
```json
{
  "success": true,
  "output": "Command 'command_name' launched."
}
```

### Running a command via Home Assistant

Test with developer tools `Developer Tools > Actions > mqtt.publish`
```yaml
action: mqtt.publish
data:
  topic: desktop/my-pc/run
  payload: "{\"command\": \"command_name\"}"
  qos: 1
```

> Commands module must be enabled and command must be defined in `commands.ini` in order for commands to run.

## Security Best Practices

1. **Use simple commands without `shell_features` whenever possible**
   - Most secure option
   - Prevents command injection
   - Faster execution

2. **Only enable `shell_features` for trusted commands**
   - Required for pipes, redirects, variables
   - Review command content carefully
   - Consider alternative approaches first

3. **Validate command sources before adding to commands.ini**
   - Only add commands you understand
   - Verify command safety
   - Test commands manually first

4. **Use platform targeting to prevent errors**
   - Specify correct platform(s)
   - Prevents cross-platform issues
   - Improves reliability

5. **Review audit logs regularly**
   - All executions are logged
   - Monitor for unexpected activity
   - Track command usage patterns

6. **Limit command scope**
   - Use least privilege principle
   - Don't grant unnecessary permissions
   - Consider user context for commands

7. **Keep commands.ini secure**
   - Protect file from unauthorized modification
   - Use appropriate file permissions
   - Regular backups recommended

## System Permissions

### Linux: Password-less Sudo for Power Commands

On some Linux systems, you may need password-less sudo access for shutdown/reboot commands:

```bash
# Edit your sudoers file
sudo visudo

# Add this line to the end of the file
youruser ALL=(ALL) NOPASSWD: /bin/systemctl reboot, /bin/systemctl poweroff, /bin/systemctl shutdown
```

**Security Note**: Only grant password-less sudo for specific commands, not all commands.

### Windows: Administrator Permissions

Some commands may require administrator privileges. Consider:
- Running Desktop Agent as administrator (if needed)
- Using Task Scheduler with elevated privileges
- Testing commands with current user first

## Troubleshooting

**Command not executing**:
- Verify command is defined in commands.ini
- Check commands module is enabled in config.ini
- Review logs for error messages
- Test command manually in terminal

**Permission denied errors**:
- Check file permissions
- Verify user has required privileges
- Consider sudo/administrator requirements
- Review platform-specific requirements

**Shell features not working**:
- Ensure `shell_features = true` is set
- Verify command syntax is correct
- Check for platform-specific shell differences
- Review logs for detailed error messages

**Command returns wrong platform**:
- Verify `platforms` setting is correct
- Check for typos in platform names
- Use comma-separated list for multiple platforms
- Omit platforms field for all platforms