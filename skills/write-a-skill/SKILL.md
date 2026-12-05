---
name: write-a-skill
description: Write a new agent skill, and optionally ship it to every host through the NixOS config. Use when the user wants to create, write, build, add, or deploy a skill.
---

# Writing Skills

## Process

1. **Gather requirements** - infer the task, use cases, constraints, and
   reference material from the request and repository. Ask only about choices
   that materially affect the result and cannot be resolved from context.
2. **Draft the skill** - ground it in real workflows and documented behavior.
   Keep instructions focused; add reference files or scripts only when useful.
3. **Validate and iterate** - validate frontmatter and paths; try realistic
   positive and near-miss prompts, including a boundary case. Compare with a
   no-skill baseline when practical, inspect traces, and revise based on
   observed failures. Report untested clients and capability limits.
4. **Review** - present the draft and invite feedback when review is requested
   or a material design decision remains.

## Skill Structure

```
skill-name/
├── SKILL.md           # Main instructions (required)
├── REFERENCE.md       # Detailed docs (if needed)
├── EXAMPLES.md        # Usage examples (if needed)
└── scripts/           # Utility scripts (if needed)
    └── helper.js
```

## SKILL.md Template

```md
---
name: skill-name
description: Brief description of capability. Use when [specific triggers].
---

# Skill Name

## Quick start

[Minimal working example]

## Workflows

[Step-by-step processes with checklists for complex tasks]

## Advanced features

[Link to separate files: See [REFERENCE.md](REFERENCE.md)]
```

## Description Requirements

The description is the primary discovery signal. Some clients also support
explicit invocation and client-specific metadata; do not assume identical
discovery behavior across clients.

**Goal**: Give your agent just enough info to know:

1. What capability this skill provides
2. When/why to trigger it (specific keywords, contexts, file types)

**Format**:

- Max 1024 chars
- Write in third person
- First sentence: what it does
- Second sentence: "Use when [specific triggers]"

**Good example**:

```
Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when user mentions PDFs, forms, or document extraction.
```

**Bad example**:

```
Helps with documents.
```

The bad example gives your agent no way to distinguish this from other document skills.

## When to Add Scripts

Add utility scripts when:

- Operation is deterministic (validation, formatting)
- Same code would be generated repeatedly
- Errors need explicit handling

Scripts save tokens and improve reliability vs generated code.

## When to Split Files

Split when content has distinct domains or detail that is rarely needed. The
Agent Skills specification recommends keeping the main file under 500 lines and
5,000 tokens; prefer shorter instructions when they remain complete.

## Review Checklist

After drafting, verify:

- [ ] Description includes triggers ("Use when...")
- [ ] Description does not collide with an existing skill's triggers
- [ ] Main instructions are concise and within the specification's recommended limits
- [ ] No time-sensitive info
- [ ] Consistent terminology
- [ ] Concrete examples included
- [ ] References one level deep
- [ ] Realistic trigger and output checks cover normal and boundary cases
- [ ] Client-specific features and runtime prerequisites are explicit

## Shipping to every host

Only when the user wants the skill live, not just drafted:

- Shared skills live under `skills/<name>/` in the private
  `github.com/sdelcore/agent-skills` repository. If the skill already exists,
  stop and ask before overwriting it.
- Commit and push the skill repository changes, then update the `agent-skills`
  input in the NixOS configuration and follow its deployment workflow. NixOS
  activation requires explicit permission in the current conversation.
- Home Manager discovers each skill automatically and links its entire
  directory into `~/.claude/skills/` and `~/.agents/skills/`.
