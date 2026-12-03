# Kali Linux Assistant

A free, open-source Claude Code plugin that gives Claude verified, current
guidance for Kali Linux and Kali NetHunter — installation, rolling-release
maintenance, the complete tool index, capability limits, troubleshooting, and
the wider ecosystem.

Every package name, command, and documentation link in this plugin was checked
against the live Kali archive and the official `kali.org` documentation. Nothing
is guessed. Where a tool is not packaged for Kali, the plugin says so explicitly
instead of inventing a package name.

## Why this plugin exists

Claude can talk about Kali, but it cannot see your machine. This plugin closes
that gap: it reads your actual APT archive, your actual sources, and your actual
kernel, then answers from evidence rather than memory. It is also deliberately
conservative — it will tell you when a tool needs a custom kernel, when a
package does not exist, and when an action needs written authorization.

## Requirements

- Claude Code 2.1.0 or later
- A Kali Linux or NetHunter environment, so the local checks have something real
  to read

No API keys, no accounts, no telemetry, no network calls beyond `kali.org` when
a documentation link is being verified.

## Installation

Add the repository as a marketplace, then install the plugin:

```bash
claude plugin marketplace add fattain-naime/kali-linux-assistant
claude plugin install kali-linux-assistant
```

To try it without installing, load it straight from a clone:

```bash
git clone https://github.com/fattain-naime/kali-linux-assistant
claude --plugin-dir ./kali-linux-assistant
```

To check the plugin before loading it:

```bash
claude plugin validate ./kali-linux-assistant
```

## What you get

### Seven skills

| Skill | What it covers |
| --- | --- |
| `kali-overview` | Rolling-release model, Debian Testing base, wireless kernel patches, the non-root default, and every official platform |
| `kali-install-update` | Bare metal, VM, WSL2, container, ARM, and NetHunter installs; `apt full-upgrade`; deb822 sources; GPG recovery without `apt-key`; metapackages; health checks |
| `kali-tools-index` | Every tool category with verified package name, purpose, install command, syntax, and documentation URL |
| `kali-nethunter-limitations` | Rootless vs Lite vs full NetHunter vs native, with the capability matrix and per-limitation workarounds |
| `kali-troubleshooting` | DNS, GPG, dpkg and apt state, signal 9, KeX and DBus, `/sdcard`, and mirrors |
| `kali-docs-and-manual` | Online and offline documentation navigation, plus an end-to-end operational manual |
| `kali-ecosystem-skills` | `kali-tweaks`, Win-KeX, NetHunter KeX, Kali Undercover, Autopilot, live-build, ARM, cloud, and the legal rules |

Skills use progressive disclosure: each `SKILL.md` stays short, and the deep
reference tables live in `references/` files that Claude reads only when the
question actually needs them.

### Three slash commands

| Command | Purpose |
| --- | --- |
| `/kali-linux-assistant:kali-check` | Read-only diagnostic of OS, architecture, privilege, execution mode, APT sources, DNS, disk, and pending upgrades |
| `/kali-linux-assistant:kali-tool <name>` | Verifies the APT package and official documentation, then returns install and usage |
| `/kali-linux-assistant:kali-fix <error>` | Returns a root-cause-accurate fix with verification and prevention |

### One subagent

| Agent | Purpose |
| --- | --- |
| `kali-linux-assistant:kali-verifier` | Read-only cross-check of unfamiliar tools, metapackages, and NetHunter requirements against `apt-cache` and `kali.org` before any command is suggested |

## Architecture

```text
kali-linux-assistant/
├── .claude-plugin/
│   ├── plugin.json                  # manifest
│   └── icon.png
├── LICENSE                          # MIT
├── README.md
├── skills/
│   ├── kali-overview/
│   ├── kali-install-update/
│   ├── kali-tools-index/
│   │   └── references/
│   │       ├── recon.md             # recon, vulnerability, web, database, password
│   │       ├── offensive.md         # wireless, reverse engineering, exploitation, sniffing, post-exploitation
│   │       └── defensive.md         # forensics, reporting, social engineering, hardware
│   ├── kali-nethunter-limitations/
│   ├── kali-troubleshooting/
│   ├── kali-docs-and-manual/
│   └── kali-ecosystem-skills/
├── commands/
│   ├── kali-check.md
│   ├── kali-fix.md
│   └── kali-tool.md
└── agents/
    └── kali-verifier.md
```

## Design principles

- **Verified, not assumed.** Package names come from `apt-cache`; links come
  from `kali.org`. If a name cannot be confirmed, it is marked not in archive.
- **Modern only.** Deb822 sources, `kali-archive-keyring.gpg`, `full-upgrade`,
  and no `apt-key`.
- **Safe by default.** Diagnostic commands are read-only unless you ask for a
  change.
- **Authorized use only.** Every skill restates that testing requires explicit
  permission.
- **One canonical home per fact.** Procedures are not duplicated across skills;
  each skill links to the one that owns the procedure.

## Contributing

Contributions are welcome, and the bar is simple: **verify before you write.**

1. Fork the repository and create a branch.
2. Confirm every package name against the live archive with
   `apt-cache show <package>`.
3. Confirm every documentation link resolves on `kali.org`.
4. Keep each `SKILL.md` short and move deep tables into `references/`.
5. Run `claude plugin validate .` and make sure it passes cleanly.
6. Open a pull request describing what you verified and how.

Reports of incorrect package names, dead links, or outdated procedures are just
as valuable as new content. Open an issue with the exact command output.

## Legal and ethical notice

Kali Linux is a toolset for authorized security testing, forensics, and
education. Use it only against systems you own or have **explicit written
authorization** to test. Unauthorized access, scanning, or credential attacks
may violate computer misuse laws in your jurisdiction. The authors accept no
liability for misuse.

## License

MIT. See [LICENSE](LICENSE).

## Official resources

- <https://www.kali.org/>
- <https://www.kali.org/docs/>
- <https://www.kali.org/tools/>
- <https://www.kali.org/get-kali/>
