---
name: debugging-framework
description: Triage a bug report or screenshot, reproduce unexpected behavior, isolate a regression, diagnose a failed integration or flaky build, or verify a fix. Covers internal tools, data discrepancies, production differences and user-facing bug reports.
---

# From a reported symptom to a verified result

Match the request. A triage request can end with reproducible steps,
impact and an owner-facing report. A fix request calls for implementation
and verification when possible. Avoid creating tickets or contacting reporters
on the strength of a pasted message.

## Establish the failure

Extract expected and actual behavior, environment, build, user role, timing and
affected inputs from what is already available. Separate what the reporter
saw from what you reproduced. If you cannot reproduce, state the conditions
you tried. Ask for a missing input only when it would change the investigation.

For a user report, consult the [investigation playbook](references/investigation-playbook.md)
as needed. Use permitted read-only observations or isolated fixtures. Avoid
replaying real transactions or exposing sensitive records in screenshots or
logs. Use the [report template](references/bug-report-template.md) for a
formal report and omit irrelevant fields.

## Find the earliest divergence

Compare one failing case to a working control. Follow the value across the
boundaries that matter. For a dashboard mismatch, check the selected account
and time range, the response, then the displayed value. For a missing write,
trace one operation from acceptance to commit and read-back. For a performance
regression, profile a representative workload before changing code.

A local typo can take the [short route](references/lightweight-triage.md).
For ambiguous or costly failures, look for an observation that separates the
leading explanations. If a result contradicts your theory, update it.
A repeated failure under identical conditions may add no information.
For intermittent issues, record attempts and conditions so an occasional
pass cannot be mistaken for a fix.

## Verify at the point of failure

Make a coherent repair within scope. Preserve the failing input, replay
the original path on the changed build and check nearby behavior. Use
the project's regression checks where applicable. A mock, local environment
or component test can support a narrower claim when the target is unavailable.
Say exactly what remains unverified.

Lead with the outcome, user impact and evidence. Include the cause only
when supported, and name a next discriminating check for unresolved cases.

## Deeper references

- [Failure patterns](references/bug-shapes.md) and [worked examples](references/worked-examples.md)
- [Hypothesis testing](references/scientific-method.md) and [common mistakes](references/anti-patterns.md)
- [Paired or autonomous investigation](references/agent-assisted-debugging.md)
