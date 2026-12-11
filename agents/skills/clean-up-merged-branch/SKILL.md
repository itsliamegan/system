---
name: clean-up-merged-branch
description: Switch to main and delete the current branch, locally and on origin, once origin/main has its changes. Use only when the user asks for it by name.
disable-model-invocation: true
---

# Clean up a merged branch

Run this command once, from the repository's working tree:

```bash
~/.agents/skills/clean-up-merged-branch/clean-up
```

The script checks that origin/main has the branch's changes, from a regular
merge or a squash merge. It then fast-forwards main, switches to it with any
uncommitted changes, and deletes the branch locally and on origin.

Report what the script printed. When it exits with an error, report the error
and stop. Do not inspect the repository, retry, or run git commands yourself.
