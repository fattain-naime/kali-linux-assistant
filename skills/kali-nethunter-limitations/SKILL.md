---
name: kali-nethunter-limitations
description: Compares Kali NetHunter Rootless, NetHunter Lite, full NetHunter, and native or VM Kali, and explains exactly which capabilities fail without root or a custom kernel, with verified workarounds. Use when the user asks why a tool fails on Android, what NetHunter edition to choose, about monitor mode, HID, BadUSB, Bluetooth, systemd, modprobe, raw sockets, Docker, or the Android phantom-process signal 9 kill.
---

# NetHunter Editions: Capabilities and Limits

## The Three Editions

| Capability | Rootless | Lite | NetHunter (full) | Native / VM Kali |
| --- | --- | --- | --- | --- |
| Requires root | No | Yes (Magisk) | Yes | Yes (own kernel) |
| Custom kernel | No | No | Yes | Not needed |
| Kali CLI and packages | Yes | Yes | Yes | Yes |
| KeX (VNC) | Yes | Yes | Yes | Not needed |
| Metasploit without DB | Yes | Yes | Yes | Yes |
| Metasploit with DB | **No** | Yes | Yes | Yes |
| NetHunter App | **No** | Yes | Yes | n/a |
| Wi-Fi monitor mode + injection | **No** | **No** | Yes | Yes |
| HID / BadUSB attacks | **No** | **No** | Yes | Yes (with hardware) |
| Bluetooth arsenal (BT Arsenal) | **No** | **No** | Yes | Yes |
| CARsenal / EvilTwin | **No** | **No** | Yes | Yes |
| Raw sockets (`nmap -sS`) | **No** | Partial | Yes | Yes |
| systemd services | **No** | Partial | Partial | Yes |
| Kernel modules (`modprobe`) | **No** | **No** | Limited | Yes |
| Loop devices / Docker | **No** | **No** | Limited | Yes |

Rootless runs the Kali userland under **proot**, which emulates filesystem
root but not kernel privileges. Lite and full NetHunter run in a **chroot**
where the Android kernel is still the host kernel; only the full edition adds a
custom kernel that supports the wireless and HID attack paths.

## Limit 1: Raw Sockets and SYN Scans

`nmap -sS` (SYN scan) needs a raw socket, which proot cannot grant.

- Fails: `nmap -sS`, `nmap -sF`, `nmap -sN`, most `hping3` modes.
- Works: `nmap -sT` (TCP connect), `nmap -sU` is unreliable.

Workaround: use connect scans.

```bash
nmap -sT -Pn -p 1-1000 target
```

## Limit 2: Wi-Fi Monitor Mode and Frame Injection

Requires a custom kernel with the Kali wireless patches plus a supported
chipset. Rootless and Lite cannot enter monitor mode.

- Fails: `airmon-ng start wlan0`, `airodump-ng`, `reaver`, `wifite`.
- Works: none on Rootless/Lite.

Workaround: use an external Wi-Fi adapter with a full NetHunter kernel, or run
wireless attacks from a laptop or VM with USB passthrough.

## Limit 3: HID, BadUSB, and Bluetooth Attacks

USB gadget mode and the Bluetooth attack arsenal need kernel features that only
the full NetHunter kernel provides.

- Fails: HID keyboard injection, BadUSB, BT Arsenal, CARsenal, EvilTwin.
- Workaround: use external hardware (Flipper Zero, Teensy, Raspberry Pi Pico)
  or a rooted device running the full NetHunter kernel.

## Limit 4: systemd Services

proot has no init system. `systemctl` fails with
`System has not been booted with systemd`.

- Fails: `systemctl start postgresql`, `systemctl start ssh`.
- Workaround: start daemons directly.

```bash
sudo service postgresql start     # if the init script exists
sudo /usr/lib/postgresql/*/bin/pg_ctl start -D /var/lib/postgresql/*/main
```

## Limit 5: Kernel Modules (`modprobe`)

proot and chroot share the Android kernel, which usually lacks the module the
tool wants.

- Fails: `modprobe <module>`, `insmod`.
- Workaround: none in userspace; use a device with a custom kernel or a VM.

## Limit 6: Loop Devices and Docker

`losetup` and container runtimes need loop devices and namespaces that proot
cannot provide.

- Fails: `docker run`, `losetup -f image.img`, mounting ISOs.
- Workaround: extract images with `7z` or `binwalk`; run containers on a real
  Linux host.

## Limit 7: Android Phantom Process Kill (Signal 9)

Android 12+ caps child processes per app and kills the excess with **SIGKILL**
(`signal 9`). Cause, diagnosis, and fixes: see the *Android Signal 9* section of
the `kali-troubleshooting` skill.

## Limit 8: Storage and `/sdcard` Permissions

`/sdcard` is FUSE-emulated and rejects Unix ownership and special files, so
`chmod`, `chown`, and hard links fail. Fix: see the *`/sdcard` Permission Errors*
section of the `kali-troubleshooting` skill.

## Limit 9: KeX / VNC Session Issues

KeX needs a writable X session and a working DBus. Fix: see the *KeX / VNC and
DBus* section of the `kali-troubleshooting` skill.

## Choosing an Edition

- **No root, stock phone, learning** -> Rootless.
- **Rooted phone, no custom kernel, full tools** -> Lite.
- **Supported device, custom kernel, wireless/HID/BT** -> NetHunter full.
- **Maximum capability** -> native bare metal or VM.

## References

- NetHunter docs: <https://www.kali.org/docs/nethunter/>
- Rootless guide: <https://www.kali.org/docs/nethunter/nethunter-rootless/>
- KeX: <https://www.kali.org/docs/nethunter/nethunter-kex/>
- Troubleshooting: [kali-troubleshooting](../kali-troubleshooting/SKILL.md)