---
name: cf-cli-foundation
description: Use when connecting to Cloud Foundry on SAP BTP — setting the API endpoint, logging in or out, and targeting an org and space. Required before any other cf operation.
---

# Cloud Foundry CLI Foundation

## Overview
All Cloud Foundry operations run through the `cf` CLI, which must point at an API endpoint, be authenticated, and be targeted at an org + space. This is the required first step for every `cf-*` skill.

## Prerequisites
- The `cf` CLI installed (`cf version`).
- A Cloud Foundry environment provisioned in your subaccount — see [[btp-environments]].
- The API endpoint URL for your region (e.g. `https://api.cf.eu10.hana.ondemand.com`).

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `cf-api` | `cf api <url>` | Set or display the target API endpoint |
| `cf-login` | `cf login -a <url> --sso` | Log in to a CF environment |
| `cf-logout` | `cf logout` | Log out of the current session |
| `cf-target` | `cf target -o <org> -s <space>` | Set or display org/space target |
| `cf-auth` | `cf auth <user> <password>` | Non-interactive authentication (CI/CD) |

## Common workflows
**Connect and target (SSO):**
```bash
cf api https://api.cf.eu10.hana.ondemand.com
cf login -a https://api.cf.eu10.hana.ondemand.com --sso        # opens SSO passcode prompt
cf target -o my-org -s dev
```
Then work with apps ([[cf-applications]]), services ([[cf-services]]), or diagnostics ([[cf-diagnostics]]).

## Notes & gotchas
- The API endpoint follows the pattern `https://api.cf.<region>.hana.ondemand.com`.
- Prefer `--sso` (get the one-time passcode from the URL shown, pass via `--sso-passcode`). Avoid `-p <password>` where possible.
- `cf login` can set org/space in one shot with `-o`/`-s`; otherwise use `cf target` afterwards.
- Almost every other `cf` command depends on the current target — always set org + space first.
- **`cf api <new-url>` clears your authentication** when the URL changes — you must log in again after pointing to a different API endpoint. Use `cf api` (no args) to display the current endpoint without touching your session.

See `references/REFERENCE.md` for complete parameters and examples.
