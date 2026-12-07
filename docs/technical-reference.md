# Technical reference

[Documentation](README.md) · [Português (Brasil)](../pt-BR/docs/referencia-tecnica.md)

## Architecture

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

## Repository layout

| Path | Purpose |
| --- | --- |
| `bt_battery/` | Python CLI and monitor |
| `gnome-extension/` | GNOME Shell JavaScript, CSS, metadata and GSettings schema |
| `systemd/` | Optional user service |
| `tests/` | Python unit tests |
| `install.sh`, `uninstall.sh`, `package.sh` | Source installation, removal and extension packaging |
| `pyproject.toml` | Python package metadata and CLI entry point |
| `.github/workflows/ci.yml` | Automated tests and packaging workflow |
| `docs/` | English documentation |
| `pt-BR/` | Brazilian Portuguese README and documentation |

Executable scripts remain in the repository root because they resolve paths from that location and are used by CI.

## Compatibility and limitations

- The extension metadata declares GNOME Shell 46 only.
- The Python package declares Python 3.10 or newer.
- Battery availability depends on the Bluetooth device and system services.
- The CLI can run without the GNOME extension; notifications need a suitable desktop session.
- The source code and application output still include Portuguese text. This documentation update does not change runtime behavior.
- The installer replaces the existing extension destination and CLI wrapper. See the [installation guide](installation.md) before running it.

## Development and validation

Run the existing unit tests from the repository root:

```bash
python3 -m unittest discover -s tests -v
```

The four unit tests cover BlueZ audio filtering, UPower fallback, notification thresholds and duplicate suppression, and terminal table formatting.

The [CI workflow](https://github.com/kayo-willian/bt-battery/actions/workflows/ci.yml) is configured for Ubuntu 24.04 with Python 3.12. It runs the unit tests, installs GNOME packaging tools and builds the extension via `./package.sh`.

These checks are not a hardware compatibility test. The documentation reorganization did not include a new live Bluetooth, GNOME Shell or Fedora compatibility test. Consult the workflow results separately.

## Attribution and license

Original project: [Leo-Luz-code/bt-battery](https://github.com/Leo-Luz-code/bt-battery).

The original code and history are retained. This fork's documentation was reorganized and translated with ChatGPT assistance. The existing [GNU GPL v3 license](../LICENSE) is unchanged; package metadata declares GPL-3.0-or-later.
