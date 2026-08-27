# BTP Directories — Reference

## btp-create-accounts-directory
Creates a new directory.

```bash
btp create accounts/directory --display-name <name> [--description <text>] [--subdomain <sub>] [--parent-directory <dir-id>] \
  [--features <list>] [--global-account <subdomain>] [--directory-admins <json>] [--custom-properties <json>] [--labels <json>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `displayName` | `--display-name` | yes | The display name of the directory. |
| `description` | `--description` | no | A description for the directory. |
| `subdomain` | `--subdomain` | no | The subdomain for the directory. |
| `parent` | `--parent-directory` | no | The ID of the parent directory (for nesting). |
| `features` | `--features` | no | Comma-separated list of features: `DEFAULT` (none), `ENTITLEMENTS`, `AUTHORIZATIONS`. |
| `globalAccount` | `--global-account` | no | The subdomain of the global account (overrides targeted account). |
| `directoryAdmins` | `--directory-admins` | no | JSON array of admin email addresses, e.g. `'["admin@example.com"]'`. |
| `customProperties` | `--custom-properties` | no | JSON array of custom key-value properties. |
| `labels` | `--labels` | no | JSON object of labels, e.g. `'{"key":["value1","value2"]}'`. |

Example:
```bash
btp create accounts/directory --display-name "Finance" --description "Finance business unit" --subdomain sd-finance \
  --features ENTITLEMENTS,AUTHORIZATIONS \
  --directory-admins '["admin@example.com"]' \
  --labels '{"env":["prod"]}'
```

## btp-list-accounts-directory
There is **no** `btp list accounts/directory` command. To list all directories in the global account, use the hierarchy view, which prints directories (and their nested subaccounts) as a tree:
```bash
btp get accounts/global-account --show-hierarchy
```

## btp-get-accounts-directory
Gets the details of a specific directory.
```bash
btp get accounts/directory <id> [--show-hierarchy]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `id` | (positional) | yes | The ID of the directory to get details for. Can be omitted if targeted via `btp target`. |
| `showHierarchy` | `--show-hierarchy` | no | Shows the full hierarchy of subdirectories and subaccounts below this directory. |

## btp-update-accounts-directory
Updates the properties of a directory.
```bash
btp update accounts/directory <id> [--display-name <name>] [--description <text>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `id` | (positional) | yes | The ID of the directory to update. Can be omitted if targeted via `btp target`. |
| `displayName` | `--display-name` | no | The new display name for the directory. |
| `description` | `--description` | no | The new description for the directory. |

## btp-delete-accounts-directory
Deletes a directory.
```bash
btp delete accounts/directory <id> [--confirm]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `id` | (positional) | yes | The ID of the directory to delete. Can be omitted if targeted via `btp target`. |
| `confirm` | `--confirm` | no | Confirms the deletion without a prompt. |

## btp-assign-accounts-directory / btp-unassign-accounts-directory
`btp assign accounts/directory` and `btp unassign accounts/directory` **do not exist** in the BTP CLI.
Directory admin/member assignments are managed via `btp assign security/role-collection` targeting the relevant users within the subaccount or global account scope. Use `btp assign security/role-collection --role-collection-name <n> --user <email>` within the appropriate subaccount context.