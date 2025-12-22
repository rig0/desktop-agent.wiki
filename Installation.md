# Installation

This guide provides step-by-step instructions for installing Desktop Agent on Windows and Linux systems.

> [!IMPORTANT]
> **First-time users**: Before proceeding, review [System Requirements](System-Requirements) to understand what system packages are needed and why. Then return here for installation instructions.

## Quick Installation

The simplest way to install Desktop Agent:

1. **Install system requirements** (see [System Requirements](System-Requirements))
2. **Clone or download** Desktop Agent
3. **Run the installer**: `python install.py`
4. **Run the application**: `python main.py`

## Windows Installation

### Prerequisites

1. **Python 3.12.x** (strongly recommended) from [python.org](https://www.python.org/downloads/release/python-3126/)
   - **Python 3.12 is strongly recommended** to ensure all dependencies have pre-built wheels available
   - Python 3.10+ is supported, but Python 3.13+ requires additional build tools (see below)
   - During installation, check "Add Python to PATH"
   - Verify with: `python --version` or `py --version`

> [!IMPORTANT]
> **Python 3.13+ and Media Monitoring:** If you use Python 3.13 or newer, the `winsdk` package (required for media monitoring) may not have pre-built wheels available. This will require **Visual Studio Build Tools** (~1.4GB) to compile from source.
>
> **To avoid this:** Use Python 3.12.x which has pre-built wheels for all dependencies.

See [System Requirements](System-Requirements#windows) for detailed information about package requirements and dependencies.

### Installation Steps

1. **Download Desktop Agent**

   Download the latest [release](https://github.com/rig0/desktop-agent/releases) and extract to your desired location.

   **Or clone with git**:
   ```powershell
   git clone https://github.com/rig0/desktop-agent.git
   cd desktop-agent
   ```

2. **Run the installer**

   Open PowerShell in the Desktop Agent directory:
   ```powershell
   python install.py
   ```

   The installer will:
   - Verify Python version (3.10+ required)
   - Upgrade pip, setuptools, and wheel
   - Install all Python dependencies

3. **Run Desktop Agent**
   ```powershell
   python main.py
   ```

   On first run, Desktop Agent will automatically launch an **interactive configuration wizard** that will:
   - Prompt for MQTT broker connection details
   - Ask which optional modules to enable (API, Game Monitor, Media Monitor, etc.)
   - Auto-generate secure API tokens if you enable the REST API
   - Create `data/config.ini` with your settings
   - Continue running Desktop Agent immediately

   **Optional - Manual Configuration**: If you prefer, you can create `data/config.ini` manually before first run. See the [Configuration Guide](Configuration) for the complete file format.

> [!NOTE]
> If you enabled Media Monitor, it runs standalone on Windows. Run `python helpers/windows_media_monitor.py` in a separate terminal or configure it to start automatically via Task Scheduler (see [System Services](System-Services)).

### Manual Installation (Windows)

If you prefer manual control:

1. **Install Python dependencies**:
   ```powershell
   python -m ensurepip --upgrade
   python -m pip install --upgrade pip setuptools wheel
   python -m pip install -r requirements/windows.txt
   ```

2. **Run Desktop Agent**:
   ```powershell
   python main.py
   ```

   On first run, Desktop Agent will launch an interactive configuration wizard to set up your MQTT broker and optional modules. The wizard will create `data/config.ini` automatically.

   **Optional - Manual Configuration**: If you prefer to create the config file manually before first run:
   ```powershell
   mkdir data
   cp resources/config_example.ini data/config.ini
   # Edit data/config.ini with your MQTT broker settings
   ```

---

## Linux Installation

### Prerequisites

Install system dependencies FIRST to prevent build failures. The commands below install all required packages.

For detailed explanations of what each package does and why it's needed, see [System Requirements](System-Requirements#linux-package-requirements).

**Debian/Ubuntu/Mint**:
```bash
sudo apt update && sudo apt install -y \
    python3 \
    python3-pip \
    python3-venv \
    python3-dev \
    build-essential \
    pkg-config \
    libglib2.0-dev \
    libgirepository1.0-dev \
    libcairo2-dev \
    gobject-introspection \
    python3-gi \
    python3-gi-cairo \
    gir1.2-gtk-3.0 \
    libffi-dev \
    libssl-dev \
    zlib1g-dev
```

**Fedora/RHEL/CentOS**:
```bash
sudo dnf install -y \
    python3 \
    python3-pip \
    python3-virtualenv \
    python3-devel \
    gcc \
    gcc-c++ \
    make \
    pkg-config \
    glib2-devel \
    gobject-introspection-devel \
    cairo-devel \
    python3-gobject \
    python3-gobject-base \
    cairo-gobject \
    gtk3 \
    libffi-devel \
    openssl-devel \
    zlib-devel
```

See [System Requirements](System-Requirements#linux---debianubuntulinux-mint) for package explanations and requirements for other distributions.

### Installation Steps

1. **Clone Desktop Agent**:
   ```bash
   git clone https://github.com/rig0/desktop-agent.git ~/DesktopAgent
   cd ~/DesktopAgent
   ```

2. **Run the installer**:
   ```bash
   python3 install.py
   ```

   The installer will:
   - Verify Python version (3.10+ required)
   - Check system dependencies
   - Upgrade pip, setuptools, and wheel
   - Install all Python dependencies

3. **Run Desktop Agent**:
   ```bash
   python3 main.py
   ```

   On first run, Desktop Agent will automatically launch an **interactive configuration wizard** that will:
   - Prompt for MQTT broker connection details
   - Ask which optional modules to enable (API, Game Monitor, Media Monitor, etc.)
   - Auto-generate secure API tokens if you enable the REST API
   - Create `data/config.ini` with your settings
   - Continue running Desktop Agent immediately

   **Optional - Manual Configuration**: If you prefer, you can create `data/config.ini` manually before first run. See the [Configuration Guide](Configuration) for the complete file format.

### Externally Managed Python Environments

Debian 12 and Ubuntu 23.04+ use "externally managed" Python environments. If you encounter this error during installation, use a virtual environment:

```bash
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
python install.py
```

The `--system-site-packages` flag allows access to system-installed packages like `python3-gi` (required for media monitoring).

See [System Requirements](System-Requirements#externally-managed-python-environments) for more details.

### Immutable Linux Distributions

For immutable distributions (Fedora Silverblue, Kinoite, Bazzite), you have two options:

**Option 1: Layer packages with rpm-ostree** (recommended):
```bash
sudo rpm-ostree install python3 python3-pip python3-devel gcc gcc-c++ make pkg-config \
    zlib-devel glib2-devel gobject-introspection-devel cairo-devel \
    python3-gobject python3-gobject-base cairo-gobject gtk3 libffi-devel \
    openssl-devel
sudo systemctl reboot
# After reboot:
git clone https://github.com/rig0/desktop-agent.git ~/DesktopAgent
cd ~/DesktopAgent
python install.py
```

**Option 2: Use Toolbox**:
```bash
toolbox create desktop-agent
toolbox enter desktop-agent
# Install dependencies inside toolbox
sudo dnf install -y python3 python3-pip python3-devel [... other packages]
git clone https://github.com/rig0/desktop-agent.git ~/DesktopAgent
cd ~/DesktopAgent
python install.py
```

> [!NOTE]
> Running in Toolbox may limit access to some system sensors.

See [System Requirements](System-Requirements#linux---immutable-distributions-silverblue-kinoite-bazzite) for complete package lists and detailed explanations.

### Manual Installation (Linux)

If you prefer manual control:

1. **Create virtual environment** (recommended):
   ```bash
   python3 -m venv --system-site-packages .venv
   source .venv/bin/activate
   ```

2. **Install Python dependencies**:
   ```bash
   pip install --upgrade pip setuptools wheel
   pip install -r requirements/linux.txt
   ```

3. **Run Desktop Agent**:
   ```bash
   python3 main.py
   ```

   On first run, Desktop Agent will launch an interactive configuration wizard to set up your MQTT broker and optional modules. The wizard will create `data/config.ini` automatically.

   **Optional - Manual Configuration**: If you prefer to create the config file manually before first run:
   ```bash
   mkdir ./data
   cp ./resources/config_example.ini ./data/config.ini
   nano ./data/config.ini  # Edit with your MQTT broker settings
   ```

---

## Post-Installation

### Verify Installation

After installation, Desktop Agent should:

1. Connect to your MQTT broker
2. Automatically register with Home Assistant via MQTT Discovery
3. Appear under **Settings → Devices & Services → MQTT → Devices**
4. Begin publishing system metrics

Check the logs in `data/` directory if you encounter issues.

### Next Steps

1. **Configure optional modules**: See [Configuration](Configuration) to enable Media Monitor, Game Monitor, Commands, API, or Updates modules.

2. **Set up autostart**: Configure Desktop Agent to start automatically on boot. See [System Services](System-Services).

3. **Explore features**: Learn about available modules in [Modules Overview](Modules).

## Troubleshooting

### Common Installation Issues

**"Python.h: No such file or directory"**
- Install Python development headers: See [System Requirements](System-Requirements#common-installation-issues)

**"pkg-config: command not found"**
- Install pkg-config: See [System Requirements](System-Requirements#pkg-config-command-not-found)

**"cairo.h: No such file or directory"**
- Install Cairo development files: See [System Requirements](System-Requirements#cairoh-no-such-file-or-directory)

**PyGObject build failures**
- Install GObject development packages: See [System Requirements](System-Requirements#pygobject-build-failures)

**Permission denied errors**
- Don't use `sudo` with pip! Use a virtual environment instead: See [System Requirements](System-Requirements#permission-errors)

**"externally-managed-environment" error**
- Use a virtual environment: See [System Requirements](System-Requirements#externally-managed-environment-error)

### Getting Help

If you encounter issues:

1. **Check the logs**: Look in `data/` directory for error messages
2. **Review System Requirements**: Ensure all dependencies are installed
3. **Consult Troubleshooting**: See [Troubleshooting](Troubleshooting) for detailed solutions
4. **Check FAQ**: See [FAQ](FAQ) for common questions
5. **Report issues**: https://github.com/rig0/desktop-agent/issues

## Platform Support

- **Linux**: Debian, Ubuntu, Linux Mint, Fedora, RHEL, CentOS, Silverblue, Kinoite, Bazzite
- **Windows**: Windows 10 or higher
- **macOS**: Not currently supported

## Related Documentation

- [System Requirements](System-Requirements) - System packages and dependencies
- [Configuration](Configuration) - Configure Desktop Agent settings
- [Getting Started](Getting-Started) - Complete setup guide
- [System Services](System-Services) - Set up autostart on boot
- [Troubleshooting](Troubleshooting) - Troubleshooting guide
