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
Lists all users in a space and their roles.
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
| `origin` | `--origin` | no | The identity provider origin (e.g. `sap.ids`, `sap.default`). |

## cf-unset-org-role
Removes an organization role from a user.
```bash
cf unset-org-role <username> <org> <OrgManager|BillingManager|OrgAuditor> [--client] [--origin <idp>]
```
Parameters identical to `cf-set-org-role` (role = the role to remove).

## cf-set-space-role
Assigns a space role to a user.
```bash
cf set-space-role <username> <org> <space> <SpaceManager|SpaceDeveloper|SpaceAuditor> [--client] [--origin <idp>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `username` | *(positional)* | yes | The username of the user. |
| `org` | *(positional)* | yes | The name of the organization. |
| `space` | *(positional)* | yes | The name of the space. |
| `role` | *(positional)* | yes | `SpaceManager`, `SpaceDeveloper`, or `SpaceAuditor`. |
| `client` | `--client` | no | Assign role to a client instead of a user. |
| `origin` | `--origin` | no | The identity provider origin (e.g. `sap.ids`, `sap.default`). |

## cf-unset-space-role
Removes a space role from a user.
```bash
cf unset-space-role <username> <org> <space> <SpaceManager|SpaceDeveloper|SpaceAuditor> [--client] [--origin <idp>]
```
Parameters identical to `cf-set-space-role` (role = the role to remove).
