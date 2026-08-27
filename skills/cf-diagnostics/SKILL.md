---
name: cf-diagnostics
description: Use when troubleshooting or inspecting Cloud Foundry — viewing app logs/events, managing env vars and routes, listing buildpacks/stacks/quotas, or making raw Cloud Controller API calls with cf curl.
---

# Cloud Foundry Diagnostics

## Overview
Grab bag of operational and troubleshooting commands: app logs & events, environment variables, routes, platform info (buildpacks, stacks, quotas), CLI help/version, and raw Cloud Controller API access via `cf curl`.

## Prerequisites
- Connected and targeting an org + space — see [[cf-cli-foundation]].

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `cf-help` | `cf help [<command>]` | Show CLI help |
| `cf-version` | `cf version` | Show CLI version |
| `cf-curl` | `cf curl <path>` | Raw Cloud Controller API request |
| `cf-logs` | `cf logs <app>` | Tail or show recent app logs |
| `cf-events` | `cf events <app>` | Show recent app events |
| `cf-env` | `cf env <app>` | Show app environment variables |
| `cf-set-env` | `cf set-env <app> <name> <value>` | Set an env var |
| `cf-unset-env` | `cf unset-env <app> <name>` | Remove an env var |
| `cf-routes` | `cf routes` | List routes |
| `cf-map-route` | `cf map-route <app> <domain>` | Map a route to an app |
| `cf-unmap-route` | `cf unmap-route <app> <domain>` | Unmap a route from an app |
| `cf-buildpacks` | `cf buildpacks` | List buildpacks |
| `cf-stacks` | `cf stacks` | List stacks |
| `cf-quotas` | `cf quotas` | List org quotas |
| `cf-quota` | `cf quota <quota>` | Show an org quota |
| `cf-space-quotas` | `cf space-quotas` | List space quotas |
| `cf-space-quota` | `cf space-quota <quota>` | Show a space quota |
| `cf-create-route` | `cf create-route <domain>` | Create a route |
| `cf-delete-route` | `cf delete-route <domain>` | Delete a route |
| `cf-check-route` | `cf check-route <domain>` | Check if a route exists |
| `cf-delete-orphaned-routes` | `cf delete-orphaned-routes` | Delete unmapped routes |
| `cf-domains` | `cf domains` | List domains |
| `cf-create-private-domain` | `cf create-private-domain <org> <domain>` | Create a private domain |
| `cf-config` | `cf config` | Set CLI configuration |
| `cf-oauth-token` | `cf oauth-token` | Print current OAuth token |

## Common workflows
**Diagnose a failing app:**
```bash
cf logs my-app --recent
cf events my-app
cf env my-app
```
**Set config and restage:**
```bash
cf set-env my-app FEATURE_FLAG true
cf restage my-app     # see [[cf-applications]]
```

## Notes & gotchas
- `cf logs <app>` **tails** by default; add `--recent` for a one-shot dump.
- After `cf set-env`/`cf unset-env`, the app must be restaged/restarted for changes to take effect.
- `cf curl` hits the Cloud Controller API directly (`-X` method, `-H` headers, `-d` JSON body). Data must be valid JSON; the path must start with `/`.
- Most commands here are read-only; `set-env`, `unset-env`, `map-route`, `unmap-route`, and mutating `cf curl` calls change state — confirm before mutating.

See `references/REFERENCE.md` for complete parameters and examples.
