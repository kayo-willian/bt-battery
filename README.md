<div align="center">

# BT Battery

Bluetooth headset battery monitoring for Linux.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![GNOME Shell](https://img.shields.io/badge/GNOME%20Shell-46-4A86CF?style=flat-square&logo=gnome&logoColor=white)
![BlueZ](https://img.shields.io/badge/BlueZ-D--Bus-0082FC?style=flat-square&logo=bluetooth&logoColor=white)
[![CI](https://img.shields.io/github/actions/workflow/status/kayo-willian/bt-battery/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/kayo-willian/bt-battery/actions/workflows/ci.yml)
[![License: GPLv3](https://img.shields.io/badge/License-GPLv3-2563EB?style=flat-square)](LICENSE)

[![Leia em português](https://img.shields.io/badge/LEIA%20EM%20PORTUGU%C3%8AS-009C3B?style=for-the-badge)](pt-BR/README.md)

</div>

A GNOME Shell extension and Python CLI that display Bluetooth battery levels and send low-battery notifications.

| Component | Purpose |
| --- | --- |
| GNOME Shell extension | Top-bar indicator, battery percentage and notifications |
| Python CLI | Terminal output, JSON, continuous monitoring and optional background service |

## Installation

### Requirements

- Linux with BlueZ (`bluetoothd`) running.
- Python 3.10+ for the CLI, with system D-Bus Python bindings.
- GNOME Shell 46 for the extension; its metadata declares only version 46.
- GSettings schema compiler for installation and GNOME packaging tools for creating the ZIP.
- For desktop notifications from the CLI, PyGObject with libnotify or a working `notify-send` command and a desktop notification session.

Ubuntu 24.04 / Debian-style dependency example:

```bash
sudo apt update
sudo apt install -y python3-dbus python3-gi gir1.2-notify-0.7 libglib2.0-bin
```

Install the required tools for your own distribution if using another Linux environment. This fork has not validated a new Fedora installation or newer GNOME Shell versions.

### Install from source

Run as a regular user in a compatible GNOME session:

```bash
git clone https://github.com/kayo-willian/bt-battery.git
cd bt-battery
./install.sh
```

The installer checks dependencies, compiles GSettings schemas, replaces the existing extension at `~/.local/share/gnome-shell/extensions/bt-battery-monitor@local` with a symbolic link to the checkout, creates a CLI wrapper at `~/.local/bin/bt-battery` and attempts to enable the extension.

Keep the checkout in place. Back up any existing extension or wrapper at those paths before installation; the script replaces them. Do not run the installer with sudo. Make sure `~/.local/bin` is on your PATH.

If GNOME Shell does not recognize the newly linked extension under Wayland, log out and back in before running:

```bash
gnome-extensions enable bt-battery-monitor@local
```

### Install the CLI only

From the repository root, with system D-Bus bindings installed:

```bash
python3 -m venv --system-site-packages .venv
.venv/bin/python -m pip install .
.venv/bin/bt-battery --help
```

This keeps Python installation isolated while allowing access to the system bindings. The virtual environment does not automatically provide a command at `~/.local/bin/bt-battery`; the bundled systemd service expects that path. Use the virtual environment directly or configure the service yourself. Desktop notifications also require the dependencies listed above.

### Package and install the extension only

No release bundle was found in this fork when this documentation was updated. Build locally from a compatible GNOME environment instead:

```bash
./package.sh
gnome-extensions install dist/bt-battery-monitor@local.shell-extension.zip --force
gnome-extensions enable bt-battery-monitor@local
```

Log out and back in if needed. Choose either the source-linked extension or the ZIP installation; both use the same UUID. The packaging script writes its output to `dist/`.

### Uninstall

For the source installer:

```bash
./uninstall.sh
```

This disables and removes the optional user service, disables the extension, removes its installed link/directory and removes the CLI wrapper. It does not delete the checkout or reset GSettings.

For an extension-only ZIP installation:

```bash
gnome-extensions uninstall bt-battery-monitor@local
```

For the CLI virtual environment, uninstall with its pip or remove that dedicated environment.

## Usage

### GNOME Shell indicator

Hover over the headset icon to view the device name and battery level. Open the menu to show the percentage in the top bar, toggle notifications or request a refresh. The display and notification preferences persist through GSettings.

The interface currently uses Portuguese labels, including `Mostrar % na barra`, `Notificações de bateria` and `Atualizar agora`. Documentation translation does not change the application's interface language.

Connection and low-battery alerts use thresholds of 20%, 10% and 5%. Repeated alerts are suppressed until the corresponding threshold is cleared by charging or the device reconnects.

### CLI

The examples below assume the CLI command is available on PATH. If you installed the CLI in the virtual environment described above, use `.venv/bin/bt-battery` in place of `bt-battery` when running these examples from the repository root.

```bash
## List Bluetooth audio devices known to BlueZ
bt-battery

## Only connected audio devices
bt-battery --connected-only

## Include non-audio Bluetooth devices
bt-battery --all

## Continuous terminal monitoring with desktop notifications
bt-battery --watch --notify

## JSON output
bt-battery --json

## Change the polling interval in seconds
bt-battery --watch --interval 15

## Run in notification-only daemon mode
bt-battery --daemon
```

The default interval for watch/daemon mode is 10 seconds. JSON output includes device identifiers; redact Bluetooth addresses and other identifiers before sharing diagnostic output.

### Optional background service

For desktop notification monitoring without the GNOME extension, the bundled user service expects an executable at `~/.local/bin/bt-battery`. The source installer creates this wrapper.

```bash
mkdir -p ~/.config/systemd/user
cp systemd/bt-battery.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now bt-battery.service
```

The service runs `bt-battery --daemon --interval 15`. Avoid running it alongside the extension if you do not want duplicate notifications. Disable it with:

```bash
systemctl --user disable --now bt-battery.service
```

### Troubleshooting

- Verify that Bluetooth is enabled and the device is connected.
- If a device does not expose its battery level, the extension cannot display a percentage. The CLI also checks UPower when BlueZ does not report a battery.
- Check the device's battery reporting support, Bluetooth profile and BlueZ configuration. The original guide mentions BlueZ's experimental battery support and HFP/Battery Service as possible factors; no system configuration changes are required by this project.
- If the GNOME extension does not load, check the Shell version and follow the [installation guide](#installation).

## Technical reference

### Architecture

```mermaid
flowchart LR
    B["BlueZ / D-Bus"] --> E["GNOME Shell extension"]
    B --> P["Python monitor"]
    U["UPower / D-Bus"] --> P
    E --> G["Top-bar indicator and notifications"]
    P --> C["CLI / JSON"]
    P --> N["Desktop notifications"]
    S["Optional systemd user service"] --> C
```

The GNOME extension reads BlueZ `Device1` and `Battery1` objects and uses GSettings for preferences. It does not implement the CLI's UPower fallback.

The Python monitor reads BlueZ through the system D-Bus ObjectManager, prioritizes `org.bluez.Battery1.Percentage` and uses UPower battery values matched by Bluetooth address when available. It filters audio devices by icon by default. Missing battery data is represented as unavailable, not as zero.

The notifier tracks device connections and previously reported thresholds in memory. Charging above a threshold plus two percentage points clears that threshold; disconnecting or removing the device resets its notification state. The Python CLI uses libnotify or `notify-send` for notifications.

### Repository layout

| Path | Purpose |
| --- | --- |
| `bt_battery/` | Python CLI and monitor |
| `gnome-extension/` | GNOME Shell JavaScript, CSS, metadata and GSettings schema |
| `systemd/` | Optional user service |
| `tests/` | Python unit tests |
| `install.sh`, `uninstall.sh`, `package.sh` | Source installation, removal and extension packaging |
| `pyproject.toml` | Python package metadata and CLI entry point |
| `.github/workflows/ci.yml` | Automated tests and packaging workflow |
| `README.md` | Complete English documentation |
| `pt-BR/README.md` | Complete Brazilian Portuguese documentation |

Executable scripts remain in the repository root because they resolve paths from that location and are used by CI.

### Compatibility and limitations

- The extension metadata declares GNOME Shell 46 only.
- The Python package declares Python 3.10 or newer.
- Battery availability depends on the Bluetooth device and system services.
- The CLI can run without the GNOME extension; notifications need a suitable desktop session.
- The source code and application output still include Portuguese text. This documentation update does not change runtime behavior.
- The installer replaces the existing extension destination and CLI wrapper. See the [installation guide](#installation) before running it.

### Development and validation

Run the existing unit tests from the repository root:

```bash
python3 -m unittest discover -s tests -v
```

The four unit tests cover BlueZ audio filtering, UPower fallback, notification thresholds and duplicate suppression, and terminal table formatting.

The [CI workflow](https://github.com/kayo-willian/bt-battery/actions/workflows/ci.yml) is configured for Ubuntu 24.04 with Python 3.12. It runs the unit tests, installs GNOME packaging tools and builds the extension via `./package.sh`.

These checks are not a hardware compatibility test. The documentation updates did not include a new live Bluetooth, GNOME Shell or Fedora compatibility test. Consult the workflow results separately.

### Attribution and license

Original project: [Leo-Luz-code/bt-battery](https://github.com/Leo-Luz-code/bt-battery).

The original code and history are retained. This fork's bilingual README documentation was reorganized and translated with ChatGPT assistance. The existing [GNU GPL v3 license](LICENSE) is unchanged; package metadata declares GPL-3.0-or-later.
