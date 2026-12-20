---
name: handoff
description: Prepare a continuation note for another agent or session when asked to hand off, pause and resume later, or document unfinished work. Preserve the next decision and supporting evidence. Skip ordinary final answers.
allowed-tools: "Read,Write,Edit,Bash,Glob,Grep"
---

# Make it possible to resume without the transcript

Use the requested destination. For an inline handoff, respond in chat. When
updating a project record, prefer the active task packet, such as an existing
`.tasks/tasks/<id>.md`. Avoid maintaining two versions. If a standalone
document is needed, match the project convention or use
`docs/agents/handoff/YYYY-MM-DD-NNN-<topic-slug>.md` with the next unused
three-digit sequence for that day. Preserve existing work.

Include only what affects the next decision.

- **Goal and authority** — What the user wants, corrections, constraints,
  outstanding acceptance criteria and any actual approval boundaries.
- **Verified state** — Branch, worktree, revision, artifacts, checks and
  results. Point to durable evidence. Distinguish local changes from pushed
  or deployed state. Mark unrun checks and unresolved contradictions.
- **Decisions** — Why the current approach was chosen, which alternatives
  failed, and what new evidence would justify retrying them.
- **Next action** — The first concrete step, expected observation, and how
  it changes the plan. Include outstanding dependencies and who can resolve them.

Treat old notes as context. Recheck volatile facts before relying on them.
Keep temporary workarounds scoped to the condition that justified them.
Exclude credentials, private deliberation and unrelated history.

Read the note as a new teammate. Can they find the artifact and take the
next step without guessing or repeating a failed route? Verify any saved
file and report its location. Follow existing instructions for commits
and external delivery.
