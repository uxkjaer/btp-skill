# BTP Directories — Reference

## btp-create-accounts-directory
Creates a new directory.

```bash
btp create accounts/directory --display-name <name> [--description <text>] [--subdomain <sub>] [--parent <dir-id>] \
  [--features <list>] [--global-account <subdomain>] [--directory-admins <json>] [--custom-properties <json>] [--labels <json>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `displayName` | `--display-name` | yes | The display name of the directory. |
| `description` | `--description` | no | A description for the directory. |
| `subdomain` | `--subdomain` | no | The subdomain for the directory. |
| `parent` | `--parent` | no | The ID of the parent directory (for nesting). |
| `features` | `--features` | no | Comma-separated list of features: `DEFAULT` (none), `ENTITLEMENTS`, `AUTHORIZATIONS`. |
| `globalAccount` | `--global-account` | no | The subdomain of the global account (overrides targeted account). |
| `directoryAdmins` | `--directory-admins` | no | JSON array of admin email addresses, e.g. `'["admin@example.com"]'`. |
| `customProperties` | `--custom-properties` | no | JSON array of custom key-value properties. |
| `labels` | `--labels` | no | JSON array of labels, e.g. `'[{"key":["value1","value2"]}]'`. |

Example:
```bash
btp create accounts/directory --display-name "Finance" --description "Finance business unit" --subdomain sd-finance \
  --features ENTITLEMENTS,AUTHORIZATIONS \
  --directory-admins '["admin@example.com"]' \
  --labels '[{"env":["prod"]}]'
```

## btp-list-accounts-directory
Lists all directories in a global account.
```bash
btp list accounts/directory
```

## btp-get-accounts-directory
Gets the details of a specific directory.
```bash
btp get accounts/directory --directory <id>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `directory` | `--directory` | yes | The ID of the directory to get details for. |

## btp-update-accounts-directory
Updates the properties of a directory.
```bash
btp update accounts/directory --directory <id> [--display-name <name>] [--description <text>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `directory` | `--directory` | yes | The ID of the directory to update. |
| `displayName` | `--display-name` | no | The new display name for the directory. |
| `description` | `--description` | no | The new description for the directory. |

## btp-delete-accounts-directory
Deletes a directory.
```bash
btp delete accounts/directory --directory <id> [--confirm]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `directory` | `--directory` | yes | The ID of the directory to delete. |
| `confirm` | `--confirm` | no | Confirms the deletion without a prompt. |

## btp-assign-accounts-directory
Assigns users as administrators or members to a directory.
```bash
btp assign accounts/directory --directory <id> --user <email> --role <directory-admin|directory-member>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `directory` | `--directory` | yes | The ID of the directory. |
| `user` | `--user` | yes | The user name (e-mail address) to assign. |
| `role` | `--role` | yes | `directory-admin` or `directory-member`. |

## btp-unassign-accounts-directory
Unassigns users from their roles in a directory.
```bash
btp unassign accounts/directory --directory <id> --user <email> --role <directory-admin|directory-member>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `directory` | `--directory` | yes | The ID of the directory. |
| `user` | `--user` | yes | The user name (e-mail address) to unassign. |
| `role` | `--role` | yes | `directory-admin` or `directory-member`. |
