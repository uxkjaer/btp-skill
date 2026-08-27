---
name: cf-spaces
description: Use when listing, inspecting, creating, deleting, or renaming Cloud Foundry spaces within an org on SAP BTP.
---

# Cloud Foundry Spaces

## Overview
Manages Cloud Foundry spaces — the deployment units within an org where apps and service instances live. Operations use the `cf` space commands.

## Prerequisites
- Connected and targeting an org — see [[cf-cli-foundation]] and [[cf-orgs]].

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `cf-spaces` | `cf spaces` | List spaces in the targeted org |
| `cf-space` | `cf space <space>` | Show details of one space |
| `cf-create-space` | `cf create-space <space>` | Create a new space |
| `cf-delete-space` | `cf delete-space <space>` | Delete a space |
| `cf-rename-space` | `cf rename-space <space> <new>` | Rename a space |

## Common workflows
```bash
cf create-space dev -o my-org
cf target -o my-org -s dev
cf space dev --guid
```

## Notes & gotchas
- `cf create-space -o <org>` / `cf delete-space -o <org>` let you act on a space outside the currently targeted org.
- `cf delete-space -f` skips confirmation and **deletes all apps and services in the space** — **confirm with the user before deleting**.
- `cf space <space> --security-group-rules` shows the applied security-group rules.

See `references/REFERENCE.md` for complete parameters and examples.
