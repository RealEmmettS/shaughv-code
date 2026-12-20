---
name: security-check
description: Review repository or diff security, check for exposed secrets or sensitive data, or assess merge impact when requested. Scope the review to the actual question and permitted environment.
---

# Review the specified scope

Identify the relevant change, assets and trust boundaries. Select the
matching [diff review](references/playbook-diff-review.md),
[repository audit](references/playbook-audit.md) or
[merge impact](references/impact-assessment.md) guidance. A focused
question can be answered directly. Use only references relevant to the
detected stack and the requested scope. Review directly unless independent
review is authorized and useful.

For a potential issue, trace the affected behavior and check existing
controls before describing the impact. Distinguish confirmed problems,
open questions and gaps in coverage. See [severity and triage](references/severity-and-triage.md)
when prioritizing. Do not expose secret values or private records. Keep
checks within the authorized scope. A review request alone does not
authorize active testing of external systems.

Report the most consequential finding first, with the affected location,
evidence and suggested remedy. Save a separate report only when requested
or required by the project.
