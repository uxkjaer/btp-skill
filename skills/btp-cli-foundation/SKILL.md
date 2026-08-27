---
name: btp-cli-foundation
description: Use when logging in to an SAP BTP global account, setting up the btp CLI, or checking how BTP commands are executed — the required first step before any other btp operation.
---

# BTP CLI Foundation

## Overview
Every BTP operation runs through the `btp` CLI, which must be authenticated against a global account before use. This skill covers login and the session model that all other `btp-*` skills depend on.

## Prerequisites
- The `btp` CLI installed (`btp --version` to check).
- Credentials for an SAP BTP global account (SSO, or user/password, optionally via a custom identity provider).

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `btp-login` | `btp login --url https://cli.btp.cloud.sap/ --sso` | Log in to a BTP global account |
| `get-execution-mode` | *(n/a as a skill)* | In the MCP server this reported `terminal` vs `execute`. As a skill, Claude runs commands directly via Bash — there is no mode to query. |
| `btp-logout` | `btp logout` | Log out of the global account |
| `btp-help` | `btp help` | Show help (also `btp help all`, `btp help <action>`, `btp help <action> <group/object>`) |
| `btp-set-config` | `btp set config` | Change persistent configuration |
| `btp-target-directory` | `btp target --directory <id>` | Target a directory |

## Common workflows
**Standard login (SSO):**
```bash
btp login --url https://cli.btp.cloud.sap/ --sso
```
Follow up with `btp target` (set global-account / subaccount context), then list resources: see [[btp-subaccounts]], [[btp-directories]], [[btp-entitlements]].

**Login with a custom identity provider + subdomain:**
```bash
btp login --url https://cli.btp.cloud.sap/ --sso --idp <origin-key> --subdomain <ga-subdomain>
```

## Notes & gotchas
- The canonical CLI URL is `https://cli.btp.cloud.sap/`.
- Prefer `--sso`. Only use `--user <email> --password <pw>` when SSO is unavailable; avoid passing secrets on the command line where possible.
- After login, set your working context with `btp target --global-account <subdomain>` and, for subaccount-scoped commands, `btp target --subaccount <id>`. Many commands accept `--subaccount`/`--directory` explicitly instead.
- After logging in to BTP you will usually also log in to Cloud Foundry — see [[cf-cli-foundation]].

See `references/REFERENCE.md` for the full login parameter list.

## Global OPTIONS
These flags can be placed before the action on any command:
| Option | Description |
|---|---|
| `--format json` | Machine-readable JSON output (recommended for scripting) |
| `--verbose` | Detailed output for debugging |
| `--config <path>` | Path to configuration file |
| `--info` | Show version, URL, and currently targeted account info |
| `--version` | Print the btp CLI version |
| `--help` / `-h` | Show help for the command |
