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
cf set-space-role jane@example.com my-org dev SpaceDeveloper --origin sap.ids
# ALWAYS verify — set-*-role can report OK yet add no real member (see origin gotcha)
cf space-users my-org dev
```

## Notes & gotchas
- Org roles: `OrgManager`, `BillingManager`, `OrgAuditor`. Space roles: `SpaceManager`, `SpaceDeveloper`, `SpaceAuditor`, `SpaceSupporter` (beta — manage app lifecycle and bindings).
- `--origin <idp>` selects the identity provider (e.g. `sap.ids`, `sap.default`) — important when the same email exists across multiple IdPs.
- **Origin must match the IdP the user actually exists under, or the assignment silently no-ops.** `cf set-space-role`/`set-org-role` with a wrong `--origin` (e.g. `sap.default` when CF users live under `sap.ids`) prints success but adds **no** member. CF users on SAP BTP are typically under `sap.ids`, even when the subaccount's own trust config only lists `sap.default` — the two namespaces differ. When unsure, check an existing member's origin with `cf space-users`/`cf org-users` (shown in parentheses, e.g. `jane@example.com (sap.ids)`) and reuse that origin.
- **Always verify after a set/unset** with `cf space-users <org> <space>` or `cf org-users <org>` — a reported "OK" is not proof the member was added; only the listing is.
- `--client` targets a technical client (service credential) instead of a user. In `cf space-users`/`cf org-users` these appear as bare GUIDs tagged `(client)` — they are bound service instances, not stray user accounts; don't delete them as cleanup.
- Unsetting roles is a **revocation** — confirm intent, though it is easily reversible.

See `references/REFERENCE.md` for complete parameters and examples.
