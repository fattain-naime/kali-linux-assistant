---
name: kali-troubleshooting
description: Provides step-by-step fixes for common Kali Linux and NetHunter failures including DNS resolution, GPG and signature errors, broken dpkg or apt state, Android signal 9 phantom process kills, KeX VNC and DBus problems, sdcard permissions, and slow mirrors. Use when the user reports an error, a failed command, or a broken package state.
---

# Troubleshooting Kali Linux and NetHunter

## Triage Order

1. Read the exact error text; do not guess.
2. Classify: network, package, permission, kernel, or session.
3. Apply the matching fix below.
4. Re-run the failing command to confirm.

## DNS Resolution Failure

Symptom: `Temporary failure resolving archive.kali.org`.

```bash
# 1. Test raw connectivity
ping -c 2 1.1.1.1

# 2. Inspect the resolver
cat /etc/resolv.conf

# 3. Repair the resolver
echo 'nameserver 9.9.9.9' | sudo tee /etc/resolv.conf
echo 'nameserver 1.1.1.1' | sudo tee -a /etc/resolv.conf

# 4. Retest
getent hosts archive.kali.org
```

On WSL2, a stale `/etc/resolv.conf` is common. Add to `/etc/wsl.conf`:

```
[network]
generateResolvConf = false
```

then `wsl --shutdown` from Windows.

## GPG / Signature Errors

Symptoms: `NO_PUBKEY`, `BADSIG`, `The following signatures couldn't be verified`.

```bash
# 1. Reinstall the archive keyring
sudo apt install --reinstall kali-archive-keyring

# 2. If apt itself is blocked, download the .deb and install it as a local file
sudo apt install ./kali-archive-keyring_<version>_all.deb

# 3. Verify the keyring is present
ls -l /usr/share/keyrings/kali-archive-keyring.gpg
```

Never use `apt-key add`; it is deprecated and removed.

This is the canonical keyring-recovery procedure; `kali-install-update` covers
the same ground at install time.

## Broken dpkg / apt State

Symptoms: `dpkg was interrupted`, `E: dpkg was interrupted, you must manually run
'dpkg --configure -a'`.

```bash
sudo dpkg --configure -a
sudo apt -f install
sudo apt update
```

If a package is unpacked but unconfigured and blocks others:

```bash
sudo apt install --reinstall <package>
sudo dpkg --remove --force-remove-reinstreq <package>   # last resort
```

## Held or Broken Packages

```bash
# Preview without changing anything
sudo apt-get -s install <package>

# See held packages
apt-mark showhold
sudo apt-mark unhold <package>
```

## Android Signal 9 (Phantom Process) Kill

Symptom: `Killed`, `signal 9`, or a build that dies midway on Android 12+.

Android 12+ limits the number of child processes per app. When the limit is
exceeded the OS kills processes with **SIGKILL**. Long builds, multithreaded
`nmap`, and Metasploit are common triggers.

```bash
# Confirm the limit
cat /proc/sys/kernel/threads-max

# Reduce concurrency instead of raising the cap
nmap -T2 --max-parallelism 4 -sT target
make -j2
```

On rooted devices with the sysctl present:

```bash
su -c 'echo 4096 > /sys/kernel/phantom_processes_limit'
```

Also disable phantom process killing in Android Developer Options if available.
This limit applies to NetHunter Rootless and Lite; only the full NetHunter
edition avoids it by running a custom kernel.

## KeX / VNC and DBus

KeX needs a writable X session and a working DBus. If `kex` fails:

```bash
kex stop
kex kill
kex start --sound-disable
kex vncserver
```

If DBus errors appear:

```bash
eval "$(dbus-launch --sh-syntax)"
```

If the VNC port is already in use:

```bash
kex kill
vncserver -kill :1
kex start
```

## `/sdcard` Permission Errors

Symptom: `Permission denied` or `Operation not permitted` on `/sdcard`.

`/sdcard` is FUSE-emulated and does not support Unix ownership, permissions, or
special files, so `chmod`, `chown`, and hard links fail. Work in the chroot:

```bash
export HOME=/root
mkdir -p /root/work && cd /root/work
```

or use `/data/local/tmp` on the Android side.

## Slow or Broken Mirror

```bash
# Test the default mirror
curl -sI http://http.kali.org/kali/dists/kali-rolling/Release | head -3

# Switch to a mirror near you by editing the URI in
# /etc/apt/sources.list.d/kali.sources, then:
sudo apt update
```

Use `https://` in the URI where the mirror supports it.

## Repository Index Corruption

```bash
sudo rm -rf /var/lib/apt/lists/*
sudo apt update
```

## Kernel Updated but Tools Missing

After `full-upgrade`, reboot. On WSL2:

```powershell
wsl --shutdown
```

## Getting Help

- Official docs: <https://www.kali.org/docs/>
- Forums: <https://forums.kali.org/>
- Bug tracker: <https://bugs.kali.org/>

## References

- Install and update: [kali-install-update](../kali-install-update/SKILL.md)
- NetHunter limits: [kali-nethunter-limitations](../kali-nethunter-limitations/SKILL.md)