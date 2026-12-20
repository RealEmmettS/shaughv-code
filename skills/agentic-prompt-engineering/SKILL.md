---
name: agentic-prompt-engineering
description: Write, audit or evaluate prompts, agent instructions and briefs. Use for GPT-6.3 Astra, Codex and Claude Fable 5.2 prompt migration or unclear acceptance criteria.
---

# Prompt for the result

Return a usable prompt when asked to write one. When asked for the underlying
work, do it. A request to draft instructions does not authorize executing them.

State the deliverable, intended reader, actual constraints, decisions the
agent may make and evidence that would establish success. Leave room to
choose methods. Ask only about missing information that changes the outcome.
For example,

> Preserve the theme through the upgrade. Edit and run checks locally. Leave
> production untouched. Upgrade a profile with a custom theme, restart and
> check its appearance. Check a fresh profile too. Identify untested platforms.

When auditing, connect each rule to a real failure, dependency or requirement.
Remove stale cautions, redundant instructions and automatic reports. Compare
on matched tasks before claiming improvement. See [Astra and Fable guidance](references/model-overlays.md)
for model migration or [evaluation](references/evaluation.md) for comparisons.

For long tasks, check the riskiest assumption early. Track remaining work
in the existing task system. If blocked, try another authorized route and
finish independent parts. Delegate only when permitted and worth the cost.
Give a worker its objective, relevant context, allowed changes and expected
evidence. Check the result before relying on it.

For a specific problem see [scope](references/task-contract.md),
[prompt construction](references/prompt-construction.md),
[long-running work](references/long-horizon-control.md),
[software and data](references/software-data-adapter.md) or
[math and science](references/math-science-adapter.md).
