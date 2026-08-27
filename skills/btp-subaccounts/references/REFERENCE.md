# BTP Subaccounts — Reference

## btp-create-accounts-subaccount
Creates a new subaccount.

```bash
btp create accounts/subaccount --display-name <name> --region <region> --subdomain <subdomain> \
  [--description <text>] [--directory <dir-id>] \
  [--used-for-production <true|false>] [--beta-enabled <true|false>] \
  [--subaccount-admins '<json-array>'] [--labels '<json-object>']
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `displayName` | `--display-name` | yes | The display name of the subaccount. |
| `region` | `--region` | yes | The region where the subaccount will be hosted. |
| `subdomain` | `--subdomain` | yes | The subdomain for the subaccount. |
| `description` | `--description` | no | A description for the subaccount. |
| `directory` | `--directory` | no | The ID of the parent directory. |
| `usedForProduction` | `--used-for-production` | no | Specifies if your subaccount is used for production purposes. This can help your cloud operator to take appropriate action when handling incidents related to mission-critical accounts in production systems. Do not apply for subaccounts that are used for non-production purposes, such as development, testing, and demos. Enter either true or false. |
| `betaEnabled` | `--beta-enabled` | no | Enables the subaccount to use beta versions of services and applications. Not to be used in a production environment. Cannot be reverted once set. |
| `subaccountAdmins` | `--subaccount-admins` | no | List of additional admins of the subaccount. You can add users only from the same user base as you (example: sap.default or custom identity provider). Do not add yourself as you are assigned by default. Enter inline as a valid JSON array. Specify the admins by user IDs for Neo subaccounts and e-mails for multi-environment subaccounts. |
| `labels` | `--labels` | no | User-defined labels to assign to a subaccount. Enter as a valid JSON object of up to 10 user-defined key-value labels for the subaccount. Each label consists of a name (key) and an array of up to 10 values, which may be left empty. Keys and values are each limited to 63 characters. Example: `'{"costcenter":["1234"]}'`. |

Example:
```bash
btp create accounts/subaccount --display-name "sa-shop-dev" --region eu10 --subdomain sd-shop-dev \
  --used-for-production false \
  --subaccount-admins '["jane@example.com","john@example.com"]' \
  --labels '{"costcenter":["1234"]}'
```

## btp-list-accounts-subaccount
Lists all subaccounts in the current global account.
```bash
btp list accounts/subaccount [--labels-filter QUERY] [--authorized [BOOL]]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `labelsFilter` | `--labels-filter` | no | Filters subaccounts by matching user-defined labels, e.g. `"Department=Sales"`. |
| `authorized` | `--authorized` | no | Shows only the subaccounts you have access to. |

## btp-get-accounts-subaccount
Gets the details of a specific subaccount.
```bash
btp get accounts/subaccount <id>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `id` | (positional) | yes | The ID of the subaccount to get details for. Can be omitted if targeted via `btp target`. |

## btp-update-accounts-subaccount
Updates the properties of a subaccount.
```bash
btp update accounts/subaccount <id> [--display-name <name>] [--description <text>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `id` | (positional) | yes | The ID of the subaccount to update. Can be omitted if targeted via `btp target`. |
| `displayName` | `--display-name` | no | The new display name for the subaccount. |
| `description` | `--description` | no | The new description for the subaccount. |

## btp-delete-accounts-subaccount
Deletes a subaccount.
```bash
btp delete accounts/subaccount <id> [--confirm]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `id` | (positional) | yes | The ID of the subaccount to delete. Can be omitted if targeted via `btp target`. |
| `confirm` | `--confirm` | no | Confirms the deletion without a prompt. |

## btp-move-accounts-subaccount
Moves a subaccount to a different directory.
```bash
btp move accounts/subaccount <id> --to-directory <dir-id>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `id` | (positional) | yes | The ID of the subaccount to move. Can be omitted if targeted via `btp target`. |
| `toDirectory` | `--to-directory` | yes | The ID of the target directory. |

## btp-assign-accounts-subaccount / btp-unassign-accounts-subaccount
`btp assign accounts/subaccount` and `btp unassign accounts/subaccount` **do not exist** in the BTP CLI.
Subaccount admin/member assignments are managed via `btp assign security/role-collection`. Use `btp assign security/role-collection --role-collection-name <n> --user <email>` within the subaccount context.
