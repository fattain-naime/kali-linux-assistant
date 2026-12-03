---
description: Looks up a Kali tool or security task, verifies the exact APT package and official documentation, and returns verified install commands, safe usage examples, and links.
argument-hint: "<tool name or security task>"
allowed-tools: Bash, Read, WebFetch, WebSearch, Agent
---

Resolve and verify the requested tool or task: $ARGUMENTS

## Procedure

1. Search the local archive for the package:

```bash
apt-cache search "<name>" | head -20
apt-cache show "<package>" | grep -E '^(Package|Version|Description|Installed-Size)'
apt-cache policy "<package>"
```

2. If the package is ambiguous or missing, read the tool index at
   `${CLAUDE_PLUGIN_ROOT}/skills/kali-tools-index/references/`.

3. For unfamiliar tools, metapackages, or NetHunter hardware requirements,
   delegate to the `kali-verifier` subagent before suggesting any command.

4. Confirm the official documentation page exists at
   `https://www.kali.org/tools/<tool>/`.

## Output Format

Return exactly these sections:

- **Package**: verified APT package name and version.
- **Purpose**: one sentence.
- **Install**: `sudo apt install <package>`.
- **Basic syntax**: one safe, minimal example.
- **Docs**: the verified `https://www.kali.org/tools/<tool>/` URL.
- **Notes**: any NetHunter or privilege limitation that applies.

Never suggest a command against a system the user is not authorized to test.
If authorization is unclear, state the requirement explicitly.