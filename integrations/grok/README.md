# Grok Build Integration

[Grok Build](https://x.ai/cli) is xAI's terminal-native coding agent (`grok`
CLI, model `grok-build-0.1`). Each agency agent is rendered as a standalone
Markdown **subagent** file with `name` and `description` frontmatter, which
Grok Build discovers from its agents directory.

The generated files come from `scripts/convert.sh --tool grok`, which writes
one Markdown file per agency agent into `integrations/grok/agents/`. Those
generated files are not committed (see `.gitignore`); regenerate them locally.

## Generate

From the repository root:

```bash
./scripts/convert.sh --tool grok
```

## Install

```bash
./scripts/install.sh --tool grok
```

Subagents install to `~/.grok/agents/<slug>.md` (user scope) — the directory
Grok Build reads subagents from. Use `--division` / `--agent` to install a
subset, or set `GROK_AGENTS_DIR` to override the destination.

Project-scoped install (run from your project root):

```bash
GROK_AGENTS_DIR=.grok/agents ./scripts/install.sh --tool grok
```

Custom user home (if your Grok config lives elsewhere):

```bash
GROK_HOME=~/.config/grok ./scripts/install.sh --tool grok
```

## Verify

Grok Build loads project configuration from `.grok/` in the directory it is
started in. After installing, confirm the subagents are discovered:

```bash
grok inspect
```

`grok inspect` lists the config sources, `AGENTS.md` instructions, skills,
plugins, hooks, MCP servers — and the subagents under `.grok/agents/`.

## File Format

Each subagent is a Markdown file with YAML frontmatter (`name` and
`description` are required by Grok Build; `tools` is emitted only when present
in the source) and the agent persona as the body:

```markdown
---
name: 'frontend-developer'
description: 'Expert frontend developer specializing in modern web technologies, React/Vue/Angular frameworks, UI implementation, and performance optimization'
---
...agent body...
```

The `.grok/agents/` directory is **flat** — Grok Build loads only `*.md` files
directly inside it, never nested subdirectories. This output is byte-identical
to the ZCode/Qwen `zcode-md` shape, so the Agency Agents app renders it
natively.

## Skills

Grok Build also loads Agent Skills (`~/.grok/skills/agency-<slug>/SKILL.md`).
That form is generated separately by `--tool grok-skills`; both can be
installed side by side. See [grok-skills/README.md](../grok-skills/README.md).

## Notes

- The `grok` binary is installed with `curl -fsSL https://x.ai/cli/install.sh | bash`
  (macOS/Linux/WSL) or `irm https://x.ai/cli/install.ps1 | iex` (Windows).
- In headless/CI environments, authenticate with `GROK_CODE_XAI_API_KEY`
  instead of the browser OAuth flow.
- See [Grok for Builders](https://grok.com/builders) for the developer program.
