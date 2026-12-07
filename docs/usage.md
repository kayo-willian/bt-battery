# Usage

[Documentation](README.md) · [Português (Brasil)](../pt-BR/docs/utilizacao.md)

## GNOME Shell indicator

Hover over the headset icon to view the device name and battery level. Open the menu to show the percentage in the top bar, toggle notifications or request a refresh. The display and notification preferences persist through GSettings.

The interface currently uses Portuguese labels, including `Mostrar % na barra`, `Notificações de bateria` and `Atualizar agora`. Documentation translation does not change the application's interface language.

Connection and low-battery alerts use thresholds of 20%, 10% and 5%. Repeated alerts are suppressed until the corresponding threshold is cleared by charging or the device reconnects.

## CLI

The examples below assume the CLI command is available on PATH.

```bash
# List Bluetooth audio devices known to BlueZ
bt-battery

# Only connected audio devices
bt-battery --connected-only

# Include non-audio Bluetooth devices
bt-battery --all

# Continuous terminal monitoring with desktop notifications
bt-battery --watch --notify

# JSON output
bt-battery --json

# Change the polling interval in seconds
bt-battery --watch --interval 15

# Run in notification-only daemon mode
bt-battery --daemon
```

The default interval for watch/daemon mode is 10 seconds. JSON output includes device identifiers; redact Bluetooth addresses and other identifiers before sharing diagnostic output.

## Optional background service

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

## Troubleshooting

- Verify that Bluetooth is enabled and the device is connected.
- If a device does not expose its battery level, the extension cannot display a percentage. The CLI also checks UPower when BlueZ does not report a battery.
- Check the device's battery reporting support, Bluetooth profile and BlueZ configuration. The original guide mentions BlueZ's experimental battery support and HFP/Battery Service as possible factors; no system configuration changes are required by this project.
- If the GNOME extension does not load, check the Shell version and follow the [installation guide](installation.md).
