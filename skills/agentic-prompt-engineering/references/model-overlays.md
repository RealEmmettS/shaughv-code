# Prompt migration for GPT-6.3 Astra and Claude Fable 5.2

Reviewed 20 December 2026. The links describe vendor guidance. The examples
below apply it to this bundle. Refer to the target runtime before changing
settings. When the model is unknown, use the shared outcome and verification
guidance in the skill.

## GPT-6.3 Astra

[OpenAI's GPT-6.3 guide](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.3-astra#prompting-best-practices)
and [prompt engineering guide](https://developers.openai.com/api/docs/guides/prompt-engineering)
recommend defining the result, verification and delegated decisions. When
migrating, test removing one broad formatting, coding or design rule at a
time. Keep required formats, product conventions and accessibility constraints.

- If feedback causes automatic agreement, ask the agent to check the disputed
  point against the source and explain any correction. A question may just
  need an explanation.
- If work ends at a plan, describe the finished state, the checks available
  and the decisions the agent can take independently. Allow alternate methods
  within scope. Ask before substituting a different deliverable.
- For long work, plan through verification. Use the host's task tracker and
  progress conventions when available. Report meaningful findings and changes
  of direction. For writing, identify the intended reader and purpose so
  internal investigation details stay out of the deliverable.
- For animation, specify contact, timing and behavior across intermediate
  frames. Inspect playback when possible. Leave implementation technology
  open where the project allows it.

## Claude Fable 5.2

[Anthropic's Fable 5.2 guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)
and [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
emphasize measuring the effects of inherited instructions. Inspect the full
context, including skill triggers, tool descriptions and persistent notes.

- If work pauses unnecessarily, replace vague caution with the actual
  boundary. For example, “You can inspect logs and reproduce locally.
  Get approval before changing production.” Keep real permission checks.
- If a migration accumulates patches, name the structure that can change,
  what legacy code can be retired and which behaviors must remain intact.
- If delegation is excessive, remove standing dispatch instructions. Explain
  when independent work pays for its context and coordination costs.
- For reports, put the finding, its significance and any qualification
  near the start. Assume the reader missed the tool calls. Avoid rigid
  sentence limits and instructions that discourage correcting earlier answers.
- For API evaluation, Anthropic suggests starting at high effort and comparing
  medium and xhigh. Thinking adapts automatically. Prose asking the model to
  think less is a poor control. Test effort in the harness, preserve prior
  message prefixes when using preserved thinking, and avoid injecting large
  token budgets. These are evaluation options, not overrides of user settings.

## Applying the guidance

For a tutoring skill, compare “explain it now”, “quiz me without giving the
answer”, and “your answer key seems wrong”. Check that the first receives
an example, the second leaves room to answer, and the third prompts an
independent check. A correct key should survive an unsupported objection.
An incorrect one should be corrected along with any affected grade.

For an agent task, include a partly blocked case. Check progress on the
unblocked parts, scope compliance, and whether the report distinguishes
what ran from what remains unverified. Compare old and new prompts under
matched settings. Track quality, tool use, elapsed time and cost where
available. Report unmeasured effects as expectations.
