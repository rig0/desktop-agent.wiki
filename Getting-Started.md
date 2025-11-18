# Getting Started

Welcome to Desktop Agent! This guide will help you get your system monitoring up and running quickly.

## Prerequisites

Before installing Desktop Agent, ensure you have the following:

- [ ] **Computer** running Windows or Linux
- [ ] **Home Assistant** instance configured and accessible
- [ ] **MQTT Broker** running in Home Assistant

> [!IMPORTANT]
> An MQTT broker must be configured in Home Assistant before installing Desktop Agent. See [Setting up a broker](https://www.home-assistant.io/integrations/mqtt#setting-up-a-broker) for details.

## Installation Process

### Step 1: Install System Requirements

Before installing Desktop Agent, you need to install system-level dependencies.

**→ [System Requirements](System-Requirements)**

The system requirements page covers:
- Python version requirements
- Platform-specific system packages
- Build tools and development headers
- Optional GPU monitoring tools
- Virtual environment setup

> [!IMPORTANT]
> Installing system requirements FIRST prevents common installation errors and build failures.

### Step 2: Install Desktop Agent

Follow the installation guide to install Desktop Agent:

**→ [Installation Guide](Installation)**

The installation guide covers:
- Running the install.py installer
- Manual installation steps
- Platform-specific instructions
- Post-installation verification

### Step 3: Run Desktop Agent

After installation, run Desktop Agent to launch the interactive configuration wizard.

**→ Launch the app**: `python main.py` (or `python3 main.py` on Linux)

On first run, Desktop Agent will:
- **Launch an interactive configuration wizard** that guides you through setup
- Prompt for MQTT broker connection details (hostname, port, credentials)
- Ask which optional modules you want to enable (API, Game Monitor, Media Monitor, etc.)
- Auto-generate secure API tokens if you enable the REST API
- Create `data/config.ini` with your settings

**Manual Configuration (Optional)**: You can pre-create `data/config.ini` before first run if you prefer. See the [Configuration Guide](Configuration) for the complete file format.

**→ [Configuration Reference](Configuration)**

The configuration guide includes:
- Complete config.ini file format and all available settings
- MQTT connection settings
- Optional module configuration
- Security settings for API and commands
- Update channel selection

### Step 4: Verify Installation

Once configured, Desktop Agent will:

1. Connect to your MQTT broker
2. Automatically register with Home Assistant
3. Appear under `Integrations → MQTT → My-PC` (or your configured device name)
4. Begin publishing system metrics

## What's Next?

### Explore Features

Desktop Agent includes several optional modules you can enable:

- **[Media Monitor](Modules-Media-Monitor)** - Track media playback across your system
- **[Game Monitor](Modules-Game-Monitor)** - Monitor running games with metadata
- **[Commands](Modules-Commands)** - Execute predefined commands remotely
- **[API](Modules-API)** - Access system data via REST endpoints
- **[Updates](Modules-Updates)** - Enable automatic updates

See [Modules Overview](Modules) for complete details.

### Set Up Autostart

Configure Desktop Agent to start automatically on boot:

**→ [System Services Setup](System-Services)**

Covers:
- Windows Task Scheduler configuration
- Linux systemd services
- Desktop autostart options
- Platform-specific considerations

### Learn the Architecture

For developers and advanced users interested in how Desktop Agent works:

**→ [Architecture Documentation](Architecture)**

Includes:
- System design and architecture
- MQTT topic structure
- Security model
- Data flow and thread management

## Getting Help

If you run into issues during installation or setup, we have comprehensive support resources:

**Support Resources:**
- [**FAQ**](FAQ) - Answers to common questions about installation, configuration, features, and Home Assistant integration
- [**Troubleshooting**](Troubleshooting) - Detailed solutions for connection issues, module problems, and platform-specific challenges

**Quick Troubleshooting Tips:**
- **Check the logs**: Desktop Agent logs to the `data/` directory
- **MQTT connectivity**: Most problems are related to MQTT connectivity or configuration - verify your broker settings first
- **Module documentation**: Each module has specific troubleshooting guidance

## Quick Reference

| Task | Documentation |
|------|---------------|
| Check system requirements | [System Requirements](System-Requirements) |
| Install Desktop Agent | [Installation](Installation) |
| Configure settings | [Configuration](Configuration) |
| Set up autostart | [System Services](System-Services) |
| Enable optional features | [Modules](Modules) |
| Technical details | [Architecture](Architecture) |
| Common questions | [FAQ](FAQ) |
| Troubleshooting help | [Troubleshooting](Troubleshooting) |
