<div align="center">

# BT Battery

Bluetooth headset battery monitoring for Linux.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![GNOME Shell](https://img.shields.io/badge/GNOME%20Shell-46-4A86CF?style=flat-square&logo=gnome&logoColor=white)
![BlueZ](https://img.shields.io/badge/BlueZ-D--Bus-0082FC?style=flat-square&logo=bluetooth&logoColor=white)
[![CI](https://img.shields.io/github/actions/workflow/status/kayo-willian/bt-battery/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/kayo-willian/bt-battery/actions/workflows/ci.yml)
[![License: GPLv3](https://img.shields.io/badge/License-GPLv3-2563EB?style=flat-square)](LICENSE)

[![Leia em português](https://img.shields.io/badge/LEIA%20EM%20PORTUGU%C3%8AS-009C3B?style=for-the-badge)](pt-BR/README.md)
[![Documentation](https://img.shields.io/badge/DOCUMENTATION-1E293B?style=for-the-badge)](docs/README.md)

</div>

A GNOME Shell extension and Python CLI that display Bluetooth battery levels and send low-battery notifications.

| Component | Purpose |
| --- | --- |
| GNOME Shell extension | Top-bar indicator, battery percentage and notifications |
| Python CLI | Terminal output, JSON, continuous monitoring and optional background service |

## Quick start

See the [requirements and installation guide](docs/installation.md) before running the installer.

```bash
git clone https://github.com/kayo-willian/bt-battery.git
cd bt-battery
./install.sh
```

The extension declares compatibility with GNOME Shell 46. Newer Shell versions have not been validated here. The CLI is independent of the extension.

## Upstream

This is a fork of [Leo-Luz-code/bt-battery](https://github.com/Leo-Luz-code/bt-battery). The original implementation and its authorship remain credited to upstream. This fork standardizes documentation and language navigation.

[Documentation](docs/README.md) · [License](LICENSE)
