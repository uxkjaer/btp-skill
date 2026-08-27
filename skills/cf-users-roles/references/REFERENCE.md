# Cloud Foundry Users & Roles — Reference

## cf-org-users
Lists all users in an organization and their roles.
```bash
cf org-users <org> [-a]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `org` | *(positional)* | yes | The name of the organization. |
| `all` | `-a` | no | List all users with any role. |

## cf-space-users
Lists all users in a space and their roles. Use this to **verify** after any `set-*-role`/`unset-*-role` — the command prints an origin in parentheses per user (e.g. `jane@example.com (sap.ids)`), and bare GUIDs tagged `(client)` are bound service instances, not user accounts.
```bash
cf space-users <org> <space>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `org` | *(positional)* | yes | The name of the organization. |
| `space` | *(positional)* | yes | The name of the space. |

## cf-set-org-role
Assigns an organization role to a user.
```bash
cf set-org-role <username> <org> <OrgManager|BillingManager|OrgAuditor> [--client] [--origin <idp>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `username` | *(positional)* | yes | The username of the user. |
| `org` | *(positional)* | yes | The name of the organization. |
| `role` | *(positional)* | yes | `OrgManager`, `BillingManager`, or `OrgAuditor`. |
| `client` | `--client` | no | Assign role to a client instead of a user. |
| `origin` | `--origin` | no | The identity provider origin (e.g. `sap.ids`, `sap.default`). Must match the IdP the user actually exists under. A wrong origin (e.g. `sap.default` when CF users live under `sap.ids`) prints success but adds **no** member — always confirm with `cf space-users`. |

## cf-unset-org-role
Removes an organization role from a user.
```bash
cf unset-org-role <username> <org> <OrgManager|BillingManager|OrgAuditor> [--client] [--origin <idp>]
```
Parameters identical to `cf-set-org-role` (role = the role to remove).

## cf-set-space-role
Assigns a space role to a user.
```bash
cf set-space-role <username> <org> <space> <SpaceManager|SpaceDeveloper|SpaceAuditor|SpaceSupporter> [--client] [--origin <idp>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `username` | *(positional)* | yes | The username of the user. |
| `org` | *(positional)* | yes | The name of the organization. |
| `space` | *(positional)* | yes | The name of the space. |
| `role` | *(positional)* | yes | `SpaceManager`, `SpaceDeveloper`, `SpaceAuditor`, or `SpaceSupporter` (beta). |
| `client` | `--client` | no | Assign role to a client instead of a user. |
| `origin` | `--origin` | no | The identity provider origin (e.g. `sap.ids`, `sap.default`). Must match the IdP the user actually exists under. A wrong origin (e.g. `sap.default` when CF users live under `sap.ids`) prints success but adds **no** member — always confirm with `cf space-users`. |

## cf-unset-space-role
Removes a space role from a user.
```bash
cf unset-space-role <username> <org> <space> <SpaceManager|SpaceDeveloper|SpaceAuditor|SpaceSupporter> [--client] [--origin <idp>]
```
Parameters identical to `cf-set-space-role` (role = the role to remove).
