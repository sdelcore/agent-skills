---
name: orchestrate
description: Use when asked to delegate work across agents or coordinate independent tasks. Keep one lead accountable for the integrated result.
---

# Orchestrate

Handle small or tightly coupled tasks directly. Delegate substantial independent work or a context-heavy investigation when isolation helps. Avoid nested delegation unless it clearly pays off and the harness supports it. Bound parallelism and cost.

1. **Divide the work.** Define the goal, dependencies, and checks that determine success. Give concurrent writers disjoint files or isolated worktrees. Assign one owner to shared files.
2. **Choose configured agents.** Use the roles and tools the current harness actually exposes. When model choice is available, use the least costly capable worker and keep ambiguous or high-impact decisions with the lead. If a needed capability is unavailable, do the work directly where feasible and say what could not be delegated. Do not invent a model, simulate delegation, or bypass a restriction.
3. **Brief each worker.** Provide the relevant inputs, scope, allowed actions, expected output, and acceptance checks. Share only the context they need. Delegation does not extend permissions.
4. **Integrate and verify.** Review the actual changes or evidence, resolve conflicts, and run the integrated checks. A worker's success claim is not verification. Report the outcome, what passed, and what remains unverified.

Agent and model mappings belong in the harness's existing configuration, not in this skill.
