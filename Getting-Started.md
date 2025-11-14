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

### Step 1: Choose Installation Method

Desktop Agent offers two installation paths:

**Installer Script (Recommended)**
- Automated setup process
- Handles dependencies automatically
- Supports multiple Linux environments (venv, toolbox, rpm-ostree, native)
- Includes guided configuration

**Manual Installation**
- Full control over the process
- Required if your system isn't supported by the installer
- More detailed steps

> [!NOTE]
> The installer script is especially recommended for Linux installations, as it automatically detects and handles different system configurations.

### Step 2: Install Desktop Agent

Follow the appropriate installation guide:

**→ [Installation Guide](Installation)**

The installation guide covers:
- Windows installation (installer and manual)
- Linux installation (installer and manual)
- System requirements and dependencies
- Platform-specific instructions

### Step 3: Configure Desktop Agent

After installation, configure Desktop Agent for your environment.

**If you used the installer**: Configuration was likely completed during setup. You can skip to Step 4.

**If you opted out or used manual installation**: Edit `config.ini` before running the app.

**→ [Configuration Guide](Configuration)**

The configuration guide includes:
- Required MQTT broker settings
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

- **[Media Agent](Modules-Media-Agent)** - Track media playback across your system
- **[Game Agent](Modules-Game-Agent)** - Monitor running games with metadata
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
| Install Desktop Agent | [Installation](Installation) |
| Configure settings | [Configuration](Configuration) |
| Set up autostart | [System Services](System-Services) |
| Enable optional features | [Modules](Modules) |
| Technical details | [Architecture](Architecture) |
| Common questions | [FAQ](FAQ) |
| Troubleshooting help | [Troubleshooting](Troubleshooting) |
