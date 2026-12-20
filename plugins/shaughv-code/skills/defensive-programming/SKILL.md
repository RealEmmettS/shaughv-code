---
name: defensive-programming
description: Design or review input validation, error contracts, retry behavior, timeouts and failure handling at service, database, queue, CLI or configuration boundaries. Use for silent failures or excessive defensive checks in code review.
---

# Make failures predictable

Start at the trust boundary. Identify which invalid input or dependency
failure is plausible, what the caller should observe and what state must
survive. Validate once at entry, encode internal guarantees in types, and
match the project's error contract. Use assertions for programmer mistakes
that cannot arise from external input.

Preserve the original error when adding context. Redact secrets. A fallback
is appropriate only if a caller can tolerate and identify a degraded result.
For retries, distinguish transient failure from rejection and an unknown
commit outcome. Reconcile an ambiguous write before replaying it. Bound the
total wait and honor cancellation. Check the observable failure and recovery
paths, including whether a side effect could occur twice.

Use [boundary guidance](references/by-stack-layer.md) for a particular
interface, [examples](references/examples.md) for language idioms, or the
relevant section of [failure handling](references/failure-handling.md)
for concurrency, cleanup, time or distributed writes. For a requested review,
[anti-patterns](references/anti-patterns.md) and the [checklist](references/checklist.md)
are optional aids.
