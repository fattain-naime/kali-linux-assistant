---
name: kali-ecosystem-skills
description: Covers the wider Kali ecosystem utilities and advanced workflows including kali-tweaks, Win-KeX, NetHunter KeX, Kali Undercover, Kali Autopilot, live-build custom ISOs, ARM images, WSL2, containers, and cloud images, plus authorization rules. Use when the user asks about Kali utilities beyond the core tools, custom ISO building, desktop setup, or how to stay within legal scope.
---

# Kali Ecosystem and Advanced Workflows

## Official Utilities

| Utility | Package / command | Purpose |
| --- | --- | --- |
| Kali Tweaks | `kali-tweaks` | GUI for metapackages, kernels, repos, boot settings |
| Win-KeX | `kali-win-kex` | Seamless Kali GUI inside Windows via WSL2 |
| NetHunter KeX | `kex` | VNC-based Kali desktop on Android |
| Kali Undercover | `kali-undercover` | Toggles a Windows 11 look-alike desktop |
| Kali Autopilot | `kali-autopilot` | Guided setup wizard for common tasks |
| Kali Documentation | `kali-docs` | Local copy of the docs |
| Kali Wallpapers | `kali-wallpapers` | Official wallpapers |

Verify before installing:

```bash
apt-cache show kali-tweaks
sudo apt install kali-tweaks
```

## kali-tweaks

A graphical front end for the most common administrative tasks: installing
metapackages, switching kernels, changing APT mirrors, configuring bootloader
splash, and managing the desktop. Launch from the menu or with
`sudo kali-tweaks`.

## Win-KeX (WSL2)

Win-KeX provides a seamless desktop for Kali on Windows 11 (and WSL2 on
Windows 10).

```bash
sudo apt install kali-win-kex
kex --win          # seamless mode
kex --sl           # window mode
kex --esm          # enhanced session mode
kex --stop
```

Requirements: WSL2 enabled, Windows 11 recommended, and a current WSL kernel.

## NetHunter KeX

KeX runs a full Kali desktop on Android over VNC.

```bash
sudo apt install kali-nethunter-kex
kex init
kex start
kex vncserver
kex stop
```

KeX works on all three NetHunter editions; it does not need a custom kernel.

## Kali Undercover

Toggles a Windows 11-style desktop so the machine does not look like a pentest
box in public.

```bash
sudo apt install kali-undercover
kali-undercover
```

Run it again to restore the Kali theme.

## Kali Autopilot

A guided wizard that walks through common setup and task flows. Useful for new
users and for repeatable lab builds.

```bash
sudo apt install kali-autopilot
sudo kali-autopilot
```

## Custom ISOs with live-build

Kali documents a live-build workflow for producing custom ISOs. It requires a
build host with `live-build` and the Kali build scripts, and it is not
supported on NetHunter or in containers.

```bash
sudo apt install live-build
# Follow the official live-build guide before running any build
```

Official guide: <https://www.kali.org/docs/development/live-build-a-custom-kali-iso/>

## ARM Images

ARM images target Raspberry Pi, Pinebook Pro, and similar boards. Flash, mount
the root filesystem, and configure before first boot.

```bash
sudo dd if=kali-linux-<version>-raspberry-pi-arm64.img of=/dev/sdX bs=4M status=progress
```

Official images: <https://www.kali.org/get-kali/#kali-arm>

## Containers

The official image is minimal and has no kernel, no systemd, and no wireless.

```bash
docker pull kalilinux/kali-rolling
docker run --rm -it kalilinux/kali-rolling /bin/bash
```

Use containers for tool testing and CI, not for wireless or forensics.

## Cloud

Official images exist for AWS, Azure, and GCP. Harden the default credentials
immediately after first boot and restrict security groups to your source IPs.

## Legal and Ethical Rules

- Only test systems you own or have **explicit written authorization** to test.
- Keep the authorization document with the engagement records.
- Respect the agreed scope: hosts, time window, and techniques.
- Do not exfiltrate, alter, or destroy data beyond what the engagement allows.
- Stop immediately if you encounter systems outside scope.
- Follow applicable law in your jurisdiction; unauthorized access is a crime in
  most countries.

## References

- Tool lookup: [kali-tools-index](../kali-tools-index/SKILL.md)
- Platform limits: [kali-nethunter-limitations](../kali-nethunter-limitations/SKILL.md)
- Fixes: [kali-troubleshooting](../kali-troubleshooting/SKILL.md)
- Official site: <https://www.kali.org/>