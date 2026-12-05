---
name: orchestrate
description: Coordinates multi-agent work with capability-based model routing and bounded parallel delegation. Use when asked to orchestrate agents, delegate to a team or swarm, or divide a complex task among models.
---

# Orchestrate

Keep one agent accountable for the user's request. Use a capable lead for decomposition, integration, judgment, and final verification; use less expensive workers only when their capabilities and tools fit the task. Model names and prices vary by provider: discover available agents and models rather than inventing IDs or claiming a model was used.

## Choose a topology

- Handle small or tightly coupled work directly. Parallelize when at least two substantial, independent slices can run safely, or isolate a context-heavy investigation.
- Normally the lead delegates directly to workers. Use a separate capable orchestration agent only when the runtime actually supports nested delegation and the coordination burden justifies the extra hop. Otherwise the main agent is the orchestrator; do not simulate a swarm.
- If delegation, nesting, the selected model, or a required tool is unavailable, say so and use the closest supported approach. Never silently promise a model tier or agent capability the runtime cannot enforce.

## Route by task and risk

- Lead or orchestration: a high-capability available model, such as Fable, Opus, Sol, or Astra, when configured and appropriate.
- Workers: pick a capable lower-cost available model, such as Luna, DeepSeek, Sonnet, or Haiku, based on the actual provider, task complexity, permissions, latency, and cost. These names are examples, not equivalent capability or pricing guarantees.
- Reserve security-sensitive decisions, ambiguous architecture, high-impact actions, and final integration for a suitably capable lead. Escalate a worker's uncertainty or failure instead of repeatedly retrying or lowering the quality bar.

## Delegate and integrate

1. Identify the goal, acceptance checks, constraints, shared interfaces, dependencies, and ownership. Give concurrent writers disjoint files or isolated worktrees; coordinate shared files through one owner.
2. Send each worker a self-contained task: context, scope, inputs, deliverables, allowed tools, boundaries, and concrete acceptance checks. Workers do not automatically know the conversation. Share only needed sensitive data.
3. Launch independent work together within the runtime's concurrency and cost limits. Avoid recursive fan-out without explicit depth and spawn limits. The lead continues useful work rather than polling.
4. Collect results and actual model/agent identities when exposed. Resolve conflicts, inspect evidence and relevant changes, and independently verify the integrated result. Do not treat a worker's success claim as proof.
5. Report outcomes, verification, unresolved risks, and any unavailable requested capabilities. Respect existing authorization and approval requirements; delegation never grants additional permissions.

## Runtime boundaries

Use the current harness's documented delegation and model-selection tools; obey its instructions and permissions. Claude Code and OpenCode support configured subagents, but nesting and model routing depend on agent type and configuration. Pi requires a compatible subagent extension; the skill alone does not install one. OMP has its own delegation and model controls. Do not bypass a harness restriction with shell-launched agents or external services.

For configured roles, prefer Claude Code's `orchestrate-scout` (Haiku) and `orchestrate-worker` (Sonnet); OpenCode's `explore` and `general` use Luna. Pi's subagent extension defaults workers to Luna and its oracle to Sol. OMP maps its task roles to Luna. A model selection can fail if its provider or subscription is unavailable; report the failure and choose an explicit available alternative.
