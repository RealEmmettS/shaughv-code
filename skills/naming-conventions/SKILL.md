---
name: naming-conventions
description: Apply SHAUGHV, RealEmmettS or QubeTX naming conventions to identifiers, files, repositories, branches, migrations and commits. Use for naming reviews, renames or cleaning up exported filenames.
---

# Name for the next reader

Follow project and language conventions. Use the entity's meaning, units
or scope where they prevent ambiguity. Prefer a verb for an action and a
positive predicate for a boolean. Check nearby names and collisions before
a shared rename. Preserve public compatibility, paths and imports.

For SHAUGHV projects, default to kebab-case repository names, Conventional
Commits and the established case for root files such as README.md. Respect
a configured branch prefix. For exports, replace tool timestamps and copy
markers with a descriptive name when renaming is requested. For a case-only
rename on a case-insensitive filesystem, use an intermediate name.

Details by task: [identifiers](references/code-identifiers.md),
[files and archives](references/files-and-folders.md),
[Git](references/git-branches-commits.md), [audit](references/naming-audit.md)
and [rationale](references/rationale.md). For brand tokens use the project's
design system and current SHAUGHV CDN catalog.
