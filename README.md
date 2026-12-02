# Open Parsec for Linux

An experimental Linux host for Parsec clients, based on [Lowlat](https://github.com/nomi-san/lowlat). Includes a native GTK control panel inspired by [OpenParsec for iPadOS](https://github.com/hugeBlack/OpenParsec).

## What it does

- Capture the desktop through DRM/Vulkan and encode with hardware H.264 or HEVC.
- Show the local host, live status and connected clients; disconnect sessions.
- Configure host name, encoder, codec, frame rate, bitrate and display settings.
- Keep a GNOME panel indicator available when the window closes.
- Switch resolution through GNOME Mutter and remember DING desktop file positions.

This version uses Parsec services and requires a Parsec account. Use the official client for outgoing connections, friends and other computers. PipeWire capture, AV1 and special DING icons are not supported.

## Install

The guided installer targets **Ubuntu 24.04–26.x and Fedora on x86_64**, with a graphical session and systemd. GPU drivers must already provide Vulkan and a supported hardware encoder; on some AMD/Intel cards a freeworld driver is needed (see below). This is experimental: the installer accepts these distributions, but that does not establish compatibility with every GPU or desktop combination.

1. Download the [0.1.1 archive](https://github.com/cottarts/Open-Parsec-for-Linux/releases/download/v0.1.1/open-parsec-0.1.1-linux-x86_64.tar.gz) and [SHA256SUMS](SHA256SUMS) into the same directory.
2. Verify, extract and check the platform:

```sh
sha256sum -c SHA256SUMS
tar -xzf open-parsec-0.1.1-linux-x86_64.tar.gz
cd open-parsec-0.1.1
./install.sh --check
```

3. From a terminal in your desktop session, run `./install.sh` as your normal user. It asks for sudo when needed, installs dependencies and guides Parsec sign-in. Nothing starts at boot: launch **Open Parsec** from the application menu and use **Start hosting**. Binaries are included; a Rust compiler is not required for this archive.

The checksum detects changes or download corruption; it is not an independent proof of publisher identity. The installer does not enable desktop auto-login.

See [installation and troubleshooting](docs/INSTALL.md) before installation, and [security guidance](SECURITY.md) before sharing logs.

## Optional: hardware H.264/HEVC encoding (Fedora)

Fedora's stock Mesa may not expose H.264/HEVC **encode** on some AMD/Intel GPUs (notably RDNA4, which offers AV1 encode only). In that case every connection ends with `no encoder for codec=H264`. Enable the RPM Fusion freeworld repository and either rerun the installer with `./install.sh --freeworld` or install the driver directly:

```sh
sudo dnf install mesa-va-drivers-freeworld.x86_64
vainfo | grep -E 'H264.*EncSlice|HEVC.*EncSlice'   # should list encode entrypoints
sudo systemctl restart open-parsecd.service
```

This adds only the VA-API media driver; it does not replace the OpenGL/Vulkan drivers used by games, and it uses the same Mesa version as Fedora's packages, not an older one. Because it pins the Mesa version, it can briefly delay Mesa updates until RPM Fusion rebuilds it.

To revert:

```sh
sudo dnf remove mesa-va-drivers-freeworld
sudo dnf distro-sync
sudo systemctl restart open-parsecd.service
```

See [installation and troubleshooting](docs/INSTALL.md) for details.

## Per-app audio (optional)

Stream only chosen applications instead of the whole output: **Open Parsec → Audio**, enable **Stream only the apps selected below**, and tick the apps the guest should hear. Leave TeamSpeak unticked so the other end does not hear itself; the desk still hears the mix through a loopback. Uses a private `openparsec_mix` sink and is torn down on quit.

## Remote input (optional)

In **Sessions**, each connected client shows **Kbd**, **Mouse** and **Pad** switches. Unchecking one denies that input immediately; the client keeps receiving video and the desk keeps its own devices. Recheck it to allow control again. The switches show what the client asked for when it joined.

## Use and develop

Closing the interface keeps its indicator active. Quitting the interface stops hosting and removes the indicator. Use the launcher or the indicator's **Show Open Parsec** action to reopen the window.

**This repository distributes an archive.** The application source, bundled binaries and upstream documentation are inside it; cloning this repository alone does not create an application source checkout. After extracting, run these commands from `open-parsec-0.1.1`:

```sh
python3 apps/control/desktop_app.py
python3 -m unittest discover -s tests/openparsec
```

For a panel-only launch, add `--background`. The optional local web panel starts with `./open-parsec web --port 47990` and requires its terminal PIN. Read the archive's `README.lowlat.md` and `docs/` for architecture and source-build details.

Repository packaging checks, requiring only Python 3:

```sh
python3 scripts/verify_archive.py
python3 -m unittest discover -s tests
```

See [contributing](CONTRIBUTING.md) for safe reports and packaging changes.

See [0.1.1 changes and validation](CHANGELOG.md) and [Linux client decoder compatibility](docs/CLIENT-COMPATIBILITY.md).

## Licenses

Host and Linux application code: [MIT](LICENSE), with [upstream attribution and pinned commit](UPSTREAM.md). The unchanged iPadOS OpenParsec logo has a separate [GPL-3.0 notice](docs/LOGO-NOTICE.md) and [license](docs/LICENSE.GPL-3.0). The GTK interface contains no Swift source.

This project is independent of Parsec/Unity, Lowlat and the iPadOS client maintainers. Compatibility with Parsec services is not guaranteed.
