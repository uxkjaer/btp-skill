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
| `btp-assign-entitlements-entitlement` | `btp assign accounts/entitlement --to-subaccount <id> --for-service <svc> --plan <plan>` | Assign an entitlement/quota |
| `btp-list-entitlements-entitlement` | `btp list accounts/entitlement --subaccount <id>` | List assigned entitlements |

## Assign — parameters
```bash
btp assign accounts/entitlement (--to-subaccount <id> | --to-directory <id>) \
  --for-service <service-or-app> --plan <plan> [--amount <n>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `toSubaccount` | `--to-subaccount` | one of | The ID of the target subaccount. |
| `toDirectory` | `--to-directory` | one of | The ID of the target directory. |
| `forService` | `--for-service` | yes | The name of the service or application to entitle. |
| `plan` | `--plan` | yes | The name of the service plan. |
| `amount` | `--amount` | no | The amount of quota to assign. |

Exactly one of `--to-subaccount` / `--to-directory` must be provided.

## List — parameters
```bash
btp list accounts/entitlement --subaccount <id> [--directory <id>] [--filter-by-subaccount <id>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `subaccount` | `--subaccount` | yes* | The ID of the subaccount for which you want to view assigned entitlements. [ID] can be omitted if specified by `btp target`. |
| `directory` | `--directory` | no | The ID of the directory for which you want to view assigned entitlements. [ID] can be omitted if specified by `btp target`. |
| `filter_by_subaccount` | `--filter-by-subaccount` | no | Restrict the displayed entitlements to a specific subaccount in the global account or directory. |

## Notes & gotchas
- **Numeric (quota-based) plans:** use `--amount <n>`. Set `--amount 0` to remove the entitlement.
- **Non-numeric (multitenant app) plans:** these use `--enable true` / `--enable false` rather than `--amount`. (The MCP wrapper only exposed `--amount`; for enable/disable plans add `--enable` manually.)
- Assign the entitlement first, then create the service instance ([[btp-services]]) or environment ([[btp-environments]]).
- Entitlement changes can take a short time to propagate before the plan becomes usable.
