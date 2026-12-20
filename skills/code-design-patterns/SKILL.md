---
name: code-design-patterns
description: Compare design patterns for a specific refactor, explain a Gang of Four pattern, or review whether an existing abstraction earns its cost. Includes Python, TypeScript and SQL examples.
---

# Decide whether a pattern helps

Start from the change that is hard to make. Trace a concrete caller and
identify the variation or dependency causing the problem. Compare the
simplest local edit with a pattern that addresses it. Explain the cost in
indirection, lifecycle and testing. If the simple edit wins, recommend it.

For an explanation, use one example in the user's language. For a requested
refactor, preserve observable behavior and check an existing caller plus a
case exercising the new variation.

Use the [pattern index](references/INDEX.md) for a named pattern,
[recognition](references/recognition.md) for existing code, or
[recommendations](references/recommendations.md) for a design choice.
Consult [relationships](references/pattern-relationships.md),
[SOLID](references/solid-principles.md) or [anti-patterns](references/anti-patterns.md)
for a specific tradeoff.
