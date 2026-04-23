---
name: warm
description: "Rescan git state, detect project stack and commands, and reload context mid-session. Use when context feels stale, after switching branches, running git pull, checking out a new branch, resuming work, or when the session needs to resync or reload project state."
disable-model-invocation: true
allowed-tools: Bash
---

Refresh the project context brief by running the warm-start script:

```bash
~/.claude/scripts/warm-start.sh <<< '{"source":"manual","cwd":"'"$(pwd)"'"}'
```

If the script is not found, inform the user to install warm-start by running `bash install.sh` from the warm-start repository. If the script exits with an error or produces empty output, report the failure to the user.

Read the output carefully and use it to re-orient yourself on what the user is working on.

If the user passed arguments, focus your attention on: $ARGUMENTS
