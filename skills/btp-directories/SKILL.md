---
name: btp-directories
description: Use when creating, listing, inspecting, updating, or deleting SAP BTP directories, or assigning directory administrators/members — directories group subaccounts within a global account.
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
| `btp-list-accounts-directory` | `btp list accounts/directory` | List all directories in the global account |
| `btp-get-accounts-directory` | `btp get accounts/directory --directory <id>` | Get details of one directory |
| `btp-update-accounts-directory` | `btp update accounts/directory --directory <id>` | Update display name / description |
| `btp-delete-accounts-directory` | `btp delete accounts/directory --directory <id>` | Delete a directory |
| `btp-assign-accounts-directory` | `btp assign accounts/directory --directory <id> --user <email> --role <role>` | Assign an admin/member |
| `btp-unassign-accounts-directory` | `btp unassign accounts/directory --directory <id> --user <email> --role <role>` | Remove an admin/member |

## Common workflows
**Create a directory then a subaccount inside it:**
```bash
btp create accounts/directory --display-name "Team A"
# note the returned directory ID, then:
btp create accounts/subaccount --display-name "sa-teama-dev" --region eu10 --subdomain sd-teama-dev --directory <dir-id>
```
See [[btp-subaccounts]] to add subaccounts and [[btp-entitlements]] to assign entitlements at the directory level.

## Notes & gotchas
- Roles are limited to `directory-admin` or `directory-member`.
- `--parent` lets you nest a directory under another directory.
- Deletion prompts for confirmation unless `--confirm` is passed — **confirm with the user first**.
- `--features` on create enables directory-level entitlement management (`DEFAULT` = no features, `ENTITLEMENTS` = manage entitlements, `AUTHORIZATIONS` = manage authorizations).
- `--directory-admins` takes a JSON array of email addresses: `'["admin@example.com"]'`.
- `--labels` takes a JSON array: `'[{"key":["value1","value2"]}]'`.

See `references/REFERENCE.md` for complete parameters and examples.
