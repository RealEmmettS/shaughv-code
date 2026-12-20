---
name: git-workflow
description: Handle Git branches, worktrees, commits, conflicts, pull requests and authorized delivery in SHAUGHV projects. Use for Git operations or workflow questions.
---

# Deliver the requested Git operation

Inspect the current branch, worktree and diff before changes. Preserve user
edits. A status question needs only the answer. Use the project's workflow
and respect an already authorized delivery route.

For concurrent work, prefer a separate worktree. Check `git worktree list`
and the relevant refs before choosing a branch. In projects using daily
workbranches, integrate short-lived task branches into the owner's workbranch,
then send that branch through review to trunk. Else follow the repository
default. Avoid touching someone else's branch or discarding unmerged changes.

Review the intended diff and stage only relevant paths. Use the project's
checks and secret scan. For authorized delivery verify the remote revision,
applicable CI results and any requested deployment separately. Report failures
and missing checks. Do not turn a local edit into a push or merge without
authorization. Use a lease for authorized history rewrites.

## When details matter

- [Worktrees](references/worktrees.md), [workbranches](references/workbranches.md)
  and [shared checkouts](references/multi-agent.md) describe the team workflow.
  Use `git worktree add` for local isolation. The optional `scripts/worktree-add.sh`
  also runs setup and pushes, so use it only when those actions are intended.
- [Branch naming](references/branch-naming.md), [conflicts](references/conflict-resolution.md),
  [PR checks](references/pre-pr-gates.md) and [PR templates](references/pr-template.md)
  apply where the team workflow is in force. Local requirements take precedence.
- `scripts/secret-scan.sh --full` scans the repo. The branch helpers assume
  team naming and age conventions. A mismatched convention is not permission
  to rename a branch or change project policy.
