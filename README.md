# omarchy-alphactl

Omarchy shell bar widget for controlling the **Alienware Alpha R1 (ASM100)** front LED zones and brightness through [`alphactl v0.2.0`](https://github.com/srmr-net/alphactl/releases/tag/v0.2.0).

Licensed under the [MIT License](LICENSE).

## Prerequisites & Pinned Dependency

This plugin is a UI front end for `alphactl` and requires external host setup before it can control hardware:

- **Hardware**: Alienware Alpha R1 (ASM100) exposing the Linux `alienware-wmi` sysfs interface.
- **Shell**: Omarchy's Quickshell-based shell with `qs.Ui`.
- **Supported `alphactl` release**:
  - **Release**: [`v0.2.0`](https://github.com/srmr-net/alphactl/releases/tag/v0.2.0)
  - **Commit**: [`d7cf7bb945f0ecf8e2b5e4f62a70962a91e9b1b8`](https://github.com/srmr-net/alphactl/tree/d7cf7bb945f0ecf8e2b5e4f62a70962a91e9b1b8)
  - **Arch / Omarchy package**: `alphactl-0.2.0-1-x86_64.pkg.tar.zst`
  - **Package SHA-256**: `8c2d9df21d6029e3127fa678fde563396d55842b732e49f78c2886b622ce8d1b`
  - **Expected executable path**: `/usr/bin/alphactl` (root-owned system binary; `PATH` is never searched)
  - **Runtime compatibility check**: `/usr/bin/alphactl --json version` must report `{"version":"0.2.0","api":1}`. If `/usr/bin/alphactl` is absent, fails to execute, or reports any other version/API, the plugin **fails closed**: controls stay disabled, no hardware mutations are executed, and saved startup setups are not replayed.

### Installing and verifying `alphactl v0.2.0` (Arch / Omarchy)

Download the package, stage a root-owned (`0700` / `0600`) copy, verify its SHA-256 digest on that root-owned copy, and install those exact verified bytes only if verification succeeds:

```sh
curl -fsSLO "https://github.com/srmr-net/alphactl/releases/download/v0.2.0/alphactl-0.2.0-1-x86_64.pkg.tar.zst" &&
sudo bash -euo pipefail -c '
  dir="$(mktemp -d /tmp/alphactl-install.XXXXXX)"
  cleanup() { rm -rf -- "$dir"; }
  trap cleanup EXIT
  pkg="$dir/alphactl-0.2.0-1-x86_64.pkg.tar.zst"
  install -o root -g root -m 0600 -- "$1" "$pkg"
  printf "%s  %s\n" \
    "8c2d9df21d6029e3127fa678fde563396d55842b732e49f78c2886b622ce8d1b" \
    "$pkg" | sha256sum -c -
  pacman -U -- "$pkg"
  usermod -aG alphactl "$2"
  systemctl enable --now alphactld.socket
' _ ./alphactl-0.2.0-1-x86_64.pkg.tar.zst "$USER"
```

If you have the GitHub CLI (`gh`) installed and also want to verify cryptographic SLSA build provenance on the same root-owned staged file (running `gh` unprivileged as `"$USER"`) before installing:

```sh
curl -fsSLO "https://github.com/srmr-net/alphactl/releases/download/v0.2.0/alphactl-0.2.0-1-x86_64.pkg.tar.zst" &&
sudo bash -euo pipefail -c '
  dir="$(mktemp -d /tmp/alphactl-install.XXXXXX)"
  cleanup() { rm -rf -- "$dir"; }
  trap cleanup EXIT
  chmod 0755 "$dir"
  pkg="$dir/alphactl-0.2.0-1-x86_64.pkg.tar.zst"
  install -o root -g root -m 0644 -- "$1" "$pkg"
  printf "%s  %s\n" \
    "8c2d9df21d6029e3127fa678fde563396d55842b732e49f78c2886b622ce8d1b" \
    "$pkg" | sha256sum -c -
  sudo -u "$2" -- gh attestation verify "$pkg" --repo srmr-net/alphactl
  pacman -U -- "$pkg"
  usermod -aG alphactl "$2"
  systemctl enable --now alphactld.socket
' _ ./alphactl-0.2.0-1-x86_64.pkg.tar.zst "$USER"
```

Log out completely and back in so the running `omarchy-shell` session inherits `alphactl` group access to `/run/alphactl/control.sock`, then verify:

```sh
/usr/bin/alphactl --json version
/usr/bin/alphactl status
```

Other `v0.2.0` release artifact digests (from [`SHA256SUMS`](https://github.com/srmr-net/alphactl/releases/download/v0.2.0/SHA256SUMS), also attested via GitHub build provenance):

| Artifact | SHA-256 |
| --- | --- |
| `alphactl-0.2.0-1-x86_64.pkg.tar.zst` | `8c2d9df21d6029e3127fa678fde563396d55842b732e49f78c2886b622ce8d1b` |
| `alphactl_0.2.0-1_amd64.deb` | `1a62bf7e67b744f9dd805604bb010b7f2cd82f2176b04face9fa42bec1b0d2ee` |
| `alphactl-0.2.0-1.x86_64.rpm` | `7b3c8954ac9d22c26a4ab1d219fab4982fece97c1e7e68bcd7f21d08837c5cb0` |
| `alphactl-0.2.0-linux-amd64.tar.gz` | `1c58460899b63cf93d2e0a88fb9bc14dc2c4dd3051d1712f15b2314e601a10ff` |

## Installation

Install and enable the Omarchy plugin directly from Git:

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

- **Bar button (`α`)**: Left-click to toggle the panel, middle-click to refresh status, or scroll to adjust LED brightness (`0–15`). The glyph dims when `alphactl` is missing/unsupported or `alphactld` is unavailable.
- **Brightness**: Drag or scroll the slider (or use `h`/`l` / `Left`/`Right` with the keyboard cursor on the slider). Brightness `0` turns LEDs off.
- **LED zones**: Displays kernel-cached readback swatches and hex values for `Zone 00` and `Zone 01` (`—` when readback is unavailable).
- **Shared or independent mode**: Toggle **Use same colour for both zones** to control both zones together or configure `Zone 00` and `Zone 01` separately.
- **Colour selection**: Pick from Omarchy theme roles (Accent, Foreground, Background, Urgent, Muted — which automatically follow live theme switches), quick colour swatches, or **Custom RGB** (`RRGGBB` / `#RRGGBB`).
- **Save setup**: Saves brightness, shared/independent mode, and all three selectors to `~/.config/alphactl-plugin.ini` and reapplies them when `omarchy-shell` starts or reloads the plugin (only after `/usr/bin/alphactl` passes the `0.2.0` / API `1` compatibility check). Theme choices resolve against the active theme on startup.
- **Keyboard navigation**: Use `j`/`k` or `Up`/`Down` to move between sections, `h`/`l` or `Left`/`Right` on brightness, `Enter`/`Space` to toggle or open selectors, `Tab`/`Shift+Tab` to switch adjacent bar panels, and `Esc` to close.

## Limitations

- LED readback reflects the kernel driver's cached state rather than a hardware measurement.
- Accepted sysfs writes do not guarantee firmware success on all driver versions; visually verify LEDs after changes.
- HDMI input switching is intentionally kept in the `alphactl` CLI / Hyprland keybindings (see [`alphactl v0.2.0`](https://github.com/srmr-net/alphactl/tree/v0.2.0)) so switching back to Linux output never requires seeing the desktop.

## Validation

```sh
omarchy plugin validate .
```
