# Grok Build Skills Integration

[Grok Build](https://x.ai/cli) is xAI's terminal-native coding agent (`grok`
CLI, model `grok-build-0.1`). Besides subagents, Grok Build loads **Agent
Skills**: one directory per skill under `.grok/skills/`, each holding a
`SKILL.md` with `name` and `description` frontmatter. This integration renders
every agency agent in that skill form.

The generated files come from `scripts/convert.sh --tool grok-skills`, which
writes `integrations/grok-skills/agency-<slug>/SKILL.md` for each agency agent.
Those generated files are not committed (see `.gitignore`); regenerate them
locally.

## Generate

From the repository root:

```bash
./scripts/convert.sh --tool grok-skills
```

## Install

```bash
./scripts/install.sh --tool grok-skills
```

Skills install to `~/.grok/skills/agency-<slug>/SKILL.md` (user scope) — the
directory Grok Build scans recursively for skills. Use `--division` /
`--agent` to install a subset, or set `GROK_SKILLS_DIR` to override the
destination.

Project-scoped install (run from your project root):

```bash
GROK_SKILLS_DIR=.grok/skills ./scripts/install.sh --tool grok-skills
```

Custom user home (if your Grok config lives elsewhere):

```bash
GROK_HOME=~/.config/grok ./scripts/install.sh --tool grok-skills
```

## Verify

Grok Build loads project configuration from `.grok/` in the directory it is
started in. After installing, confirm the skills are discovered:

```bash
grok inspect
```

`grok inspect` lists the config sources, `AGENTS.md` instructions, skills,
plugins, hooks, MCP servers — and the skills under `.grok/skills/`.

## File Format

Each skill is a directory whose name matches the `name` in its `SKILL.md`
(`agency-<slug>` in both places, as Agent Skills hosts expect), with the agent
persona as the body:

```markdown
---
name: 'agency-frontend-developer'
description: 'Expert frontend developer specializing in modern web technologies, React/Vue/Angular frameworks, UI implementation, and performance optimization'
---
...agent body...
```

Grok Build scans `.grok/skills/` **recursively**, so nested
`agency-<slug>/SKILL.md` directories are found — unlike `.grok/agents/`, which
is flat. This output is byte-identical to the `skill-md` shape used by
Antigravity, Osaurus and DeepSeek Harness, so the same files serve those hosts.

## Subagents or skills?

Both forms are available and can be installed together:

| Form | Command | Lands in | Loaded as |
|------|---------|----------|-----------|
| Subagents | `--tool grok` | `~/.grok/agents/<slug>.md` | a named subagent Grok can delegate to |
| Skills | `--tool grok-skills` | `~/.grok/skills/agency-<slug>/SKILL.md` | a skill Grok activates in conversation |

See [grok/README.md](../grok/README.md) for the subagent form.

## Notes

- The `grok` binary is installed with `curl -fsSL https://x.ai/cli/install.sh | bash`
  (macOS/Linux/WSL) or `irm https://x.ai/cli/install.ps1 | iex` (Windows).
- In headless/CI environments, authenticate with `GROK_CODE_XAI_API_KEY`
  instead of the browser OAuth flow.
- See [Grok for Builders](https://grok.com/builders) for the developer program.
