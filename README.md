# Switchwatch

![Status](https://img.shields.io/badge/Status-In%20Development-d4a017)
![Python](https://img.shields.io/badge/Python-3.10+-blue)

A Python tool that backs up network switch configurations, detects changes and flags risky settings.

## Overview

Logging into every switch by hand is slow and easy to get wrong. Switchwatch is designed to connect over SSH, save each configuration and report what changed since the last backup.

## Planned Features

- Automated configuration backups over SSH
- Change detection between backups
- Audit checks for risky settings, such as Telnet or unencrypted passwords
- Summary report after each run

## Tech Stack

Python, Netmiko, YAML and GNS3 for lab testing

## Project Structure

    switchwatch/    Core modules
    lab/            GNS3 topology and switch setup
    tests/          Unit tests
    inventory.yaml  List of devices
    main.py         Entry point

## Roadmap

- [ ] Connect to one virtual switch
- [ ] Save its configuration
- [ ] Compare backups
- [ ] Add audit checks and reports

## License

Licensed under the [MIT License](LICENSE).
