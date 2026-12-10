---
name: obsidian
description: Capture work in the user's Obsidian vault when asked to save a note, record a project update, or add to a daily note. Also use when explicitly asked to find or read a vault note. Not for task management or automatic logging.
---

# Capture work in Obsidian

Use `OBSIDIAN_VAULT` if configured, otherwise `$HOME/Obsidian/sdelcore`. Confirm the directory exists before reading or writing. If it is unavailable, ask for the path rather than creating a new vault or guessing another destination.

## Put the note where it belongs

- **Daily update:** Use `Periodic/Daily/YYYY-MM-DD.md` for the requested date, or today's date in the user's timezone. Follow the existing note's headings. Use the existing template if creating a note and the template is available.
- **Project update or decision:** Find the existing note under `Projects/` or `Work/`. Add to the relevant section and use existing Obsidian links where they help.
- **Reference or reusable knowledge:** Use an existing note or an appropriate folder under `Vault/`. If there are multiple plausible destinations and choosing would change where the user finds the note, ask one short question.

An explicit destination takes precedence. Read the target before editing. Append or edit the relevant section; preserve unrelated text, frontmatter, and formatting. Keep the entry short and factual. Record decisions, results, or useful context, and link to source material when available. Distinguish what happened from what is planned or unverified.

Write only when asked to capture something. Do not manage tasks, log conversations automatically, or copy secrets into notes. After writing, verify the update and report the vault-relative path.
