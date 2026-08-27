---
name: btp-security
description: Use when managing SAP BTP subaccount authorizations — creating/assigning role collections, assigning roles to collections, configuring identity-provider trust, managing users, or updating security settings.
---

# BTP Security

## Overview
Covers subaccount-level authorization management: **role collections** (bundles of roles assigned to users/groups), **roles** (added to collections from role templates), **trust configurations** (SAML identity provider trust), **users**, and **security settings**. Operations use `btp ... security/*`.

## Prerequisites
- Logged in and targeting the subaccount — see [[btp-cli-foundation]].

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `btp-create-security-role-collection` | `btp create security/role-collection <name> [--description <d>]` | Create a role collection |
| `btp-list-security-role-collection` | `btp list security/role-collection` | List role collections |
| `btp-get-security-role-collection` | `btp get security/role-collection <name>` | Get a role collection |
| `btp-update-security-role-collection` | `btp update security/role-collection <name> --description <d>` | Update a collection's description |
| `btp-delete-security-role-collection` | `btp delete security/role-collection <name>` | Delete a role collection |
| `btp-assign-security-role-collection` | `btp assign security/role-collection <name> --to-user <email>` | Assign collection to user/group |
| `btp-unassign-security-role-collection` | `btp unassign security/role-collection <name> --from-user <email>` | Unassign collection |
| `btp-add-security-role` | `btp add security/role <name> --to-role-collection <n> --of-app <id> --of-role-template <t>` | Add a role to a collection |
| `btp-list-security-role` | `btp list security/role` | List roles |
| `btp-remove-security-role` | `btp remove security/role <name> --from-role-collection <n> --of-app <id> --of-role-template <t>` | Remove a role from a collection |
| `btp-create-security-trust` | `btp create security/trust --idp <tenant>` | Create IdP trust (IAS tenant subdomain) |
| `btp-list-security-trust` | `btp list security/trust` | List trust configurations |
| `btp-get-security-trust` | `btp get security/trust <origin>` | Get a trust configuration |
| `btp-delete-security-trust` | `btp delete security/trust <origin>` | Delete a trust configuration |
| `btp-update-security-trust` | `btp update security/trust <origin>` | Update a trust configuration |
| `btp-list-security-user` | `btp list security/user` | List users |
| `btp-get-security-user` | `btp get security/user <email>` | Get user details |
| `btp-delete-security-user` | `btp delete security/user <email>` | Delete a user |
| `btp-list-security-settings` | `btp list security/settings` | Show security settings |
| `btp-update-security-settings` | `btp update security/settings` | Update security settings |

## Common workflows
**Build a role collection and assign it:**
```bash
btp create security/role-collection "ShopAdmin" --description "Shop admins"
btp add security/role "Admin" --to-role-collection "ShopAdmin" \
  --of-app "shop!t123" --of-role-template "Admin"
btp assign security/role-collection "ShopAdmin" --to-user jane@example.com
```

## Notes & gotchas
- Role-collection assignment requires **either** `--to-user` **or** `--to-group` (not necessarily both); add `--of-idp` to specify the identity provider.
- Adding a role uses `btp add security/role`; removing uses `btp remove security/role`. Both need the role name (positional), `--to-role-collection`/`--from-role-collection`, `--of-app`, and `--of-role-template`.
- Trust creation (`btp create security/trust`) takes `--idp <tenant-subdomain>` — the SAP Cloud Identity Services tenant name.
- Deletes (`role-collection`, `trust`) confirm with a prompt; `trust` supports `--confirm` to skip it. **Confirm with the user before deleting.**

See `references/REFERENCE.md` for complete parameters and examples.
