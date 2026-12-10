---
name: research-idea
description: Run a deep, cited investigation of a project idea or build-versus-adopt decision, using independent research tracks and a single verified synthesis.
argument-hint: [idea or question] [optional constraints or output path]
disable-model-invocation: true
---

# Research an idea

Use on explicit request for deep research, not casual brainstorming. The goal is an evidence-backed decision, not a pitch. Use the context already available. Ask one clarifying question only if the answer could materially change what to investigate; otherwise state your assumptions and start.

## Plan and investigate

1. **Frame the decision.** Identify the intended user, problem, constraints, and what evidence would make you recommend against building. Pick two to four distinct research tracks appropriate to the question:
   - **Alternatives:** first-party tools, closest alternatives, and what it would take to adopt, extend, or combine them.
   - **Real demand:** observed workflows, recurring pain, workarounds, and any evidence of cost or willingness to pay. Community reports help find leads; they are not market-size estimates.
   - **Feasibility:** technical constraints, integration, maintenance, and the riskiest assumption. Distinguish a demo from production capability.
   - **Contrary evidence:** prior failures, strong substitutes, or a simpler explanation that would make the idea unnecessary. Fold this into other tracks if that avoids duplicate searches.
2. **Run the tracks.** When the harness supports delegation, send independent tracks to separate workers in parallel. Give each worker a narrow question, constraints, and a request for its top findings, direct source URLs, dates or versions where applicable, and unresolved gaps. If delegation is unavailable, run the tracks separately yourself. Don't pretend to have used multiple agents.
3. **Verify before synthesizing.** Open the sources behind claims that could change the recommendation. Prefer primary sources and cite them next to the claim. Look for independent corroboration when available; two articles repeating one announcement count as one source. Distinguish what's established, inferred, and unknown. If sources disagree, explain why or leave the disagreement open. Don't cite unread or inaccessible material as verified.

## Deliver the decision

Lead with **adopt**, **extend**, **build**, **validate first**, or **drop**, and explain why. Then give a structured report with:

- What the strongest sources establish and where they disagree.
- How the closest alternatives compare against the actual constraints.
- The strongest reason not to pursue the idea, and what remains unknown.
- One practical next step that could change the verdict.

Give architecture or implementation direction only when the evidence supports building. If demand, feasibility, or access isn't established, say so rather than filling the gap with a design. Deliver in chat by default. If asked to save it, write the full report to the requested path; when the destination is Obsidian, use the Obsidian skill. Do not commit or push.
