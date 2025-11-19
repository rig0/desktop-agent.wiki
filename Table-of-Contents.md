# Desktop Agent Documentation - Table of Contents

Complete index of all Desktop Agent documentation, organized by topic.

## Quick Start

### Essential Reading
- [**Home**](Home) - Project overview, features, screenshots, and quick links
- [**Getting Started**](Getting-Started) - Step-by-step guide to get Desktop Agent running
- [**System Requirements**](System-Requirements) - System packages and dependencies required before installation
- [**Installation**](Installation) - Detailed installation instructions for Windows and Linux
- [**Configuration**](Configuration) - Complete configuration reference for all modules

### Initial Setup
- [**System Services**](System-Services) - Configure Desktop Agent to start automatically on boot
  - Windows Task Scheduler setup
  - Linux systemd services
  - Desktop autostart options

## Support & Help

### When You Need Assistance
- [**FAQ**](FAQ) - Frequently asked questions covering:
  - General questions (performance, platform support, multi-PC monitoring)
  - Installation and setup
  - Features and modules
  - Configuration
  - Home Assistant integration
  - Security concerns
  - Development and contributions

- [**Troubleshooting**](Troubleshooting) - Comprehensive troubleshooting guide with:
  - General troubleshooting steps
  - Connection issues (MQTT broker, network problems)
  - Module-specific issues (System Monitor, Game Monitor, Media Monitor, Commands, API, Updates)
  - Platform-specific problems (Linux and Windows)
  - Diagnostic information to gather when seeking help

## Core Concepts

### Architecture & Design
- [**Architecture**](Architecture) - Technical architecture and design documentation
  - System overview and design principles
  - Architectural layers (Core, Collectors, Monitors, Utilities)
  - Data flow and thread management
  - Security architecture

### Security
- [**Security**](Security) - Security model and best practices
  - Command execution security
  - API authentication
  - Network security recommendations

### Development
- [**Unit Testing**](Unit-Testing) - Unit test suite and testing practices
  - Quick start guide
  - Test organization
  - What's tested and what's not
  - Running tests locally and in CI/CD
  - Writing new tests
  - Best practices

## Modules

### Module Overview
- [**Modules**](Modules) - Overview of all available modules with descriptions and default states

### Core Modules (Always Enabled)
- [**System Monitor**](Modules-System-Monitor) - System metrics monitoring
  - CPU, memory, disk, network metrics
  - GPU usage and temperature monitoring
  - Hardware temperature sensors
  - Configuration options
  - MQTT payload examples

- [**MQTT**](Modules-MQTT) - MQTT communication and Home Assistant integration
  - MQTT Discovery protocol
  - Topic structure and organization
  - Configuration options
  - How it works
  - Payload examples

### Optional Modules (Disabled by Default)

#### Remote Control
- [**Commands**](Modules-Commands) - Remote command execution
  - Predefined command whitelisting
  - Command configuration in commands.ini
  - Platform targeting
  - Shell features and security
  - MQTT and API control
  - Example commands

- [**API**](Modules-API) - REST API endpoints
  - HTTP endpoints for system data
  - Authentication configuration
  - Available endpoints
  - Example requests and responses

#### Media & Entertainment
- [**Media Monitor**](Modules-Media-Monitor) - Media playback tracking
  - Browser and media player monitoring
  - Metadata and thumbnail support
  - Platform-specific features (MPRIS on Linux, Windows Media Control)
  - Custom thumbnail configuration

- [**Game Monitor**](Modules-Game-Monitor) - Game monitoring with IGDB integration
  - Running game detection
  - IGDB metadata (cover art, artwork, screenshots)
  - Playtime tracking
  - Helper script setup for Lutris
  - IGDB API key configuration

#### System Management
- [**Updates**](Modules-Updates) - Automatic update system
  - Release channels (stable, beta, nightly)
  - Automatic and manual update modes
  - Update interval configuration
  - Version tracking

## Configuration Reference

### Configuration Files
- [**Configuration**](Configuration) - Detailed configuration guide
  - Data structure and file locations
  - config.ini - Main configuration file
    - Device settings
    - MQTT broker configuration
    - Module enable/disable
    - Module-specific settings
  - commands.ini - Command definitions
    - Command structure
    - Security settings
    - Platform targeting

### Module Configuration
Each module page includes a dedicated Configuration section:
- System Monitor: [Configuration](Modules-System-Monitor#configuration)
- MQTT: [Configuration](Modules-MQTT#configuration)
- API: [Configuration](Modules-API#configuration)
- Commands: [Configuration](Modules-Commands#configuration)
- Media Monitor: [Configuration](Modules-Media-Monitor#configuration)
- Game Monitor: [Configuration](Modules-Game-Monitor#configuration)
- Updates: [Configuration](Modules-Updates#configuration)

## Home Assistant Integration

### Integration Topics
Covered throughout the documentation:
- MQTT Discovery setup (see [MQTT Module](Modules-MQTT))
- Creating automations with Desktop Agent (see [FAQ](FAQ#how-do-i-create-automations-with-desktop-agent))
- Dashboard customization (see [FAQ](FAQ#how-do-i-customize-the-dashboard))
- Multiple PC monitoring (see [FAQ](FAQ#can-i-monitor-multiple-pcs))

### Integration Resources
- [Home](Home) - Example dashboard screenshots
- [MQTT Module](Modules-MQTT#how-it-works) - Discovery protocol details
- [FAQ](FAQ#home-assistant-integration) - Integration-specific questions

## Advanced Topics

### Development & Extension
- [**Architecture**](Architecture) - Understanding the codebase
  - Modular design patterns
  - Thread-safe operation
  - Adding custom collectors or monitors
- [**FAQ**](FAQ#development) - Development questions
  - Custom collectors and monitors
  - Bug reports and feature requests

### Security Considerations
- [**Security**](Security) - Comprehensive security guide
- [**Commands Module**](Modules-Commands) - Command execution security
- [**API Module**](Modules-API) - API authentication
- [**FAQ**](FAQ#security) - Security-related questions

### Platform-Specific Information
- [**Installation**](Installation) - Platform-specific installation
- [**System Services**](System-Services) - Platform-specific autostart
- [**Troubleshooting**](Troubleshooting#platform-specific-issues) - Platform-specific problems

## Documentation Organization

### By User Type

**New Users:**
1. [Home](Home) - Understand what Desktop Agent does
2. [Getting Started](Getting-Started) - Quick start checklist
3. [System Requirements](System-Requirements) - Install system dependencies
4. [Installation](Installation) - Install the application
5. [Configuration](Configuration) - Configure for your environment
6. [System Services](System-Services) - Set up autostart

**Existing Users:**
- [Modules](Modules) - Explore additional features
- [FAQ](FAQ) - Common questions
- [Troubleshooting](Troubleshooting) - Solve problems

**Developers:**
- [Architecture](Architecture) - Technical design
- [Security](Security) - Security model
- [Unit Testing](Unit-Testing) - Testing guide
- Module documentation - Implementation details

### By Topic

**Installation & Setup:**
- [System Requirements](System-Requirements)
- [Installation](Installation)
- [Configuration](Configuration)
- [System Services](System-Services)
- [Getting Started](Getting-Started)

**Features & Capabilities:**
- [Modules](Modules) - Overview
- Individual module pages - Details

**Support:**
- [FAQ](FAQ)
- [Troubleshooting](Troubleshooting)

**Technical:**
- [Architecture](Architecture)
- [Security](Security)
- [Unit Testing](Unit-Testing)

## Quick Links by Task

| What do you want to do? | Where to look |
|-------------------------|---------------|
| Check system requirements | [System Requirements](System-Requirements) |
| Install Desktop Agent | [Installation](Installation) |
| Configure MQTT broker | [Configuration](Configuration#mqtt) |
| Enable automatic updates | [Updates Module](Modules-Updates) |
| Set up game monitoring | [Game Monitor](Modules-Game-Monitor) |
| Track media playback | [Media Monitor](Modules-Media-Monitor) |
| Execute remote commands | [Commands Module](Modules-Commands) |
| Access via REST API | [API Module](Modules-API) |
| Start on boot | [System Services](System-Services) |
| Fix connection issues | [Troubleshooting](Troubleshooting#connection-issues) |
| Reduce resource usage | [FAQ](FAQ#high-cpu-or-memory-usage) |
| Secure API access | [Security](Security), [API Module](Modules-API#configuration) |
| Monitor multiple PCs | [FAQ](FAQ#can-i-monitor-multiple-pcs) |
| Create Home Assistant automations | [FAQ](FAQ#how-do-i-create-automations-with-desktop-agent) |
| Understand the architecture | [Architecture](Architecture) |
| Run unit tests | [Unit Testing](Unit-Testing) |
| Write new tests | [Unit Testing](Unit-Testing#writing-tests) |

## All Pages

### Main Documentation
- [Home](Home)
- [Getting Started](Getting-Started)
- [System Requirements](System-Requirements)
- [Installation](Installation)
- [Configuration](Configuration)
- [System Services](System-Services)

### Support
- [FAQ](FAQ)
- [Troubleshooting](Troubleshooting)

### Technical
- [Architecture](Architecture)
- [Security](Security)
- [Unit Testing](Unit-Testing)

### Modules
- [Modules Overview](Modules)
- [System Monitor](Modules-System-Monitor)
- [MQTT](Modules-MQTT)
- [API](Modules-API)
- [Commands](Modules-Commands)
- [Media Monitor](Modules-Media-Monitor)
- [Game Monitor](Modules-Game-Monitor)
- [Updates](Modules-Updates)

### Meta
- [Table of Contents](Table-of-Contents) (this page)

---

**Navigation Tip:** Use the sidebar on the left for quick navigation, or bookmark this Table of Contents page for a comprehensive overview.
