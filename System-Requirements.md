# System Requirements

This document explains **what** system-level dependencies are required and **why** they are needed. For step-by-step installation instructions, see the [Installation Guide](Installation).

## Overview

Desktop Agent requires certain system packages to be installed **before** running the Python installer. These packages provide:
- Python development headers for compiling C extensions
- GObject libraries for media monitoring on Linux
- Build tools (compilers, make, etc.)

The specific packages you need depend on your operating system. This guide explains the requirements for each platform.

## Python Requirements

- **Windows**: Python 3.12.x strongly recommended (3.10+ supported, but 3.13+ requires build tools)
- **Linux**: Python 3.10 or higher (3.11+ recommended)
- **pip package manager** (included with Python)

See platform-specific sections below for detailed Python version requirements and recommendations.

Verify your Python version:
```bash
# Windows
python --version

# Linux
python3 --version
```

## Platform-Specific Requirements

### Windows

Windows installation requires:

1. **Python 3.12.x** (recommended) from [python.org](https://www.python.org/downloads/release/python-3126/)
   - **Python 3.12 is strongly recommended** for best compatibility with all dependencies
   - Python 3.10+ is supported, but Python 3.13+ requires additional build tools (see below)
   - During installation, check "Add Python to PATH"
   - Verify with: `python --version` or `py --version`

> [!IMPORTANT]
> **Python 3.13+ and Media Monitoring:** If you use Python 3.13 or newer, the `winsdk` package (required for media monitoring) may not have pre-built wheels available. This will require **Visual Studio Build Tools** (~1.4GB) to compile from source:
> - Download: https://visualstudio.microsoft.com/visual-cpp-build-tools/
> - Select "Desktop development with C++" during installation
>
> **To avoid this:** Use Python 3.12.x which has pre-built wheels for all dependencies.


#### Why These Are Needed

**Python 3.12 Recommendation**: Python 3.12.x has the widest availability of pre-built wheels for all Desktop Agent dependencies, including the `winsdk` package needed for media monitoring. This means faster installation and no need for build tools.

**Visual Studio Build Tools**: Required only if:
- You use Python 3.13+ (where some packages don't have pre-built wheels yet)
- You encounter build failures with packages that don't provide pre-compiled binaries for your Python version

See [Installation Guide](Installation#windows-installation) for step-by-step installation instructions.

---

### Linux Package Requirements

#### Package Explanation

| Package | Purpose |
|---------|---------|
| `python3` | Python interpreter (3.10 or higher required) |
| `python3-pip` | Python package installer |
| `python3-venv` | Virtual environment support (recommended) |
| `python3-dev` | Python development headers for compiling C extensions |
| `build-essential` | GCC compiler, make, and other build tools |
| `pkg-config` | **CRITICAL**: Finds library paths during compilation |
| `libglib2.0-dev` | GLib development files |
| `libgirepository1.0-dev` | GObject introspection development files |
| `libcairo2-dev` | Cairo graphics library headers |
| `gobject-introspection` | GObject introspection tools |
| `python3-gi` | Python GObject bindings (for media monitoring) |
| `python3-gi-cairo` | Python Cairo bindings |
| `gir1.2-gtk-3.0` | GTK 3 introspection data |
| `libffi-dev` | Foreign function interface library (required by PyGObject) |
| `libssl-dev` | SSL/TLS library for secure connections (paho-mqtt, requests) |
| `zlib1g-dev` | Compression library (required by imageio for PNG support) |

#### Why These Packages Are Required

**PyGObject Dependencies (Linux Media Monitoring)**

Desktop Agent uses PyGObject to monitor media playback on Linux via DBus/MPRIS. These packages provide the GObject introspection system that allows Python to interact with system libraries.

**Build Tools**

Required for compiling Python packages with C extensions (PyGObject, numpy, scipy, etc.). Without these, pip will fail when building packages from source.


### Linux - Debian/Ubuntu/Linux Mint

#### Quick Install Command

Install all required packages in one command:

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

#### Optional GPU Monitoring Tools

**NVIDIA GPUs**: Supported out of the box via GPUtil (no additional packages needed). Just ensure NVIDIA drivers are installed on your system.

For AMD and Intel GPUs:

```bash
# AMD GPUs
sudo apt install -y radeontop

# Intel GPUs
sudo apt install -y intel-gpu-tools
```

#### Externally Managed Python Environments

Debian 12 and Ubuntu 23.04+ use "externally managed" Python environments. If you see an error about externally managed environments:

**Option 1: Use a virtual environment (recommended)**
```bash
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
python install.py
```

The `--system-site-packages` flag allows access to system-installed packages like `python3-gi`.

**Option 2: Install with --break-system-packages flag**

Not recommended for production use.

### Linux - Fedora/RHEL/CentOS

#### Quick Install Command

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

#### Optional GPU Packages

**NVIDIA GPUs**: Supported out of the box via GPUtil (no additional packages needed). Just ensure NVIDIA drivers are installed on your system.

For AMD and Intel GPUs:

```bash
# AMD GPUs
sudo dnf install -y radeontop

# Intel GPUs
sudo dnf install -y intel-gpu-tools
```

### Linux - Immutable Distributions (Silverblue, Kinoite, Bazzite)

For immutable distributions using `rpm-ostree`:

**Option 1: Layer packages (recommended for Desktop Agent)**
```bash
sudo rpm-ostree install python3 python3-pip python3-devel gcc gcc-c++ make pkg-config \
    zlib-devel glib2-devel gobject-introspection-devel cairo-devel \
    python3-gobject python3-gobject-base cairo-gobject gtk3 libffi-devel \
    openssl-devel
sudo systemctl reboot
# After reboot:
python install.py
```

**Option 2: Use Toolbox (containerized environment)**
```bash
toolbox create desktop-agent
toolbox enter desktop-agent
sudo dnf install -y [packages from Fedora section above]
python install.py
```

> [!NOTE]
> Running in Toolbox may require workarounds for some system sensors.

---

## Next Steps

Once you have installed the required system packages for your platform:

1. Proceed to the [Installation Guide](Installation) for step-by-step instructions on installing Desktop Agent
2. The installer (`install.py`) will handle all Python package dependencies automatically

## Common Installation Issues

### "pkg-config: command not found"

Install pkg-config:
```bash
# Debian/Ubuntu
sudo apt install -y pkg-config

# Fedora
sudo dnf install -y pkg-config
```

### "cairo.h: No such file or directory"

Install Cairo development files:
```bash
# Debian/Ubuntu
sudo apt install -y libcairo2-dev

# Fedora
sudo dnf install -y cairo-devel
```

### "Python.h: No such file or directory"

Install Python development headers:
```bash
# Debian/Ubuntu
sudo apt install -y python3-dev

# Fedora
sudo dnf install -y python3-devel
```

### PyGObject Build Failures

If PyGObject fails to build:

```bash
# Debian/Ubuntu
sudo apt install -y libglib2.0-dev libgirepository1.0-dev libcairo2-dev gobject-introspection

# Fedora
sudo dnf install -y glib2-devel gobject-introspection-devel cairo-devel
```

### Permission Errors

If you see permission denied errors during installation:

**Don't use sudo with pip!** This can break your system Python. Instead:

1. Use a virtual environment (recommended):
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate  # Linux/Mac
   .venv\Scripts\activate     # Windows
   python install.py
   ```

2. Install to user directory (alternative):
   ```bash
   pip install --user -r requirements/linux.txt
   ```

### "externally-managed-environment" Error

On newer Debian/Ubuntu systems, you may see:
```
error: externally-managed-environment
```

**Solution:** Use a virtual environment:
```bash
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
python install.py
```

The `--system-site-packages` flag allows access to system-installed packages like `python3-gi`.

## Verifying System Requirements

After installing system packages, you can verify key components are available (Linux only):

```bash
# Check Python version
python3 --version

# Check Python development headers
python3-config --includes

# Check GCC compiler
gcc --version

# Check pkg-config
pkg-config --version

# Check pkg-config can find required libraries
pkg-config --exists --print-errors glib-2.0 gobject-introspection-1.0 cairo

# Check if GObject introspection is available
python3 -c "import gi; print(gi.__version__)"
```

Once system requirements are verified, proceed to the [Installation Guide](Installation) for complete installation instructions.

## Platform Support

- **Linux**: Debian, Ubuntu, Linux Mint, Fedora, RHEL, CentOS, Silverblue, Kinoite, Bazzite
- **Windows**: Windows 10 or higher
- **macOS**: Not currently supported

## Getting Help

- **Documentation**: [Desktop Agent Wiki](Home)
- **Installation Issues**: [Troubleshooting](Troubleshooting)
- **Common Questions**: [FAQ](FAQ)
- **Issues**: https://github.com/rig0/desktop-agent/issues

## Notes for Contributors

If you're updating the requirements:
1. Update `requirements/base.txt`, `requirements/linux.txt`, or `requirements/windows.txt`
2. Update this page with any new system dependencies
3. Test on a fresh VM/container to ensure all dependencies are documented
4. Update install.py if package installation logic needs to change

## References

- [PyGObject Installation](https://pygobject.readthedocs.io/en/latest/getting_started.html)
- [Python Packaging User Guide](https://packaging.python.org/en/latest/)
- [PEP 668 - Marking Python base environments as "externally managed"](https://peps.python.org/pep-0668/)
- [imageio Documentation](https://imageio.readthedocs.io/)
- [scipy Documentation](https://docs.scipy.org/)
