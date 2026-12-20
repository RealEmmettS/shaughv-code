---
name: logical-reasoning
description: Check whether an argument follows, construct or audit a proof, translate claims into formal notation, identify fallacies, or evaluate statistical evidence and independence. Use when the inference itself is in question.
---

# Audit the inference

State the exact claim and distinguish given premises from assumptions.
Preserve scope, quantifiers and the direction of implications. Use plain
language unless notation makes a disputed step easier to inspect.

- For deduction, try a case where the premises hold and the conclusion
  fails. If valid, explain the decisive step and assess premise truth separately.
- For a proof, check boundary cases, domain restrictions and dependencies.
  Identify the first unsupported step and what would repair it.
- For induction, check sampling, base rates, confounders and independence.
  Repeated observations of the same underlying event can share one error.
- For an explanation, compare a plausible rival and name an observation
  that would separate them. Calibrate the conclusion to the available evidence.

Open the file that matches the sub-task; don't load everything.

| If the task involves… | Open |
|---|---|
| Translating NL ↔ symbols, precedence, scope | `references/notation-and-symbolization.md` |
| Truth tables, the 19 rules, ND proofs, CP/IP, truth-trees | `references/deductive-propositional.md` |
| Quantifiers, multiple generality, relations, identity | `references/deductive-predicate.md` |
| Categorical claims, the square, syllogisms, Venn | `references/categorical-logic.md` |
| Necessity/possibility, possible worlds, deontic/epistemic/temporal readings | `references/modal-and-advanced.md` |
| Defining a term, kinds of definition, classification | `references/definition-and-classification.md` |
| Identifying or naming a fallacy | `references/fallacies.md` |
| Finding premises/conclusion, diagramming, validity vs. soundness | `references/argument-analysis.md` |
| Generalizing from samples, analogies, statistics, causation | `references/inductive-and-statistical.md` |
| Explanation vs. argument, IBE, scientific reasoning | `references/explanation.md` |
