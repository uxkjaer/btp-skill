# BTP Entitlements — Reference

## btp-assign-entitlement
Assigns a service or application entitlement (quota) to a subaccount or directory.
```bash
btp assign accounts/entitlement (--to-subaccount [ID] | --to-directory [ID]) \
  --for-service NAME --plan NAME \
  [--amount NUMBER] [--enable [BOOL]] [--plan-unique-identifier NAME] \
  [--auto-distribute-amount NUMBER] [--auto-assign [BOOL]] [--distribute [BOOL]]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `toSubaccount` | `--to-subaccount` | one of | The subaccount to assign the entitlement to. `[ID]` can be omitted if set by `btp target`. |
| `toDirectory` | `--to-directory` | one of | The directory to assign the entitlement to. `[ID]` can be omitted if set by `btp target`. |
| `forService` | `--for-service` | yes | The technical name of the service or application. |
| `plan` | `--plan` | yes | The technical name of the service plan. |
| `amount` | `--amount` | cond. | Quota for numeric plans. Set `0` to remove an existing entitlement. Do not use with `--enable`. |
| `enable` | `--enable [BOOL]` | cond. | Enable/disable boolean or multitenant-app plans. Bare `--enable` defaults to `true`; use `--enable false` to disable. Do not use with `--amount`. |
| `planUniqueIdentifier` | `--plan-unique-identifier` | no | The unique identifier of the plan. Use when multiple plans share the same name (e.g. different regions/pricing). Get the value from `btp list accounts/entitlement`. |
| `autoDistributeAmount` | `--auto-distribute-amount` | no | Quota to auto-allocate to new subaccounts in the directory. Requires `--auto-assign` and/or `--distribute`. Numeric plans only. |
| `autoAssign` | `--auto-assign [BOOL]` | no | Automatically assign the plan to new subaccounts added to the directory. For numeric plans, uses the amount from `--auto-distribute-amount`. |
| `distribute` | `--distribute [BOOL]` | no | Assign the plan to all subaccounts currently in the directory. Requires `--auto-assign`. |

Exactly one of `--to-subaccount` / `--to-directory` must be provided.

Example (numeric quota plan):
```bash
btp assign accounts/entitlement --to-subaccount abc-123 \
  --for-service uas --plan reporting-ga-admin --amount 10
```

Example (boolean/multitenant plan — use `--enable` instead of `--amount`):
```bash
btp assign accounts/entitlement --to-subaccount abc-123 \
  --for-service application-logs --plan lite --enable
```

Example (disable a boolean plan):
```bash
btp assign accounts/entitlement --to-subaccount abc-123 \
  --for-service application-logs --plan lite --enable false
```

Example (remove a numeric entitlement by setting amount to 0):
```bash
btp assign accounts/entitlement --to-subaccount abc-123 \
  --for-service uas --plan reporting-ga-admin --amount 0
```

Example (assign to directory with auto-distribution):
```bash
btp assign accounts/entitlement --to-directory dir-456 \
  --for-service my-service --plan my-plan --amount 5 \
  --auto-distribute-amount 1 --auto-assign --distribute
```

## btp-list-entitlement
Lists entitlements assigned to a subaccount or directory.
```bash
btp list accounts/entitlement [--subaccount [ID]] [--directory [ID]] [--filter-by-subaccount ID]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `subaccount` | `--subaccount`, `-sa` | no | The ID of the subaccount for which you want to view assigned entitlements. `[ID]` can be omitted if set by `btp target`. |
| `directory` | `--directory` | no | The ID of the directory for which you want to view assigned entitlements. `[ID]` can be omitted if set by `btp target`. |
| `filterBySubaccount` | `--filter-by-subaccount` | no | Restrict the displayed entitlements to a specific subaccount in the global account or directory. |

Example (list entitlements for a subaccount):
```bash
btp list accounts/entitlement --subaccount abc-123
```

Example (list all entitlements at global account level):
```bash
btp list accounts/entitlement
```

Example (list all entitlements in a directory, filtered to a specific child subaccount):
```bash
btp list accounts/entitlement --directory dir-456 --filter-by-subaccount abc-123
```
