---
description: Diagnoses an error log or symptom and returns a verified, root-cause-accurate fix with exact commands and the reason each step works.
argument-hint: "<error text or symptom>"
allowed-tools: Bash, Read, WebFetch, WebSearch, Agent
---

Diagnose and fix this problem: $ARGUMENTS

## Procedure

1. Classify the failure: DNS, GPG/signature, dpkg/apt state, permission,
   kernel/module, Android phantom-process, or KeX/VNC session.

2. Do not guess. Read the exact error text the user supplied and, if needed,
   reproduce it with a read-only command.

3. Consult `${CLAUDE_PLUGIN_ROOT}/skills/kali-troubleshooting/SKILL.md` for the
   matching verified fix.

4. For unfamiliar package or kernel issues, delegate to the `kali-verifier`
   subagent.

## Output Format

Return exactly these sections:

- **Root cause**: the actual cause, not a guess.
- **Fix**: the exact commands in order.
- **Why it works**: one or two sentences per step.
- **Verify**: the command that confirms the fix.
- **Prevention**: how to avoid a recurrence.

If the cause cannot be determined from the information given, say so and list
the specific command whose output is needed. Do not fabricate a fix.