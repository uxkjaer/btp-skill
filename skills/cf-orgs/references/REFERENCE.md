# Cloud Foundry Orgs — Reference

## cf-orgs
Lists all organizations you have access to.
```bash
cf orgs
```

## cf-org
Shows details of a specific organization.
```bash
cf org <org> [--guid]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `org` | *(positional)* | yes | The name of the organization. |
| `guid` | `--guid` | no | Display the organization GUID. |

## cf-create-org
Creates a new organization.
```bash
cf create-org <org> [-q <quota>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `org` | *(positional)* | yes | The name of the organization. |
| `quota` | `-q` | no | The quota plan to assign. |

## cf-delete-org
Deletes an organization (including all its spaces, apps, and services).
```bash
cf delete-org <org> [-f]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `org` | *(positional)* | yes | The name of the organization to delete. |
| `force` | `-f` | no | Force deletion without confirmation. |

## cf-rename-org
Renames an organization.
```bash
cf rename-org <org> <newOrg>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `org` | *(positional)* | yes | The current name of the organization. |
| `newOrg` | *(positional)* | yes | The new name for the organization. |
