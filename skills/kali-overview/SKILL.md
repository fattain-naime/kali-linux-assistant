---
name: kali-overview
description: Explains the Kali Linux architecture, rolling-release model, security model, kernel patches, and every official platform (bare metal, VM, WSL2, containers, cloud, ARM, NetHunter). Use when the user asks what Kali Linux is, how it is built, which edition or platform to choose, why Kali differs from Debian, or how the default non-root user works.
---

# Kali Linux Overview

## What Kali Is

Kali Linux is a Debian-derived distribution built for offensive security, digital
forensics, and security testing. It is a **rolling release**: there are no
version upgrades in the Debian stable sense. Instead, packages are rebuilt
continuously from Debian Testing plus Kali-specific patches, and point releases
are snapshots for installers and images, not upgrade targets.

## Architecture at a Glance

| Property | Value |
| --- | --- |
| Base | Debian Testing |
| Release model | Rolling (`kali-rolling`) |
| Default archive suite | `kali-rolling` |
| Architectures | `amd64`, `arm64`, `armhf`, `i386` (limited) |
| Default desktop (installer) | Xfce |
| Optional desktops | GNOME, KDE Plasma, LXDE, MATE, Cinnamon, i3 |
| Init system | systemd (on bare metal, VM, WSL2 with systemd enabled) |

## Kernel and Wireless Patches

Kali ships a kernel with out-of-tree patches that upstream Debian does not
carry. The most important are the **Wi-Fi injection** patches, which enable
monitor mode and packet injection on many chipsets. This is why "Kali kernel"
and "Debian kernel" are not interchangeable for wireless work. The kernel also
carries configuration options tuned for live-boot forensics and for running in
virtual machines.

Verify your kernel and configuration:

```bash
uname -r
cat /etc/os-release
apt-cache policy kali-linux-core
```

## The Security Model: Non-Root by Default

Since 2020, Kali's default install creates an unprivileged user (historically
`kali`, or the name chosen at install time) and uses `sudo` for privileged
actions. The `root` account is not used for the desktop session. This mirrors
modern Debian practice and limits the blast radius of a compromised tool.

Consequences to remember:

- Tools that need raw sockets or interface control require `sudo`.
- Graphical applications should not be run as root; use `sudo` only for the
  specific privileged operation.
- On NetHunter Rootless, the proot environment gives an apparent root inside
  the chroot while the Android host remains unprivileged. See
  [kali-nethunter-limitations](../kali-nethunter-limitations/SKILL.md).

## Official Platforms

| Platform | What it is | Notes |
| --- | --- | --- |
| Bare metal installer | Bootable ISO writing to disk | Full hardware support, custom kernel |
| Virtual machine images | Prebuilt VMware/VirtualBox/Parallels/QEMU images | `kali-linux-<year>.<n>-vmware-amd64` etc. |
| WSL2 | Microsoft Store app or rootfs import | Requires Windows 11, or Windows 10 with WSL2 enabled |
| Containers | Official `kalilinux/kali-rolling` Docker/Podman image | No kernel, no systemd, no wireless |
| Cloud | Official AMIs and images | AWS, Azure, GCP |
| ARM | Images for Raspberry Pi, Pinebook Pro, etc. | `kali.org/arm-images/` |
| NetHunter | Android penetration testing platform | Rootless, Lite, and full (custom kernel) |

## Choose the Right Platform

- **Full toolset, wireless, forensics** -> bare metal or VM with USB passthrough.
- **Light Linux shell on Windows** -> WSL2.
- **CI or reproducible tooling** -> container image.
- **Android device testing** -> NetHunter; see the limitations skill for which
  attacks survive without a custom kernel.

## Legal and Ethical Boundary

Kali is a toolset, not a license to test systems you do not own. Only run
scans, exploits, or credential attacks against systems you have **explicit
written authorization** to test. Unauthorized use may violate computer misuse
laws in your jurisdiction.

## References

- Platform choice and capability matrix:
  [kali-nethunter-limitations](../kali-nethunter-limitations/SKILL.md)
- Installing and updating: [kali-install-update](../kali-install-update/SKILL.md)
- Tool discovery: [kali-tools-index](../kali-tools-index/SKILL.md)
- Official site: <https://www.kali.org/>