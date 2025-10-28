# Install Script
The recommended install method. These scripts install system dependencies, python, pip requirements and walks you through configuring the app.

## Windows
**Tested on Windows 10/11**

- Download the latest release and extract to your desired location.

- Navigate to `Project/helpers/` and right-click `windows_installer.ps1` -> Run with PowerShell

- If you opted out of app config, make sure to edit the config file at `Project/data/config.ini`

- When installer finishes, navigate to `Project` root and open a command console.

- Run app `python main.py`

- To create a system service, see [LINK TO WINDOWS SERVICES]

## Linux
**Tested on Fedora Desktop KDE, Fedora Workstation, Fedora Kinoite, Fedora Silverblue, Fedora Bazzite, Debian, Ubuntu & Mint.**

Supports native, venv, toolbox and rpm-ostree installs.

> *If your distro isn't listed, there's chance the installer will still run if it's debian or fedora based. Otherwise continue with [link to manual install].*

### Prepare system
- **Debian:** 
```bash
sudo apt update && sudo apt upgrade -y && sudo apt install git
```

- **Fedora (non-immutable):** 
```bash
sudo dnf update && sudo dnf upgrade -y && sudo dnf install git
```

### Download & Install
- **Download:** 
```bash
git clone https://github.com/rig0/hass-desktop-agent.git ~/Agent
```

- **Move to script dir:** 
```bash
cd ~/Agent/helpers
```

- **Run installer:** 
```bash
chmod +x ./linux_installer.sh && ./linux_installer.sh
```

- To create a system service, see [LINK TO LINUX SERVICE]