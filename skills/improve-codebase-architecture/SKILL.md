---
name: improve-codebase-architecture
description: Review a codebase for one high-value architectural refactor that simplifies callers or makes behavior easier to test.
disable-model-invocation: true
---

# Improve codebase architecture

Run only on explicit request. This is a read-only review, not a refactor.

1. **Scope before scanning.** Start with the subsystem or pain point the user names. Otherwise, use recent Git history to find an area that changes often, then start there. Read nearby architecture decisions, callers, and tests before recommending a change.
2. **Apply the deletion test.** Imagine removing the abstraction. Does complexity disappear because the abstraction added little, or spread to its callers because it was hiding something useful? Prefer changes that concentrate complexity behind a simpler interface. Check what callers must know today and what behavior can be tested through that interface.
3. **Give one recommendation in chat.** Name the files, show the specific friction, explain what would change, and give one test that would verify the improvement. Include the main tradeoff. If nothing is worth changing, say so rather than inventing work.

Do not edit code or project docs, generate a report, or launch a multi-agent design exercise by default.
