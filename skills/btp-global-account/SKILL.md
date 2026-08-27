---
name: btp-global-account
description: Use when viewing global account details, listing available regions, managing application subscriptions, or working with resource providers and labels via the btp CLI.
---

# BTP Global Account, Regions & Subscriptions

## Overview
Covers global-account-level commands that are not in the subaccount, directory, or environment skills: **global account** details, **available regions**, **subscriptions** to multitenant applications, **resource providers**, and **labels**. Operations use `btp ... accounts/*`.

## Prerequisites
- Logged in — see [[btp-cli-foundation]].

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `btp-get-global-account` | `btp get accounts/global-account` | Get global account details |
| `btp-get-global-account-hierarchy` | `btp get accounts/global-account --show-hierarchy` | Show full account hierarchy |
| `btp-list-available-region` | `btp list accounts/available-region` | List regions available to the global account |
| `btp-list-subscription` | `btp list accounts/subscription` | List subscriptions in a subaccount |
| `btp-get-subscription` | `btp get accounts/subscription --of-app <appName> --plan <plan>` | Get subscription details |
| `btp-subscribe` | `btp subscribe accounts/subaccount --to-app <appName>` | Subscribe to an application |
| `btp-unsubscribe` | `btp unsubscribe accounts/subaccount --from-app <appName>` | Unsubscribe from an application |
| `btp-list-resource-provider` | `btp list accounts/resource-provider` | List resource providers |
| `btp-create-resource-provider` | `btp create accounts/resource-provider --provider <type> --technical-name <name> --display-name <name> --configuration-info <json>` | Create a resource provider instance |
| `btp-get-resource-provider` | `btp get accounts/resource-provider --provider <type> --technical-name <name>` | Get resource provider details |
| `btp-update-resource-provider` | `btp update accounts/resource-provider --provider <type> --technical-name <name> --display-name <name>` | Update a resource provider |
| `btp-delete-resource-provider` | `btp delete accounts/resource-provider --provider <type> --technical-name <name> [--confirm]` | Delete a resource provider |

## Common workflows
**View account hierarchy and available regions:**
```bash
btp get accounts/global-account --show-hierarchy
btp list accounts/available-region
```

**Subscribe to an application:**
```bash
btp list accounts/subscription --subaccount <id>
btp subscribe accounts/subaccount --subaccount <id> --to-app <appName> --plan <plan>
btp get accounts/subscription --subaccount <id> --of-app <appName>
```

**Unsubscribe:**
```bash
btp unsubscribe accounts/subaccount --subaccount <id> --from-app <appName> --confirm
```

## Notes & gotchas
- `--show-hierarchy` on get global-account shows the full tree of directories and subaccounts.
- Subscription commands require targeting or specifying a `--subaccount`.
- `btp list accounts/subscription` shows entitled apps AND their subscription status — useful before subscribing.
- `btp subscribe` may need `--plan` if the app offers multiple plans.
- `btp get accounts/subscription` requires `--plan` in practice — pass the plan name from `btp list accounts/subscription`.
- Unsubscribe prompts unless `--confirm` — **confirm with the user first**.
- Resource providers are niche (e.g., Azure resource providers for HANA Cloud) — only use when specifically asked.

See `references/REFERENCE.md` for complete parameters and examples.
