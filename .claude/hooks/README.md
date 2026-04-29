# Project hooks

Project-specific hooks live here. Universal hooks (session-start,
session-stop, no-hangul-memory, post-pr-review) live in
`~/.claude/hooks/` and apply to every project.

## Conventions
1. Shebang: `#!/usr/bin/env bash` or `#!/usr/bin/env python`
2. **Always use `${CLAUDE_PROJECT_DIR}` for paths** in
   `.claude/settings.json` registrations:
   `bash "${CLAUDE_PROJECT_DIR}/.claude/hooks/my-hook.sh"`
   Never `bash .claude/hooks/my-hook.sh` — relative paths break when
   the harness runs hooks from a non-root cwd. Real bug found 2026-04.
3. Hooks should be idempotent and non-blocking unless they're enforcing
   a hard rule (like spec-drift detection or safety gates).
4. Test cross-platform: hook must work on Windows git-bash AND Linux
   shells. Avoid `/proc`, OS-specific binaries.
