# Getting Started

## Checklist
- [ ] PC
- [ ] Home Assistant
- [ ] MQTT broker running in Home Assistant

If you haven't yet set up a broker, see [Setting up a broker](https://www.home-assistant.io/integrations/mqtt#setting-up-a-broker)

It's required to have it set up before installing the **Desktop Agent** on your PC.

## Installing

There are two options for installing the agent. Using the installer script or manual installation. It's recommended to use the installer script to make life easier. This goes double if installing on linux as it handles different install scenarios for you (venv, toolbox, rpm-ostree, native.) However, if your distro is not supported by the installer, a manual installation will do.

See [Installation](Installation)

## Configuring

If you installed with the installer then you probably already configured the app. If you opted out however, you need to edit the `config.ini` file before you run the app. 

See [Configuration](Configuration)

## Post Install

Your device should automatically show up in Home Assistant under `Integrations->MQTT->My-PC`

For more details on the available modules see [Modules](Modules)