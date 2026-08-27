---
name: btp-entitlements
description: Use when assigning or listing SAP BTP service/application entitlements (quota) for a subaccount or directory — the prerequisite step before you can create service instances or environments.
---

# BTP Entitlements

## Overview
Entitlements grant a subaccount (or directory) the right to use a specific service/application plan, with an optional quota amount. You must assign an entitlement **before** you can create the corresponding service instance or environment. Operations use `btp ... accounts/entitlement`.

## Prerequisites
- Logged in to a global account — see [[btp-cli-foundation]].
- Target subaccount or directory ID (from [[btp-subaccounts]] / [[btp-directories]]).

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `btp-assign-entitlements-entitlement` | `btp assign accounts/entitlement --to-subaccount <id> --for-service <svc> --plan <plan> --amount <n>` | Assign a numeric quota entitlement |
| `btp-assign-entitlements-entitlement` | `btp assign accounts/entitlement --to-subaccount <id> --for-service <svc> --plan <plan> --enable` | Enable a boolean/multitenant entitlement |
| `btp-list-entitlements-entitlement` | `btp list accounts/entitlement [--subaccount <id>]` | List assigned entitlements |

## Assign — parameters
```bash
btp assign accounts/entitlement (--to-subaccount [ID] | --to-directory [ID]) \
  --for-service NAME --plan NAME \
  [--amount NUMBER] [--enable [BOOL]] [--plan-unique-identifier NAME] \
  [--auto-distribute-amount NUMBER] [--auto-assign [BOOL]] [--distribute [BOOL]]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `toSubaccount` | `--to-subaccount` | one of | The ID of the target subaccount. Can be omitted if set by `btp target`. |
| `toDirectory` | `--to-directory` | one of | The ID of the target directory. Can be omitted if set by `btp target`. |
| `forService` | `--for-service` | yes | The name of the service or application to entitle. |
| `plan` | `--plan` | yes | The name of the service plan. |
| `amount` | `--amount` | cond. | Quota for numeric plans. Set `0` to remove. Do not use with `--enable`. |
| `enable` | `--enable` | cond. | Enable/disable boolean plans. Use `--enable` (defaults to `true`) or `--enable false`. Do not use with `--amount`. |
| `planUniqueIdentifier` | `--plan-unique-identifier` | no | Distinguish plans with the same name (e.g. different regions/pricing). |
| `autoDistributeAmount` | `--auto-distribute-amount` | no | Quota to auto-allocate to new subaccounts in a directory. Requires `--auto-assign` and/or `--distribute`. |
| `autoAssign` | `--auto-assign` | no | Automatically assign the plan to new subaccounts added to the directory. |
| `distribute` | `--distribute` | no | Assign the plan to all subaccounts currently in the directory. Requires `--auto-assign`. |

Exactly one of `--to-subaccount` / `--to-directory` must be provided.

## List — parameters
```bash
btp list accounts/entitlement [--subaccount [ID]] [--directory [ID]] [--filter-by-subaccount ID]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `subaccount` | `--subaccount`, `-sa` | no | The ID of the subaccount for which you want to view assigned entitlements. Can be omitted if set by `btp target`. |
| `directory` | `--directory` | no | The ID of the directory for which you want to view assigned entitlements. Can be omitted if set by `btp target`. |
| `filterBySubaccount` | `--filter-by-subaccount` | no | Restrict the displayed entitlements to a specific subaccount in the global account or directory. |

## Notes & gotchas
- **Numeric (quota-based) plans:** use `--amount <n>`. Set `--amount 0` to remove the entitlement.
- **Non-numeric (boolean/multitenant app) plans:** use `--enable` (bare, defaults to `true`) or `--enable false` to disable. Do not combine `--enable` with `--amount`.
- **Identifying duplicate plan names:** use `--plan-unique-identifier` (get the value from `btp list accounts/entitlement`).
- Assign the entitlement first, then create the service instance ([[btp-services]]) or environment ([[btp-environments]]).
- Entitlement changes can take a short time to propagate before the plan becomes usable.
