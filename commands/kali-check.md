---
description: Runs a safe, non-destructive diagnostic check of the local Kali or NetHunter environment and reports OS, architecture, privilege mode, APT sources, DNS, disk, and pending upgrades.
argument-hint: "[optional: focus area such as dns, apt, or nethunter]"
allowed-tools: Bash, Read
---

Run a read-only diagnostic check on this machine and report the findings as a
compact table. Do not install, remove, or modify anything.

Focus area (optional): $ARGUMENTS

## Steps

1. Identify the system:

```bash
cat /etc/os-release
uname -m
id
```

2. Detect the execution mode (bare metal, VM, WSL2, container, proot, chroot):

```bash
ps -p 1 -o comm=
[ -f /proc/sys/kernel/threads-max ] && cat /proc/sys/kernel/threads-max
grep -qi microsoft /proc/version && echo "WSL2" || true
[ -f /.dockerenv ] && echo "container" || true
[ -n "$PROOT_TMP_DIR" ] && echo "proot" || true
```

3. Check APT sources and keyring:

```bash
cat /etc/apt/sources.list.d/*.sources 2>/dev/null
ls -l /usr/share/keyrings/kali-archive-keyring.gpg
```

4. Check DNS and repository reachability:

```bash
getent hosts archive.kali.org
```

5. Check storage and pending upgrades:

```bash
df -h /
apt list --upgradable 2>/dev/null | head -20
```

## Output Format

Report a table with these rows: OS release, architecture, privilege (root or
user), execution mode, APT suite, keyring present, DNS resolution, disk usage,
pending upgrades. Then list any anomalies and the matching fix from the
`kali-troubleshooting` skill. If everything is healthy, say so plainly.