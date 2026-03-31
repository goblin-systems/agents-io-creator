# agents-io-creator

> Converts existing repositories, AI agent configurations, and skills into agents-io compatible agent definitions.

## What it does

This agent scans your project for existing AI coding agent configurations — CLAUDE.md, AGENTS.md, .cursorrules, .kiro agents, Copilot instructions, Cline rules, skills, and more — then converts them into properly structured agents-io compatible agents.

It handles the full migration workflow:

1. Discovers all agent-like content in your project
2. Analyzes the content and proposes a migration plan
3. Identifies skills that might be better as agents
4. Asks whether to create a single agent or multiple agents
5. Scaffolds new agents using `npx agents-io@latest init`
6. Converts and restructures the source content into valid agent definitions
7. Validates the output with `npx agents-io@latest validate`

## Supported source formats

- **Codex** — `AGENTS.md`
- **Claude Code** — `CLAUDE.md`, `.claude/agents/`
- **Cursor** — `.cursorrules`, `.cursor/rules`
- **GitHub Copilot** — `.github/copilot-instructions.md`
- **Kiro** — `.kiro/agents/*.json`
- **OpenCode** — `opencode.json` + `agents/`
- **Aider** — `.aider*` config files
- **Cline / Roo Code** — `.clinerules`, `.cline/`, `.roo/`, `.roomodes`
- **Skills** — `SKILL.md` files (suggests conversion when a skill is actually an agent)
- **Generic** — `system-prompt.md`, `instructions.md`, and similar files

## Install

```bash
npx agents-io@latest add goblin-systems/agents-io-migrator
```

This installs the agent into whichever AI coding tools you have configured (Claude Code, OpenCode, Codex, Kiro). The CLI will detect your tools automatically and prompt you to choose where to install.

## Usage

After installation, invoke the agent in your AI coding tool and ask it to migrate your existing configurations. It will scan your project and walk you through the conversion interactively.

## Files

- `agent.md` — the agent definition
- `README.md` — this file
