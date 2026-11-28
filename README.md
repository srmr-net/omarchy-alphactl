# omarchy-alphactl

Omarchy shell bar widget for controlling the **Alienware Alpha R1 (ASM100)** front LED zones and brightness through [`alphactl`](https://github.com/srmr-net/alphactl).

Licensed under the [MIT License](LICENSE).

## Prerequisites

This plugin is a UI front end for `alphactl` and requires external host setup before it can control hardware:

1. An **Alienware Alpha R1 (ASM100)** exposing the Linux `alienware-wmi` sysfs interface.
2. [`alphactl` and `alphactld`](https://github.com/srmr-net/alphactl) installed and enabled (`alphactld.socket`), with `alphactl` available in `PATH`.
3. Your desktop user added to the `alphactl` group (log out and back in so the running `omarchy-shell` session inherits group access to `/run/alphactl/control.sock`).
4. Omarchy's Quickshell-based shell with `qs.Ui`.

## Installation

Install and enable directly from Git:

```sh
omarchy plugin add https://github.com/srmr-net/omarchy-alphactl.git --enable
```

To update later:

```sh
omarchy plugin update io.github.srmr-net.alphactl
```

## Removal

```sh
omarchy plugin disable io.github.srmr-net.alphactl
omarchy plugin remove io.github.srmr-net.alphactl
```

If you used **Save setup**, you can also remove `~/.config/alphactl-plugin.ini`.

## Usage

- **Bar button (`α`)**: Left-click to toggle the panel, middle-click to refresh status, or scroll to adjust LED brightness (`0–15`). The glyph dims when `alphactld` is unavailable.
- **Brightness**: Drag or scroll the slider (or use `h`/`l` / `Left`/`Right` with the keyboard cursor on the slider). Brightness `0` turns LEDs off.
- **LED zones**: Displays kernel-cached readback swatches and hex values for `Zone 00` and `Zone 01` (`—` when readback is unavailable).
- **Shared or independent mode**: Toggle **Use same colour for both zones** to control both zones together or configure `Zone 00` and `Zone 01` separately.
- **Colour selection**: Pick from Omarchy theme roles (Accent, Foreground, Background, Urgent, Muted — which automatically follow live theme switches), quick colour swatches, or **Custom RGB** (`RRGGBB` / `#RRGGBB`).
- **Save setup**: Saves brightness, shared/independent mode, and all three selectors to `~/.config/alphactl-plugin.ini` and reapplies them when `omarchy-shell` starts or reloads the plugin. Theme choices resolve against the active theme on startup.
- **Keyboard navigation**: Use `j`/`k` or `Up`/`Down` to move between sections, `h`/`l` or `Left`/`Right` on brightness, `Enter`/`Space` to toggle or open selectors, `Tab`/`Shift+Tab` to switch adjacent bar panels, and `Esc` to close.

## Limitations

- LED readback reflects the kernel driver's cached state rather than a hardware measurement.
- Accepted sysfs writes do not guarantee firmware success on all driver versions; visually verify LEDs after changes.
- HDMI input switching is intentionally kept in the `alphactl` CLI / Hyprland keybindings (see [`alphactl`](https://github.com/srmr-net/alphactl)) so switching back to Linux output never requires seeing the desktop.

## Validation

```sh
omarchy plugin validate .
```
