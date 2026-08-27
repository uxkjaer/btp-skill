# BTP Entitlements — Reference

## btp-assign-entitlement
Assigns a service or application entitlement (quota) to a subaccount or directory.
```bash
btp assign accounts/entitlement (--to-subaccount <id> | --to-directory <id>) \
  --for-service <serviceName> --plan <planName> [--amount <n>] \
  [--enable] [--distribute] [--auto-assign] [--subaccount [ID]]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `toSubaccount` | `--to-subaccount` | one of | The subaccount to assign the entitlement to. |
| `toDirectory` | `--to-directory` | one of | The directory to assign the entitlement to. |
| `forService` | `--for-service` | yes | The technical name of the service or application. |
| `plan` | `--plan` | yes | The technical name of the service plan. |
| `amount` | `--amount` | no | The quota amount to assign. For boolean entitlements, omit. |
| `enable` | `--enable` | no | Enable the entitlement (for boolean/multitenant-app services). |
| `distribute` | `--distribute` | no | Distribute the entitlement to child subaccounts. |
| `autoAssign` | `--auto-assign` | no | Automatically assign to new subaccounts in the directory. |

Exactly one of `--to-subaccount` / `--to-directory` must be provided.

Example:
```bash
btp assign accounts/entitlement --to-subaccount abc-123 \
  --for-service application-logs --plan lite --amount 1
```

Example (boolean/multitenant plan — use `--enable` instead of `--amount`):
```bash
btp assign accounts/entitlement --to-subaccount abc-123 \
  --for-service SAPLaunchpad --plan foundation --enable
```

Example (remove a numeric entitlement by setting amount to 0):
```bash
btp assign accounts/entitlement --to-subaccount abc-123 \
  --for-service application-logs --plan lite --amount 0
```

## btp-list-entitlement
Lists entitlements assigned to a subaccount or directory.
```bash
btp list accounts/entitlement [--subaccount [ID]] [--directory [ID]] [--filter-by-subaccount ID]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `subaccount` | `--subaccount` | yes* | The ID of the subaccount for which you want to view assigned entitlements. `[ID]` can be omitted if specified by `btp target`. |
| `directory` | `--directory` | no | The ID of the directory for which you want to view assigned entitlements. `[ID]` can be omitted if specified by `btp target`. |
| `filterBySubaccount` | `--filter-by-subaccount` | no | Restrict the displayed entitlements to a specific subaccount in the global account or directory. |

Example:
```bash
btp list accounts/entitlement --subaccount abc-123
```

Example (list all entitlements in a directory, filtered to a specific child subaccount):
```bash
btp list accounts/entitlement --directory dir-456 --filter-by-subaccount abc-123
```
