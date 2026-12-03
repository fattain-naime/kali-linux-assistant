---
name: kali-tools-index
description: Provides a verified index of Kali Linux tools organized by the official kali.org/tools categories, with APT package names, purpose, install commands, CLI syntax, and documentation links. Use when the user asks what tool to use for a task, how to install a specific tool, what package provides a binary, or which category a capability belongs to.
---

# Kali Tools Index

## How to Use This Skill

1. Identify the task category from the table below.
2. Read the matching file in `references/` for package names, install commands,
   and syntax.
3. Confirm the package exists locally before installing:
   `apt-cache show <package>`.
4. Install with `sudo apt install <package>`. Skip any row marked *not in
   archive* and use its stated install method instead.

Package names in the reference files were checked against the Kali archive at
time of writing. Rows marked *not in archive* are called out explicitly and
must be installed by the method shown (pip, pipx, or source), not with `apt`.
If a package is not found, verify with `apt-cache search <name>` before
concluding it is unavailable.

## Category Map

The official site groups tools by attack phase and by function. Both groupings
are covered here.

| Category | Reference file | Typical packages |
| --- | --- | --- |
| Information Gathering / Reconnaissance | [references/recon.md](references/recon.md) | nmap, masscan, theHarvester, amass, recon-ng, maltego |
| Vulnerability Analysis | [references/recon.md](references/recon.md) | nikto, nuclei, gvm, lynis, peass |
| Web Application Analysis | [references/recon.md](references/recon.md) | burpsuite, zaproxy, gobuster, ffuf, sqlmap, wfuzz |
| Database Assessment | [references/recon.md](references/recon.md) | sqlmap, sqlninja, oscanner, sqlitebrowser |
| Password Attacks | [references/recon.md](references/recon.md) | john, hashcat, hydra, medusa, crunch, seclists |
| Wireless Attacks | [references/offensive.md](references/offensive.md) | aircrack-ng, reaver, wifite, kismet, bettercap |
| Reverse Engineering | [references/offensive.md](references/offensive.md) | ghidra, radare2, gdb, apktool, jadx, binwalk |
| Exploitation Tools | [references/offensive.md](references/offensive.md) | metasploit-framework, armitage, searchsploit, impacket |
| Sniffing and Spoofing | [references/offensive.md](references/offensive.md) | wireshark, tcpdump, dsniff, ettercap, bettercap |
| Post Exploitation | [references/offensive.md](references/offensive.md) | mimikatz, netexec, evil-winrm, powersploit, peass |
| Forensics | [references/defensive.md](references/defensive.md) | autopsy, sleuthkit, binwalk, foremost, testdisk, volatility3 |
| Reporting Tools | [references/defensive.md](references/defensive.md) | cherrytree, maltego, eyewitness, pipal, dradis |
| Social Engineering | [references/defensive.md](references/defensive.md) | set, gophish, king-phisher, beef-xss |
| Hardware / RFID / SDR | [references/defensive.md](references/defensive.md) | proxmark3, hackrf, urh, gnuradio, gqrx-sdr |

## Safety Rules

- Install only from the official Kali archive.
- Use `sudo apt install --dry-run <pkg>` to preview a large install.
- Never install a tool from an unverified `.deb` or a random script.
- Only target systems you are authorized to test.

## Verifying a Package

```bash
apt-cache show nmap | grep -E '^(Package|Version|Installed-Size)'
apt-cache policy nmap
```

## References

- Official tool directory: <https://www.kali.org/tools/>
- Tool docs index: <https://www.kali.org/docs/>
- Metapackages: [kali-install-update](../kali-install-update/SKILL.md)