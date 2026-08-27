---
name: cf-users-roles
description: Use when listing Cloud Foundry org/space users or granting/revoking org and space roles (OrgManager, SpaceDeveloper, etc.) for a user or client on SAP BTP.
---

# Cloud Foundry Users & Roles

## Overview
Manages Cloud Foundry authorization: listing users and their roles at org/space level, and setting/unsetting org roles (`OrgManager`, `BillingManager`, `OrgAuditor`) and space roles (`SpaceManager`, `SpaceDeveloper`, `SpaceAuditor`).

## Prerequisites
- Connected and authenticated — see [[cf-cli-foundation]].

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `cf-org-users` | `cf org-users <org>` | List users & roles in an org |
| `cf-space-users` | `cf space-users <org> <space>` | List users & roles in a space |
| `cf-set-org-role` | `cf set-org-role <user> <org> <role>` | Grant an org role |
| `cf-unset-org-role` | `cf unset-org-role <user> <org> <role>` | Revoke an org role |
| `cf-set-space-role` | `cf set-space-role <user> <org> <space> <role>` | Grant a space role |
| `cf-unset-space-role` | `cf unset-space-role <user> <org> <space> <role>` | Revoke a space role |

## Common workflows
```bash
cf set-org-role jane@example.com my-org OrgManager --origin sap.ids
cf set-space-role jane@example.com my-org dev SpaceDeveloper
cf space-users my-org dev
```

## Notes & gotchas
- Org roles: `OrgManager`, `BillingManager`, `OrgAuditor`. Space roles: `SpaceManager`, `SpaceDeveloper`, `SpaceAuditor`.
- `--origin <idp>` selects the identity provider (e.g. `sap.ids`, `sap.default`) — important when the same email exists across multiple IdPs.
- `--client` targets a technical client (service credential) instead of a user.
- Unsetting roles is a **revocation** — confirm intent, though it is easily reversible.

See `references/REFERENCE.md` for complete parameters and examples.
