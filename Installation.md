# Installer
The recommended install method. This script installs system dependencies, python and pip requirements.

## Windows
**Tested on Windows 10/11**

1. **Download:** Get the latest [release](https://github.com/rig0/hass-desktop-agent/releases) and extract to your desired location.

2. **Run installer:** Navigate to `DesktopAgent/helpers/` and right-click `windows_installer.ps1` -> Run with PowerShell

3. **Open terminal:** When installer finishes, navigate to `DesktopAgent` root and open a terminal.

4. **Run app:** `python main.py`

---

## Linux
**Tested on Fedora Desktop KDE, Fedora Workstation, Fedora Kinoite, Fedora Silverblue, Fedora Bazzite, Debian, Ubuntu & Mint.**

Supports native, venv, toolbox and rpm-ostree installs.

> *Optional:* If your distro isn't listed, there's a chance the installer will still run if it's Debian or Fedora based. Otherwise continue with [manual install](#linux-1).

1. **Prepare system**
- A. Debian:
```bash
sudo apt update && sudo apt upgrade -y && sudo apt install git
```

- B. Fedora (non-immutable):
```bash
sudo dnf update && sudo dnf upgrade -y && sudo dnf install git
```

2. **Download:** 
```bash
git clone https://github.com/rig0/hass-desktop-agent.git ~/DesktopAgent
```

3. **Move to installer directory:** 
```bash
cd ~/DesktopAgent/helpers
```

4. **Run installer:** 
```bash
chmod +x ./linux_installer.sh && ./linux_installer.sh
```
Follow installer instructions on running app.


> See [System Services](System-Services) for information on creating a system service

---

# Manual
If you prefer to manually install follow the instructions below.


## Windows

1. **Download** and **Install** [Python 3.10+](https://www.python.org/downloads/windows) (Make sure binary is added to PATH.)

2. **Download** the latest [release](https://github.com/rig0/hass-desktop-agent/releases) and **extract** to your desired location.

3. **Install python dependencies:** Open powershell then 
```powershell
# Navigate to app root folder
cd DesktopAgent/

# Install python dependencies
python -m ensurepip --upgrade
python -m pip install --upgrade pip setuptools wheel
python -m pip install -r requirements-windows.txt
```

4. **Create config:** While in Powershell, run the app once so it generates a config
```powershell
python main.py
```

5. **Config app:** Open generated config file `DesktopAgent/data/config.ini`, fill required details and select optional modules.

6. **Run app:**
```powershell
python main.py
```

> If you enabled media agent, it runs standalone on windows. Navigate to `/modules/` then run `python media_agent.py`

---

## Linux

1. **Prepare system**
- A. Debian:
```bash
sudo apt update && sudo apt upgrade -y && sudo apt install git python3 python3-pip python3-venv python3-dev libglib2.0-dev libgirepository1.0-dev libcairo2-dev gobject-introspection python3-gi python3-gi-cairo gir1.2-gtk-3.0 build-essential pkg-config libffi-dev libssl-dev zlib1g-dev libxml2-dev libxslt1-dev libpq-dev curl
```

- B. Fedora (non-immutable):
```bash
sudo dnf update && sudo dnf upgrade -y && sudo dnf install git python3 python3-pip python3-virtualenv python3-devel glib2-devel gobject-introspection-devel cairo-devel python3-gobject python3-gobject-base cairo-gobject gtk3 gcc gcc-c++ make pkg-config libffi-devel openssl-devel zlib-devel libxml2-devel libxslt-devel libpq-devel curl
```

2. **Clone latest release:** 
```bash
git clone https://github.com/rig0/hass-desktop-agent.git ~/DesktopAgent
```

3. **Move to app directory:** 
```bash
cd ~/DesktopAgent
```

4. **Configure app:**
```bash
mkdir ./data && cp ./resources/config_example.ini ./data/config.ini && nano ./data/config.ini
```

5. **Run app:**
```bash
python3 main.py
```

---

> See [System Services](System-Services) for information on creating a system service