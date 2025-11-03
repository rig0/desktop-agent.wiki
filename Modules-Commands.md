# Commands 

## Overview
An optional module that runs commands on your PC.

## Features
- Whitelist/Define commands in `commands.ini`
- Runs whitelisted commands on your computer
- Call commands via [MQTT](Modules-MQTT) or [API](Modules-API) (if enabled)
- Includes two built-in commands `shutdown` and `reboot` that work on both windows and linux


## Configuration
### Enable in `config.ini`
```ini
[modules]
commands = true
```

### Define commands in `commands.ini`

Default commands. Built-in and support both platforms (windows & linux.)
```ini
[reboot]
cmd = reboot
platforms = linux, win

[shutdown]
cmd = shutdown
platforms = linux, win
```

Adding a command:
```ini
[command_name]
cmd = Command to run
platform = Which os it is intended for
wait = If the command should wait for a response, default: false.
```
- Define unique command name inside the brackets []
- Leave `wait` as `false` (or undefined) for gui apps. Set to `true` for scripts that return values.

Example commands:
```ini
; Dummy Linux GUI app
[linux_gui_app]
cmd = flatpak run com.linuxapp.LinuxApp
platforms = linux

; Dummy Linux Script; 'wait' set to 'true' because we're waiting for a response from script.
[linux_script]
cmd = /home/user/script.sh
wait = true
platforms = linux

; Dummy Windows GUI app
[windows_gui_app]
cmd = C:\Program Files\WinApp\WinApp.exe
platforms = win

; Dummy Windows Script; 'wait' set to 'true' because we're waiting for a response from script.
[windows_script]
cmd = C:\Users\Rambo\script.ps1
wait = true
platforms = win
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

### Notes
- On some Linux systems you may need to give your user password-less sudo access to shutdown commands if you wish to use them.
```bash
# Edit your sudoers file
sudo visudo

# Add this line to the end of the file
youruser ALL=(ALL) NOPASSWD: /bin/systemctl reboot, /bin/systemctl poweroff /bin/systemctl shutdown
```