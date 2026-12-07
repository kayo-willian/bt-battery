# Installation

[Documentation](README.md) · [Português (Brasil)](../pt-BR/docs/instalacao.md)

## Requirements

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

## Install from source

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

## Install the CLI only

From the repository root, with system D-Bus bindings installed:

```bash
python3 -m venv --system-site-packages .venv
.venv/bin/python -m pip install .
.venv/bin/bt-battery --help
```

This keeps Python installation isolated while allowing access to the system bindings. The virtual environment does not automatically provide a command at `~/.local/bin/bt-battery`; the bundled systemd service expects that path. Use the virtual environment directly or configure the service yourself. Desktop notifications also require the dependencies listed above.

## Package and install the extension only

No release bundle was found in this fork when this documentation was updated. Build locally from a compatible GNOME environment instead:

```bash
./package.sh
gnome-extensions install dist/bt-battery-monitor@local.shell-extension.zip --force
gnome-extensions enable bt-battery-monitor@local
```

Log out and back in if needed. Choose either the source-linked extension or the ZIP installation; both use the same UUID. The packaging script writes its output to `dist/`.

## Uninstall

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
