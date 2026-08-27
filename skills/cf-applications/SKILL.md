---
name: cf-applications
description: Use when listing or inspecting Cloud Foundry apps, controlling their lifecycle (start/stop/restart/restage), or deleting, renaming, or scaling them on SAP BTP.
---

# Cloud Foundry Applications

## Overview
Manages the lifecycle of Cloud Foundry applications in the targeted space: listing, inspecting, starting/stopping, restarting/restaging, deleting, renaming, and scaling.

## Prerequisites
- Connected and targeting an org + space — see [[cf-cli-foundation]].

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `cf-apps` | `cf apps` | List apps in the targeted space |
| `cf-app` | `cf app <app>` | Show details of one app |
| `cf-start` | `cf start <app>` | Start an app |
| `cf-stop` | `cf stop <app>` | Stop an app |
| `cf-restart` | `cf restart <app>` | Restart an app |
| `cf-restage` | `cf restage <app>` | Re-run staging and restart |
| `cf-delete` | `cf delete <app>` | Delete an app |
| `cf-rename` | `cf rename <app> <new>` | Rename an app |
| `cf-scale` | `cf scale <app>` | Change instances/disk/memory |

## Common workflows
```bash
cf apps
cf app my-app --guid
cf scale my-app -i 3 -m 512M
cf restart my-app
```
For logs/events/env vars and routes, see [[cf-diagnostics]].

## Notes & gotchas
- `cf restart --strategy rolling` and `cf restage --strategy rolling` perform zero-downtime operations; `--strategy canary` is also supported.
- `cf scale -i <n> -k <disk> -m <mem>`; changing disk/memory triggers a restart — add `-f` to skip the prompt. Use `--process` to target a non-`web` process; `-l` sets the log rate limit.
- `cf delete -r` also deletes mapped routes; `-f` skips confirmation — **confirm with the user before deleting**.

See `references/REFERENCE.md` for complete parameters and examples.
