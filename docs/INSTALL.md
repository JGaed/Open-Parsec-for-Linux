# Installation and troubleshooting

Follow the [README](../README.md#install) to download and verify the archive. Run installer commands from the extracted `open-parsec-0.1.0` directory, as a normal user in an active graphical session.

## Before installing

```sh
./install.sh --check
```

This check reports platform and bundled-binary availability without installing dependencies or changing services. It is not a full GPU or streaming test. The installer requires Ubuntu 24.04–26.x or Fedora, x86_64, sudo, apt or dnf, systemd, Python 3 and a desktop D-Bus session. Other distributions need manual adaptation.

The installation uses system-wide paths and sudo: it installs packages and helpers, stores host configuration under `/etc/openparsec`, installs `open-parsecd.service` and a per-user session service, and adds desktop integration. Nothing is enabled at boot: launch **Open Parsec** from the application menu and use **Start hosting**. Sign-in happens in a terminal. Do not run the complete installer as root or from a headless SSH session.

Keep your existing GPU drivers. Vulkan and hardware encoding must work on the host. GNOME display-mode integration relies on Mutter; custom EDID installation is outside this guide. Remote access still depends on the host being awake and network connectivity.

## Hardware H.264/HEVC encoding on Fedora (optional)

Fedora's stock Mesa may not expose H.264 or HEVC **encode** on some AMD/Intel GPUs. On RDNA4 cards such as the RX 9070 XT only AV1 encode is available, and this version implements neither AV1 nor a software encoder, so a connection ends with `no encoder for codec=H264` (reason `-15110`). NVIDIA's NVENC is unaffected and does not need this step.

RPM Fusion's freeworld Mesa build adds the H.264/HEVC encode codecs. Enable the RPM Fusion freeworld repository first, then either rerun the installer with the opt-in flag:

```sh
./install.sh --freeworld
```

or install the driver directly (this is the lighter option if the host is already installed):

```sh
sudo dnf install mesa-va-drivers-freeworld.x86_64
```

Verify that encode entrypoints are now reported:

```sh
vainfo | grep -E 'H264.*EncSlice|HEVC.*EncSlice'
```

Restart the host, then reconnect:

```sh
sudo systemctl restart open-parsecd.service
```

**What it changes.** The freeworld package provides only the VA-API media driver (`/usr/lib64/dri-freeworld/radeonsi_drv_video.so`) and its own copy of `libgallium`. It does not replace the OpenGL (`radeonsi_dri.so`) or Vulkan (`libvulkan_radeon.so`) drivers games use, and VA-API is not in the rendering path. It is built from the same Mesa source and version as Fedora's packages, not an older driver.

**The tradeoff.** The package pins the exact Mesa version (`mesa-filesystem = <version>`). When Fedora publishes a new Mesa, the package can hold Mesa back until RPM Fusion rebuilds freeworld, usually within a few days. That delays Mesa updates for that window; it does not reduce game performance.

**How to revert.** Remove the package to return to Fedora's stock driver:

```sh
sudo dnf remove mesa-va-drivers-freeworld
sudo dnf distro-sync        # optional: pull Mesa to Fedora's current version
sudo systemctl restart open-parsecd.service
```

After removal, `vainfo` no longer lists H.264/HEVC encode and this host cannot hardware-encode those codecs again. Games are unaffected either way. Uninstalling the application does not remove this driver, because you installed it separately.

## Per-app audio (optional)

By default the host captures the whole default output, so a voice call playing there is streamed back to the guest and they hear themselves. Open **Open Parsec** → **Audio**, enable **Stream only the apps selected below**, and tick the applications to stream. Unticked applications stay on the physical output and are not sent; the desk still hears the mix through a loopback. A trailing process id is ignored, so `TeamSpeak [3521]` is remembered as `TeamSpeak`. The private `openparsec_mix` sink and its loopback are created when the app starts and removed on quit. Leave the mode off when the guest should hear every sound.

## Remote input (optional)

In **Sessions**, each connected client shows **Kbd**, **Mouse** and **Pad** switches. Unchecking one denies that input immediately; the client keeps receiving video and the desk keeps its own devices. Recheck it to allow control again. The switches show what the client asked for when it joined.

## Diagnose without changing configuration

```sh
systemctl status open-parsecd.service --no-pager
systemctl --user status open-parsec-session.service --no-pager
open-parsec doctor
```

For recent service messages:

```sh
journalctl -u open-parsecd.service -n 100 --no-pager
journalctl --user -u open-parsec-session.service -n 100 --no-pager
```

Inspect output locally before sharing: remove tokens, account details, hostnames, IP addresses and personal paths. Never upload `/etc/openparsec/session.env` or an unfiltered configuration directory.

If sign-in expired, rerun `sudo open-parsec-login --install` from a terminal. This changes saved authentication; only do it when authentication is the problem. Closing the panel window keeps hosting; quitting from the tray stops hosting and the session helper.

## Remove the application

These commands modify the installation. Run them from the extracted archive only when you intend to uninstall:

```sh
sudo sh scripts/uninstall-openparsec.sh
systemctl --user disable --now open-parsec-session.service
rm -f ~/.config/autostart/org.openparsec.Desktop.desktop
```

Configuration and authentication files may remain under `/etc/openparsec` and `~/.config/openparsec`. Review them before removing them separately. Uninstalling the application does not revoke a session on Parsec's servers.

## Source builds

Source is included in the archive. Read its `README.lowlat.md`, `Cargo.toml`, `rust-toolchain.toml` and `scripts/build-openparsec.sh` before building. A source build needs Rust and native build dependencies; the bundled binary installation does not.
