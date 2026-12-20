# shaughv-code

Emmett Shaughnessy's personal Claude Code and Codex plugin. Bundles every custom SHAUGHV skill into a single source of truth so Claude Code, Codex, and any agent that respects the same skills layout can pick up updates from one repo.

## Install

### Claude Code install

For first-time install — paste these two lines into any Claude Code session:

```text
/plugin marketplace add RealEmmettS/shaughv-code
/plugin install shaughv-code@shaughv-code
```

Claude Code loads matching skills and includes the `/shaughv-code:create-video` command. Neither plugin bundles MCP servers.

**Optional follow-up:** for the Remotion team's official skill set, run `npx skills add remotion-dev/skills` separately. Those skills aren't bundled here so they stay upstream-controlled.

### Codex install

For first-time install in Codex, run:

```bash
codex plugin marketplace add RealEmmettS/shaughv-code
codex plugin add shaughv-code@shaughv-code
```

Codex installs the generated package under `plugins/shaughv-code/`. Both
plugins include the same 27 skills. The video command is exclusive to Claude Code.

### Alternative: install skills-only with `npx skills`

If you're using another agent (Cursor, OpenCode, Gemini CLI, and ~50 others), or you only want the skills without plugin marketplace metadata, install via the [`skills`](https://skills.sh) CLI:

```bash
npx skills add RealEmmettS/shaughv-code
```

Defaults to a project install at `.claude/skills/` (or your agent's equivalent — the CLI auto-detects). Add `-g` for a global install at `~/.claude/skills/`. Update later with `npx skills update`. Use the Claude Code marketplace flow above when you also want the slash command.

### One skill for SHAUGHV design and CDN usage

[Download shaughv-cdn](https://cdn.shaughv.com/skills/shaughv-cdn/shaughv-cdn.skill)
and extract the complete folder into your agent’s skill directory, or install it with the CLI.

```bash
npx skills add RealEmmettS/shaughv-code --skill shaughv-cdn -g
```

[Quickstart](https://cdn.shaughv.com/quickstart#install-the-cdn-skill) covers
manual installation and updates. Use `shaughv-cdn` for both site design and
animated marks. Current CDN guidance takes precedence. Design the structure and
interactions for the brief. The skill includes the CDN artwork, paired footer,
mark renderers and motion studies. It supplies no preset site layout.

## Update

### Claude Code update

If you already have it installed and just want to pick up the latest version — paste these two lines into any Claude Code session:

```text
/plugin marketplace update shaughv-code
/reload-plugins
```

If a new skill or command doesn't show up after `/reload-plugins`, restart Claude Code — commands may require a fresh session.

### Codex update

If you installed through Codex, refresh the marketplace snapshot and reinstall the plugin:

```bash
codex plugin marketplace upgrade shaughv-code
codex plugin add shaughv-code@shaughv-code
```

Start a fresh Codex thread after reinstalling so new or changed skills are loaded.

For Claude Code development, run this from the repository root.

```bash
claude --plugin-dir .
```

If you originally installed with `npx skills add`, update with `npx skills update` (add `-g` if you installed globally).

## What to use

Skills load when relevant. To choose one explicitly, try
`$shaughv-code:learn` in Codex or `/shaughv-code:learn` in Claude Code.

| Task | Skills |
| --- | --- |
| Learn or communicate | `learn`, `ttdr`, `handoff` |
| Design a prompt, evaluate a claim or get unstuck | `agentic-prompt-engineering`, `critical-thinking`, `logical-reasoning`, `loop-escape` |
| Plan work | `personal-productivity`, `workflow-optimization` |
| Open and manage a [SHAUGHV Tasks board](#shaughv-tasks) | `tasks-start`, `tasks-create`, `tasks-update`, `tasks-remove` |
| Find the right board, track work and share project notes | `tasks-boards`, `tasks-management`, `tasks-memory` |
| Build and review software | `debugging-framework`, `defensive-programming`, `code-design-patterns`, `naming-conventions`, `security-check`, `git-workflow` |
| Build a site or lay out text | `shaughv-cdn`, `pretext` |
| Make, edit and upscale artwork | `nano-banana`, `nano-banana-parallax`, `quiver-ai` |

Ask `learn` for an explanation, a quiz that waits for your answer, or feedback
on your own example. Journals are optional. For long answers, `ttdr` can help
put the takeaway first without imposing a template. Use `debugging-framework`
for both bug reports and fixes.

The [prompt migration notes](skills/agentic-prompt-engineering/references/model-overlays.md)
link to OpenAI's GPT-6.3 Astra and Anthropic's Claude Fable 5.2 guidance.
The short skill instructions point to detailed references for specific tasks.

### SHAUGHV Tasks

With Node.js 22.20 or later, open a project and ask **“Open my task board.”**
You can also use `$shaughv-code:tasks-start` in Codex or
`/shaughv-code:tasks-start` in Claude Code. [SHAUGHV Tasks](https://shaughv.com/tasks)
is included in both plugins. You can skip the standalone install.

Setup keeps the board and shared notes in `.tasks/`. New Git boards are
shareable by default. Ask for a personal board on first setup to keep it local.
Project hooks are optional. Each explicit start checks for a stable Tasks
update. Ask to open offline to use the bundled or installed board without a check.

### QuiverAI

For SVG work use **Base** (`arrow-2.5`) by default. **HD/Premium**
(`arrow-2.5-telos`) handles detailed illustrations and complex edits.
See the [API guide](skills/quiver-ai/references/api-reference.md) for
operations and token pricing. These are the only two model choices.

### Nano Banana

Both skills come from the [SHAUGHV CDN catalog](https://cdn.shaughv.com/recommended-skills/catalog.json).
Their entry points are shortened here. The scripts and supporting materials
ship with the plugin. See [Nano Banana's notice](skills/nano-banana/NOTICE.txt)
and [Parallax's notice](skills/nano-banana-parallax/NOTICE.txt).

- Nano Banana 3 handles image creation, editing and upscaling with Python 3. Local utilities may need Pillow and NumPy.
- Parallax uses Node.js 22 or later. In a writable copy of its `scripts/`
  folder run `npm ci` and, for browser checks, `npx playwright install chromium`.
- Live generation sends inputs to Gemini and incurs charges. Configure
  `GEMINI_API_KEY` or `GOOGLE_API_KEY` in the environment. Local cleanup,
  layout and inspection do not require a Gemini key.

## Claude Code command

`/shaughv-code:create-video` scaffolds a Remotion Recorder project with
`npx create-video@latest --recorder`, then runs `npx remotion add @remotion/web-renderer`
inside the new project.

## Maintaining the bundle

Edit [skills](skills/), [assets](assets/) and the [Codex manifest](.codex-plugin/plugin.json)
at the root. Regenerate the tracked Codex package and check it with

```sh
pwsh ./build-codex-plugin.ps1
pwsh ./build-codex-plugin.ps1 -Check
```

See [project status and release workflow](CODEX_PROJECT.md) and the
[technical](CHANGELOG.md) and [plain-English](HUMAN_CHANGELOG.md) changelogs.

## Author

[Emmett Shaughnessy](https://emmetts.dev) · `hey@emmetts.dev` · [@RealEmmettS](https://github.com/RealEmmettS)
