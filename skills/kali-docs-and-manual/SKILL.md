---
name: kali-docs-and-manual
description: Explains how to navigate the official Kali documentation, offline manuals, and local help, and provides an end-to-end operational manual for safely managing Kali environments. Use when the user asks where to find documentation, how to use man or --help, how to learn a tool, or wants a full operational procedure for managing a Kali install.
---

# Documentation Navigation and User Manual

## Official Online Documentation

| Resource | URL | Use for |
| --- | --- | --- |
| Docs home | <https://www.kali.org/docs/> | All guides |
| General use | <https://www.kali.org/docs/general-use/> | APT, updates, basics |
| Tools | <https://www.kali.org/tools/> | Tool directory |
| NetHunter | <https://www.kali.org/docs/nethunter/> | Mobile |
| WSL | <https://www.kali.org/docs/wsl/> | Windows |
| Blog | <https://www.kali.org/blog/> | Release notes |

## Offline Documentation

Kali installs man pages and package docs locally:

```bash
man nmap
man --warnings -l /usr/share/man/man1/nmap.1.gz
zcat /usr/share/doc/nmap/README.gz | less
ls /usr/share/doc/<package>/
```

Per-tool help is the fastest reference:

```bash
nmap --help
sqlmap -h
gobuster help
aircrack-ng --help
```

## Learning Path for a New Tool

1. `apt-cache show <pkg>` to confirm it exists and read the description.
2. `man <tool>` or `<tool> --help` for syntax.
3. Official tool page at `https://www.kali.org/tools/<tool>/`.
4. Practice only against lab systems you own or are authorized to test.

## End-to-End Operational Manual

### 1. Establish the Baseline

```bash
cat /etc/os-release
uname -m
id
df -h /
```

### 2. Confirm Sources and Keyring

```bash
cat /etc/apt/sources.list.d/kali.sources
ls -l /usr/share/keyrings/kali-archive-keyring.gpg
```

### 3. Update Safely

Canonical procedure: see the *Rolling Update* section of the
`kali-install-update` skill.

```bash
sudo apt update
sudo apt full-upgrade -y
```

Reboot if the kernel changed. On WSL2, `wsl --shutdown`.

### 4. Install Only What You Need

Canonical procedure: see the *Metapackages* section of the
`kali-install-update` skill.

```bash
apt-cache show <pkg>
sudo apt install <pkg>
```

Use category metapackages for broad installs:
`sudo apt install kali-tools-web`.

### 5. Verify the Tool

```bash
<tool> --version
<tool> --help
```

### 6. Run Authorized Tests

Confirm written authorization, define scope, record start and end times, and
keep evidence. Never test systems you do not own or have permission to assess.

### 7. Capture Evidence

```bash
sudo tcpdump -i eth0 -w evidence.pcap
sudo dc3dd if=/dev/sdX of=image.dd hash=sha256
```

### 8. Report

Use a reporting tool from
[kali-tools-index](../kali-tools-index/SKILL.md) such as CherryTree, Dradis,
or EyeWitness.

### 9. Maintain

Schedule updates regularly and reboot when the kernel changes. Canonical
procedure: see the *Rolling Update* section of the `kali-install-update` skill.

```bash
sudo apt update && sudo apt full-upgrade -y
```

## References

- Tool lookup: [kali-tools-index](../kali-tools-index/SKILL.md)
- Fixes: [kali-troubleshooting](../kali-troubleshooting/SKILL.md)
- Platform choice: [kali-nethunter-limitations](../kali-nethunter-limitations/SKILL.md)