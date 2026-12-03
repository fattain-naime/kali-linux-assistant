---
name: kali-install-update
description: Guides Kali Linux installation across bare metal, VM, WSL2, containers, ARM, and NetHunter, and covers rolling-release maintenance, APT sources, GPG keyring recovery, metapackages, and system health checks. Use when the user asks how to install Kali, how to update or upgrade it, how to fix APT sources or GPG keys, which metapackage to install, or how to run a health check.
---

# Installation, Updates, and System Health

## Install Paths

| Target | Method | Command / Source |
| --- | --- | --- |
| Bare metal | Write ISO to USB, boot, run installer | `sudo dd if=kali-linux-<version>-installer-amd64.iso of=/dev/sdX bs=4M status=progress` |
| VMware / VirtualBox | Import prebuilt VM image | <https://www.kali.org/get-kali/#kali-virtual-machines> |
| WSL2 | Store app or `wsl --import` | `wsl --install -d kali-linux` |
| Docker / Podman | Pull official image | `docker pull kalilinux/kali-rolling` |
| ARM (Pi, etc.) | Flash image, mount, chroot configure | <https://www.kali.org/get-kali/#kali-arm> |
| NetHunter Rootless | F-Droid/NetHunter Store app, no root | <https://www.kali.org/get-kali/#kali-mobile> |
| NetHunter Lite | Magisk root, no custom kernel | same |
| NetHunter (full) | Root + supported custom kernel | same |

Verify the ISO or image before use. Kali publishes SHA-256 sums and GPG
signatures on the download page; never skip verification.

## APT Sources (Modern Deb822 Format)

Kali 2023.1 and later use the deb822 `.sources` format. The canonical file is
`/etc/apt/sources.list.d/kali.sources`:

```
Types: deb
URIs: http://http.kali.org/kali
Suites: kali-rolling
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/kali-archive-keyring.gpg
```

Legacy one-line `/etc/apt/sources.list` entries are still parsed but are
deprecated. Do not add `kali-bleeding-edge`, Debian repositories, or third-party
PPAs to a Kali install; mixing suites is the fastest way to break the system.

## Rolling Update (Correct Order)

Never use `apt upgrade`. Use `full-upgrade` so that packages requiring
installation or removal are handled:

```bash
sudo apt update
sudo apt full-upgrade -y
```

If the kernel was updated, reboot before continuing. On WSL2, run
`wsl --shutdown` from Windows and restart the distro.

## GPG Keyring Recovery (No `apt-key`)

`apt-key` is deprecated and removed from modern Debian/Kali. The keyring lives
at `/usr/share/keyrings/kali-archive-keyring.gpg`. To repair a corrupted or
missing keyring, reinstall the archive keyring package:

```bash
sudo apt install --reinstall kali-archive-keyring
```

If APT itself refuses to run because of a bad signature, download the keyring
`.deb` from `https://archive.kali.org/` and install it as a local file:

```bash
sudo apt install ./kali-archive-keyring_<version>_all.deb
```

Never pipe a remote key into `apt-key add`; it is deprecated and removed.

## Metapackages

| Metapackage | Contents | Use for |
| --- | --- | --- |
| `kali-linux-core` | Minimal Kali base system | Minimal installs, NetHunter chroot |
| `kali-linux-default` | Core + the most common tools | Standard desktop install |
| `kali-linux-large` | Default + a large extra toolset | Workstations with disk to spare |
| `kali-linux-everything` | Every package in the archive | Rarely; tens of GB |
| `kali-tools-<name>` | One tool category | Targeted installs |

Category metapackages that exist in the current archive include
`kali-tools-information-gathering`, `kali-tools-vulnerability`,
`kali-tools-web`, `kali-tools-passwords`, `kali-tools-wireless`,
`kali-tools-802-11`, `kali-tools-bluetooth`, `kali-tools-reverse-engineering`,
`kali-tools-exploitation`, `kali-tools-sniffing-spoofing`,
`kali-tools-post-exploitation`, `kali-tools-forensics`,
`kali-tools-reporting`, `kali-tools-social-engineering`, `kali-tools-sdr`,
`kali-tools-rfid`, `kali-tools-voip`, `kali-tools-database`,
`kali-tools-fuzzing`, `kali-tools-gpu`, `kali-tools-crypto-stego`,
`kali-tools-hardware`, `kali-tools-windows-resources`, and `kali-tools-top10`.

Always confirm a name exists before installing:

```bash
apt-cache show kali-tools-passwords
sudo apt install kali-tools-passwords
```

## Health Check

Run these read-only checks first:

```bash
cat /etc/os-release                 # confirm kali-rolling
uname -m                            # architecture
df -h /                             # disk space
free -h                             # memory
cat /etc/apt/sources.list.d/*.sources  # sources sanity
getent hosts archive.kali.org       # DNS resolution
sudo apt update                     # repository reachability
apt list --upgradable               # pending upgrades
```

Then, if needed, `sudo apt full-upgrade -y`. Reboot when the kernel changed.

## Common Failure Signatures

- `Temporary failure resolving ...` -> DNS problem; see
  [kali-troubleshooting](../kali-troubleshooting/SKILL.md).
- `NO_PUBKEY` / `BADSIG` -> keyring problem; reinstall `kali-archive-keyring`.
- `dpkg was interrupted` -> `sudo dpkg --configure -a`.
- `held broken packages` -> inspect with `apt-get -s install <pkg>` first.

## References

- Official docs: <https://www.kali.org/docs/>
- APT sources: <https://www.kali.org/docs/general-use/kali-apt-sources/>
- NetHunter install: [kali-nethunter-limitations](../kali-nethunter-limitations/SKILL.md)
- Deep tool reference: [kali-tools-index](../kali-tools-index/SKILL.md)