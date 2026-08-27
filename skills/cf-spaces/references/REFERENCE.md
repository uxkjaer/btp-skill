# Cloud Foundry Spaces — Reference

## cf-spaces
Lists all spaces in the targeted organization.
```bash
cf spaces
```

## cf-space
Shows details of a specific space.
```bash
cf space <space> [--guid] [--security-group-rules]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `space` | *(positional)* | yes | The name of the space. |
| `guid` | `--guid` | no | Display the space GUID. |
| `securityGroupRules` | `--security-group-rules` | no | Display security group rules. |

## cf-create-space
Creates a new space.
```bash
cf create-space <space> [-o <org>] [-q <quota>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `space` | *(positional)* | yes | The name of the space. |
| `org` | `-o` | no | The organization to create the space in. |
| `quota` | `-q` | no | The space quota to assign. |

## cf-delete-space
Deletes a space (including its apps and services).
```bash
cf delete-space <space> [-f] [-o <org>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `space` | *(positional)* | yes | The name of the space to delete. |
| `force` | `-f` | no | Force deletion without confirmation. |
| `org` | `-o` | no | The organization containing the space. |

## cf-rename-space
Renames a space.
```bash
cf rename-space <space> <newSpace>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `space` | *(positional)* | yes | The current name of the space. |
| `newSpace` | *(positional)* | yes | The new name for the space. |
