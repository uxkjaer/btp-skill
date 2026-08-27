---
name: btp-subaccounts
description: Use when creating or listing SAP BTP subaccounts, getting/updating/deleting a subaccount, moving one between directories, or assigning subaccount administrators/members.
---

# BTP Subaccounts

## Overview
Subaccounts are the primary unit of isolation in BTP — each has its own region, subdomain, entitlements, and users. All operations use `btp ... accounts/subaccount`.

## Prerequisites
- Logged in to a global account — see [[btp-cli-foundation]].

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `btp-create-accounts-subaccount` | `btp create accounts/subaccount --display-name <n> --region <r> --subdomain <s>` | Create a subaccount |
| `btp-list-accounts-subaccount` | `btp list accounts/subaccount` | List all subaccounts |
| `btp-get-accounts-subaccount` | `btp get accounts/subaccount <id>` | Get details of one subaccount |
| `btp-update-accounts-subaccount` | `btp update accounts/subaccount <id>` | Update display name / description |
| `btp-delete-accounts-subaccount` | `btp delete accounts/subaccount <id>` | Delete a subaccount |
| `btp-move-accounts-subaccount` | `btp move accounts/subaccount <id> --to-directory <dir-id>` | Move into a directory |

## Common workflows
**Create a subaccount → entitle it → create a CF environment:**
```bash
btp create accounts/subaccount --display-name "sa-shop-dev" --region eu10 --subdomain sd-shop-dev
# then assign entitlements — see [[btp-entitlements]]
# then create the Cloud Foundry environment instance — see [[btp-environments]]
```

## Notes & gotchas
- The ID of a subaccount is a positional argument, not a `--subaccount` flag: `btp get accounts/subaccount <id>`.
- There are no `btp assign/unassign accounts/subaccount` commands. Subaccount admin/member assignments are done via `btp assign security/role-collection`.
- **Naming convention** (`Naming_convention.md`): subaccount display name `sa-<name>`, subdomain `sd-<name>`.
- `--region` is required at creation and immutable (e.g. `eu10`, `us10`, `eu11`).
- `--subdomain` must be unique within the global account and immutable.
- `--used-for-production true` flags mission-critical accounts (helps the cloud operator during incidents). `--beta-enabled true` cannot be reverted — never use in production.
- `--subaccount-admins` takes a JSON array of emails: `'["jane@example.com"]'`. `--labels` takes a JSON object: `'{"costcenter":["1234"]}'`.
- Roles: `subaccount-admin` or `subaccount-member` (assigned via `btp assign security/role-collection`).
- Deletion prompts unless `--confirm` — **confirm with the user first**.

See `references/REFERENCE.md` for complete parameters (including the full `used-for-production`, `labels`, and `subaccount-admins` descriptions) and examples.
