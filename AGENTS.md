# AGENTS.md

Guidance for AI coding agents (Claude Code, GitHub Copilot, OpenCode, Cursor, Joule, etc.) working with this repository.

## Repository overview

A collection of **skills** for operating **SAP Business Technology Platform (BTP)**. Each skill is a self-contained folder under `skills/` with a concise `SKILL.md` (overview, when to use, and an operation → command table) plus a `references/REFERENCE.md` holding full parameter, flag, and payload detail.

These skills let an agent drive the same operations **directly** by running `btp`, `cf`, `curl`, and `terraform` via its shell/Bash tool — no MCP server required.

> **Execution model:** Read-only operations (list/get/monitor) are safe to run freely. **Always confirm with the user before any destructive operation** (delete, unassign, unbind, remove, create, update).

## Structure

```
skills/
  <skill-name>/           # kebab-case directory
    SKILL.md              # required: frontmatter (name + description) + overview + operation table
    references/
      REFERENCE.md        # optional: full flags/params/endpoints/examples
.claude-plugin/
  plugin.json             # Claude Code plugin manifest
  marketplace.json        # Claude Code marketplace manifest
skills.sh.json            # skills.sh grouping metadata
```

### SKILL.md format

```markdown
---
name: {skill-name}
description: Use when {concrete trigger} — {what this skill covers}.
---

# {Skill Title}

...overview, operations table, common workflows, notes & gotchas...
```

`name` must match the folder name. `description` should begin with "Use when …" and name concrete triggers.

## Installation

### skills.sh (any agent — the "npx skills" installer)

```bash
# install a single skill
npx skills add <owner>/btp-skills --skill btp-subaccounts
# or browse/install interactively
npx skills add <owner>/btp-skills
```

### Claude Code (plugin / marketplace)

```bash
# add this repo as a marketplace, then install the plugin
/plugin marketplace add <owner>/btp-skills
/plugin install btp-skills@btp-skills
```

Local test without publishing:

```bash
claude --plugin-dir ./
claude plugin validate ./
```

### GitHub Copilot

```bash
copilot plugin marketplace add <owner>/btp-skills
copilot plugin install btp-skills@btp-skills
```

### Manual (OpenCode, Cursor, Joule, or copy into any agent)

Copy the skill folder into the agent's skills directory, e.g. for Claude Code:

```bash
cp -r skills/<skill-name> ~/.claude/skills/
```

For agents that read the Open Agent Skills format, point them at `skills/<skill-name>/SKILL.md` or paste its contents into the conversation. If a skill needs network access (the REST-based Destination / Cloud Connector skills), grant the required domains in the agent's capability settings.

## Domains covered

| Domain | Underlying tool | Auth foundation |
|---|---|---|
| BTP | `btp` CLI | `btp login` (see `btp-cli-foundation`) |
| Cloud Foundry | `cf` CLI | `cf api` + `cf login` (see `cf-cli-foundation`) |
| Destination service | REST via `curl` | OAuth token from service key (see `destination-lookup`) |
| Cloud Connector | REST via `curl` | Basic auth against `https://{host}:{port}` |
| Terraform (IaC) | `terraform` + provider | Provider block credentials via env vars (see `btp-terraform`) |

Cross-links between skills use `[[skill-name]]`, referencing the folder name under `skills/`.
