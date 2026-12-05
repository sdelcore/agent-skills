# Shared agent skills

Personal Agent Skills used across Claude Code, Pi, OpenCode, OMP, and other
compatible agents. Each directory in `skills/` contains `SKILL.md` and any
supporting files.

The NixOS configuration pins this repository as a private GitHub input and
links each skill into `~/.claude/skills/` and `~/.agents/skills/`. After
pushing changes, update its `agent-skills` flake input to deploy them. Ponytail
skills are managed separately in the NixOS configuration.
