---
name: loop-escape
description: Recover a stalled task when repeated attempts give the same result without new evidence, the check cannot see the current work, or a key premise has failed. Skip normal monitoring, deliberate replication and experiments that change the evidence.
---

# Recover from a loop

Pause the failing approach. Keep the original objective and independent work
alive. Find the last verified state and what changed since it was observed.
A contradiction can invalidate a route immediately. Two similar attempts are
a useful prompt to compare results, not a fixed retry limit.

## Decide whether another attempt could teach you anything

Compare the input and environment, proposed cause, intervention, check and
observed result. Rewording a command may leave all five unchanged. A retry
after a known transient can be useful if bounded. A repeated measurement can
be useful if it addresses variability and has a stopping condition.

| What stayed stuck | Next useful action |
| --- | --- |
| The display never changes after edits | Verify the running build, path, environment and cache with a distinctive observation before editing again. |
| A plausible explanation survived only because the check was weak | Pick a competing cause and predict a result on which they differ. |
| Every alternative hits the same prerequisite | Verify the prerequisite directly. Repair it within scope or work around it without changing the deliverable. |
| Too many changes obscure the failure | Isolate one representative path and check its first uncertain boundary. |
| The agent keeps restating a plan | Execute the next authorized check. If authority or a user-only input is missing, name exactly what is needed. |
| The goal depends on a false premise | Show the conflicting evidence. Preserve unaffected work and ask before substituting a different result. |

## Resume and verify

Choose a check whose possible outcomes lead to different decisions.
After a repair, replay the original failure and then check the larger goal.
Revisit a discarded route only if the conditions that defeated it change.

For example, if two CSS edits produce identical screenshots, confirm which
stylesheet the browser loaded. If it is stale, fix the preview path first.
If it is current, inspect which rule wins at the affected viewport.

A short recovery needs only a useful update when the direction changes.
For a long investigation or transfer, use the relevant parts of the
[checkpoint](references/convergence-checkpoint.md). Preserve failed routes
and what would reopen them. If no authorized path remains, report the
specific blocker, verified progress and outstanding work.
