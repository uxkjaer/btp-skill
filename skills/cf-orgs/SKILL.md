---
name: cf-orgs
description: Use when listing, inspecting, creating, deleting, or renaming Cloud Foundry organizations on SAP BTP.
---

# Cloud Foundry Orgs

## Overview
Manages Cloud Foundry organizations — the top-level tenancy grouping spaces, quotas, and users. Operations use the `cf` org commands.

## Prerequisites
- Connected and authenticated — see [[cf-cli-foundation]].

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `cf-orgs` | `cf orgs` | List all orgs you can access |
| `cf-org` | `cf org <org>` | Show details of one org |
| `cf-create-org` | `cf create-org <org>` | Create a new org |
| `cf-delete-org` | `cf delete-org <org>` | Delete an org |
| `cf-rename-org` | `cf rename-org <org> <new>` | Rename an org |

## Common workflows
```bash
cf orgs
cf create-org my-org -q trial
cf org my-org --guid
```
Then create spaces inside it — see [[cf-spaces]].

## Notes & gotchas
- `cf create-org -q <quota>` assigns an org quota plan (see [[cf-diagnostics]] for `cf quotas`).
- `cf delete-org -f` skips the confirmation prompt and **also deletes all spaces, apps, and service instances** in it — **confirm with the user before deleting**.

See `references/REFERENCE.md` for complete parameters and examples.
