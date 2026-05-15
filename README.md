# adam's claude skills

Personal collection of [Claude Code](https://claude.com/claude-code) skills.

## Skills

- **preview-html** (branch `cmux-preview-html`) — serve a local HTML directory over HTTP and open it in a cmux browser pane on your laptop. Useful for viewing static artifacts from a remote SSH'd session.

## Install

Each skill lives in its own directory. To install one locally, drop its directory into `~/.claude/skills/`:

```bash
git clone -b cmux-preview-html https://github.com/adamimos/adams-claude-skills.git /tmp/acs
cp -r /tmp/acs/preview-html ~/.claude/skills/
```

Then invoke from Claude Code via `/preview-html`.
