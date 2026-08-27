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
| `btp-create-security-role-collection` | `btp create security/role-collection --name <n> --description <d>` | Create a role collection |
| `btp-list-security-role-collection` | `btp list security/role-collection` | List role collections |
| `btp-get-security-role-collection` | `btp get security/role-collection --name <n>` | Get a role collection |
| `btp-update-security-role-collection` | `btp update security/role-collection --name <n> --description <d>` | Update a collection's description |
| `btp-delete-security-role-collection` | `btp delete security/role-collection --name <n>` | Delete a role collection |
| `btp-assign-security-role-collection` | `btp assign security/role-collection --role-collection-name <n> --user <email>` | Assign collection to user/group |
| `btp-unassign-security-role-collection` | `btp unassign security/role-collection --role-collection-name <n> --user <email>` | Unassign collection |
| `btp-assign-security-role` | `btp assign security/role --role-collection-name <n> --role-name <r> --role-template-name <t> --app-name <a>` | Add a role to a collection |
| `btp-list-security-role` | `btp list security/role` | List roles |
| `btp-unassign-security-role` | `btp unassign security/role --role-collection-name <n> --role-name <r> --role-template-name <t> --app-name <a>` | Remove a role from a collection |
| `btp-create-security-trust` | `btp create security/trust --idp <n> --metadata-file <path>` | Create IdP trust |
| `btp-list-security-trust` | `btp list security/trust` | List trust configurations |
| `btp-get-security-trust` | `btp get security/trust --idp <n>` | Get a trust configuration |
| `btp-delete-security-trust` | `btp delete security/trust --idp <n>` | Delete a trust configuration |
| `btp-update-security-trust` | `btp update security/trust <origin>` | Update a trust configuration |
| `btp-list-security-user` | `btp list security/user` | List users |
| `btp-get-security-user` | `btp get security/user <email>` | Get user details |
| `btp-delete-security-user` | `btp delete security/user <email>` | Delete a user |
| `btp-list-security-settings` | `btp list security/settings` | Show security settings |
| `btp-update-security-settings` | `btp update security/settings` | Update security settings |

## Common workflows
**Build a role collection and assign it:**
```bash
btp create security/role-collection --name "ShopAdmin" --description "Shop admins"
btp assign security/role --role-collection-name "ShopAdmin" \
  --role-name "Admin" --role-template-name "Admin" --app-name "shop!t123"
btp assign security/role-collection --role-collection-name "ShopAdmin" --user jane@example.com
```

## Notes & gotchas
- Role-collection assignment requires **either** `--user` **or** `--user-group` (not necessarily both); add `--origin` to specify the identity provider.
- Adding a role needs all four coordinates: role name, role template name, and the providing app name.
- Trust creation reads a SAML metadata XML file from `--metadata-file`.
- Deletes (`role-collection`, `trust`) prompt unless `--confirm` — **confirm with the user first**.

See `references/REFERENCE.md` for complete parameters and examples.
