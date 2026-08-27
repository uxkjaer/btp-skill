---
name: btp-environments
description: Use when creating, listing, inspecting, or deleting SAP BTP environment instances such as a Cloud Foundry org (Kyma, Cloud Foundry) within a subaccount.
---

# BTP Environments

## Overview
Environment instances provision a runtime environment inside a subaccount — most commonly a Cloud Foundry org (also Kyma). Operations use `btp ... accounts/environment-instance`.

## Prerequisites
- Logged in and targeting the subaccount — see [[btp-cli-foundation]].
- The relevant entitlement must be assigned to the subaccount first — see [[btp-entitlements]].

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `btp-create-accounts-environment-instance` | `btp create accounts/environment-instance --environment <type> --service <name> --plan <plan> [--display-name <n>]` | Create an environment (e.g. CF org) |
| `btp-list-accounts-environment-instance` | `btp list accounts/environment-instance` | List environment instances in the subaccount |
| `btp-get-accounts-environment-instance` | `btp get accounts/environment-instance <id>` | Get details of one instance |
| `btp-delete-accounts-environment-instance` | `btp delete accounts/environment-instance <id>` | Delete an environment instance |
| `btp-list-available-environment` | `btp list accounts/available-environment` | List available environment types |
| `btp-get-available-environment` | `btp get accounts/available-environment --environment <type> --service <name> --plan <plan>` | Get an available environment |
| `btp-update-environment-instance` | `btp update accounts/environment-instance <id>` | Update an environment instance |

## Common workflows
**Assign entitlement → create a Cloud Foundry org:**
```bash
# 1. entitle the subaccount (see [[btp-entitlements]])
btp assign accounts/entitlement --to-subaccount <id> --for-service cloudfoundry --plan standard
# 2. create the CF environment instance
btp create accounts/environment-instance \
  --environment cloudfoundry --service cloudfoundry --plan standard \
  --display-name my-cf-org --parameters '{"instance_name":"my-org"}'
# 3. then log in / target it — see [[cf-cli-foundation]]
```

## Notes & gotchas
- `--parameters` for create/update takes a **JSON object string** (inline), e.g. `'{"instance_name":"my-org"}'` for CF. It is NOT a file path.
- When a subaccount spans multiple landscapes, add `--landscape <label>` to pin the environment to a specific landscape.
- After creating a Cloud Foundry org, proceed with [[cf-cli-foundation]] to set the API endpoint, log in, and target the org.
- Deletion prompts unless `--confirm` — **confirm with the user first**.

See `references/REFERENCE.md` for complete parameters and examples.
