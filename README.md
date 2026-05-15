# adam's claude skills

A collection of [Claude Code](https://claude.com/claude-code) skills. Each
top-level directory is a self-contained skill — drop the directory into
`~/.claude/skills/` and Claude Code will pick it up automatically.

## Skills

| Skill | What it does |
| --- | --- |
| [`preview-html/`](./preview-html) | Serve a local HTML directory over HTTP and open it in a cmux browser pane on your laptop. Handy for viewing static artifacts (papers, dashboards, reports) from a remote SSH'd session. |

## Install

### One skill

```bash
SKILL=preview-html
mkdir -p ~/.claude/skills
curl -fsSL "https://raw.githubusercontent.com/adamimos/adams-claude-skills/main/$SKILL/SKILL.md" \
  -o ~/.claude/skills/"$SKILL"/SKILL.md --create-dirs
```

Then invoke from Claude Code, e.g. `/preview-html`.

### All skills

```bash
git clone https://github.com/adamimos/adams-claude-skills.git /tmp/acs
mkdir -p ~/.claude/skills
for d in /tmp/acs/*/; do
  name=$(basename "$d")
  [ -f "$d/SKILL.md" ] && cp -r "$d" ~/.claude/skills/
done
```

## Adding a skill

1. Create a directory at the repo root named after the skill (kebab-case).
2. Put a `SKILL.md` inside with YAML frontmatter:
   ```yaml
   ---
   name: my-skill
   description: One sentence describing when Claude should invoke this skill.
   ---
   ```
3. Add a row to the table above.
