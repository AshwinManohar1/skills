# skills

Agent skills that Ashwin uses across Cursor, Claude Code and Grok Bot. Each folder holds one skill as a `SKILL.md`.

| Skill | When it applies |
|---|---|
| [research-docs-toolkit](research-docs-toolkit/SKILL.md) | The user asks for research or a research report. The output is a docs-kit page built with [docs-toolkit](https://github.com/AshwinManohar1/docs-toolkit), then committed. |

## Install on a computer

Clone this repo, then link each skill folder into the skills folder of each agent you use:

```
git clone https://github.com/AshwinManohar1/skills.git ~/skills
ln -s ~/skills/research-docs-toolkit ~/.cursor/skills/research-docs-toolkit
ln -s ~/skills/research-docs-toolkit ~/.claude/skills/research-docs-toolkit
```

Update later with `git -C ~/skills pull --ff-only`.
