---
name: btp-directories
description: Use when creating, listing, inspecting, updating, or deleting SAP BTP directories — directories group subaccounts within a global account.
---

# BTP Directories

## Overview
Directories are containers that group subaccounts within a BTP global account, letting you organize accounts and manage entitlements/authorizations hierarchically. All operations use `btp ... accounts/directory`.

## Prerequisites
- Logged in to a global account — see [[btp-cli-foundation]].

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `btp-create-accounts-directory` | `btp create accounts/directory --display-name <name> [--features <list>] [--directory-admins <json>] [--labels <json>]` | Create a new directory |
| `btp-list-accounts-directory` | `btp get accounts/global-account --show-hierarchy` | List all directories (there is no `btp list accounts/directory`; directories appear in the hierarchy tree) |
| `btp-get-accounts-directory` | `btp get accounts/directory <id>` | Get details of one directory |
| `btp-update-accounts-directory` | `btp update accounts/directory <id>` | Update display name / description |
| `btp-delete-accounts-directory` | `btp delete accounts/directory <id>` | Delete a directory |

## Common workflows
**Create a directory then a subaccount inside it:**
```bash
btp create accounts/directory --display-name "Team A"
# note the returned directory ID, then:
btp create accounts/subaccount --display-name "sa-teama-dev" --region eu10 --subdomain sd-teama-dev --directory <dir-id>
```
See [[btp-subaccounts]] to add subaccounts and [[btp-entitlements]] to assign entitlements at the directory level.

## Notes & gotchas
- The ID of a directory is a positional argument, not a `--directory` flag: `btp get accounts/directory <id>`.
- `--parent-directory` lets you nest a directory under another directory.
- Deletion prompts for confirmation unless `--confirm` is passed — **confirm with the user first**.
- `--features` on create enables directory-level entitlement management (`DEFAULT` = no features, `ENTITLEMENTS` = manage entitlements, `AUTHORIZATIONS` = manage authorizations).
- `--directory-admins` takes a JSON array of email addresses: `'["admin@example.com"]'`.
- `--labels` takes a JSON object: `'{"key":["value1","value2"]}'`.
- There are no `btp assign/unassign accounts/directory` commands. Directory admin assignments are done via `btp assign security/role-collection`.

See `references/REFERENCE.md` for complete parameters and examples.
