<div align="center">

<img src="https://i.imgur.com/JytgFnp.png" alt="Desktop-Agent" width="200"/>

# Desktop Agent

![Python Version](https://img.shields.io/badge/Python%203.8+-3978b5?logo=python&logoColor=white)
![Flask API](https://img.shields.io/badge/Flask%20API-6eb6da?logo=flask&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-9447cf?logo=mqtt)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-12baf5?logo=homeassistant&logoColor=white)
[![Documentation](https://img.shields.io/badge/Docs-hotpink?logo=github)](https://github.com/rig0/desktop-agent/wiki)

[![Latest Tag](https://img.shields.io/github/v/tag/rig0/desktop-agent?labelColor=222&color=80ff63&label=latest)](https://github.com/rig0/desktop-agent/tags)
[![Code Factor](https://img.shields.io/codefactor/grade/github/rig0/desktop-agent?color=80ff63&labelColor=222)](https://www.codefactor.io/repository/github/rig0/desktop-agent/overview/main)
![Maintained](https://img.shields.io/badge/maintained-yes-80ff63?labelColor=222)
![GitHub last commit](https://img.shields.io/github/last-commit/rig0/desktop-agent?labelColor=222&color=80ff63)

</div>

## About

Desktop Agent is a lightweight, modular system monitoring tool designed for seamless integration with [Home Assistant](https://www.home-assistant.io/) and other automation platforms. It provides real-time system metrics, media playback monitoring, game tracking, and remote command execution through MQTT and REST API interfaces.

## Project Overview

| | |
|----------------------|------------------------------------------------------------------|
| **Platform Support** | Windows, Linux |
| **Integration** | Home Assistant (MQTT Discovery), REST API |
| **Architecture** | Modular, thread-based monitoring with security-first design |
| **Communication** | MQTT (primary), REST API (optional) |
| **Language** | Python 3.10+ |

## Key Features

### System Monitoring
- Real-time CPU, memory, disk, and network metrics
- GPU usage and temperature monitoring
- Hardware temperature sensors (CPU, GPU, drives, system)
- Automatic Home Assistant discovery
- Configurable polling intervals

### Media & Entertainment
- **Media Playback Tracking**: Monitor what's playing across browsers and media players with metadata and thumbnails
- **Game Monitoring**: Track running games with IGDB metadata, cover art, artwork, and playtime tracking

### Remote Control
- **Command Execution**: Securely execute predefined commands via MQTT or REST API
- **REST API**: HTTP endpoints for system queries and external integrations
- **Multi-layered Security**: Command whitelisting, input validation, authentication

### Automation Features
- **Self-Updating**: Automatic updates with multiple release channels (stable/beta/nightly)
- **Modular Design**: Enable only the features you need
- **Thread-Safe**: Independent monitoring modules running concurrently

## Screenshots

![Desktop Agent Dashboard](https://i.imgur.com/I1aVpah.png)

![System Monitoring View](https://i.imgur.com/TPpXODN.png)

> These dashboards use apexcharts-card, vertical-stack-in-card, mushroom-template-card, mushroom-chips-card, mini-graph-card, and Home Assistant native cards.

## Requirements

- **Computer** to monitor (Windows or Linux)
- **Home Assistant** instance with MQTT broker configured
- **MQTT Broker** running (built-in or external)

## Documentation

### Getting Started
- [Getting Started](Getting-Started) - Quick start checklist and overview
- [System Requirements](System-Requirements) - System packages and dependencies
- [Installation](Installation) - Installation instructions for Windows and Linux
- [Configuration](Configuration) - Complete configuration reference
- [System Services](System-Services) - Set up autostart on boot

### Reference
- [Architecture](Architecture) - Technical architecture and design documentation
- [Modules](Modules) - Overview of available modules
  - [System Monitor](Modules-System-Monitor) - System metrics monitoring
  - [MQTT](Modules-MQTT) - MQTT communication and topics
  - [Media Monitor](Modules-Media-Monitor) - Media playback tracking
  - [Game Monitor](Modules-Game-Monitor) - Game monitoring with IGDB
  - [Commands](Modules-Commands) - Remote command execution
  - [API](Modules-API) - REST API endpoints
  - [Updates](Modules-Updates) - Automatic update system

## Quick Links

**New Users**: Start with [Getting Started](Getting-Started) → [System Requirements](System-Requirements) → [Installation](Installation) → [Configuration](Configuration)

**Developers**: See [Architecture](Architecture) for technical details and design decisions

## Need Help?

**Having issues?** Check out these support resources:

- [**FAQ**](FAQ) - Common questions about installation, configuration, features, and Home Assistant integration
- [**Troubleshooting**](Troubleshooting) - Step-by-step solutions for connection issues, module problems, and platform-specific challenges
- [**Table of Contents**](Table-of-Contents) - Complete documentation index

**Quick troubleshooting tip**: Most issues are related to MQTT connectivity. If Desktop Agent is not appearing in Home Assistant, verify your broker settings in `config.ini` and check the logs in the `data/` directory.
