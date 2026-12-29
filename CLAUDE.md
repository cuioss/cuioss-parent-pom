# CLAUDE.md

@AGENTS.md

## Claude Code

- Cut a release with the `/release` skill.
- Read, create and change files with the Read, Write and Edit tools. Search with Glob and Grep where the session has
  them, otherwise with `find` and `grep` through Bash.
- `.plan/temp/` is covered by the `Write(.plan/**)` permission, so writing there raises no prompt.
