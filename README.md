# Claude Skills

My personal, reusable skills for Claude (Claude Desktop / Claude Code). Each
folder is one skill: a `SKILL.md` (with YAML frontmatter) plus any reference
files it needs.

## Skills in this repo

| Skill | What it does |
|---|---|
| **slash-commands-reference** | Plain-English cheat-sheet of all Claude slash commands, available on demand. |
| **iiba-aac-prep** | Study tutor for the IIBA Agile Analysis Certification (IIBA-AAC) exam — quiz, explain, mock exam, and flashcard modes. |
| **iim-class-summarizer** | Turns an MBA / IIM class recording or transcript into structured study notes. |

## How to install a skill

Copy the skill's folder into your user skills directory, then restart Claude:

- **Windows:** `C:\Users\<you>\.claude\skills\<skill-name>\`
- **macOS / Linux:** `~/.claude/skills/<skill-name>/`

The skill then loads automatically and triggers when relevant.

## How to edit a skill

Edit the `SKILL.md` (and any files under `references/`). The `description` in the
YAML frontmatter controls *when* the skill triggers — keep it specific. Restart
Claude to pick up changes.

## Notes

- This repo holds the **source** of each skill. Packaged `.skill` files (zip
  archives) are build artifacts and are intentionally git-ignored.
