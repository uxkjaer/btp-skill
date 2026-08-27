---
name: cf-services
description: Use when browsing the Cloud Foundry marketplace, or creating/updating/deleting service instances, binding/unbinding them to apps, or managing service keys on SAP BTP.
---

# Cloud Foundry Services

## Overview
Manages Cloud Foundry service consumption in the targeted space: the **marketplace** and access settings, **service instances** (create/update/delete/rename), **bindings** to apps, and **service keys**.

## Prerequisites
- Connected and targeting an org + space — see [[cf-cli-foundation]].

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `cf-marketplace` | `cf marketplace` | List available services & plans |
| `cf-service-access` | `cf service-access` | Show service access settings |
| `cf-services` | `cf services` | List service instances in the space |
| `cf-service` | `cf service <instance>` | Show details of one instance |
| `cf-create-service` | `cf create-service <service> <plan> <instance>` | Create a service instance |
| `cf-update-service` | `cf update-service <instance>` | Update plan/params/tags/upgrade |
| `cf-delete-service` | `cf delete-service <instance>` | Delete a service instance |
| `cf-rename-service` | `cf rename-service <instance> <new>` | Rename a service instance |
| `cf-bind-service` | `cf bind-service <app> <instance>` | Bind instance to an app |
| `cf-unbind-service` | `cf unbind-service <app> <instance>` | Unbind instance from an app |
| `cf-service-keys` | `cf service-keys <instance>` | List service keys |
| `cf-service-key` | `cf service-key <instance> <key>` | Show a service key (credentials) |
| `cf-create-service-key` | `cf create-service-key <instance> <key>` | Create a service key |
| `cf-delete-service-key` | `cf delete-service-key <instance> <key>` | Delete a service key |
| `cf-cups` | `cf create-user-provided-service <name>` | Create a user-provided service |
| `cf-uups` | `cf update-user-provided-service <name>` | Update a user-provided service |
| `cf-share-service` | `cf share-service <instance> -s <space>` | Share a service to another space |
| `cf-unshare-service` | `cf unshare-service <instance> -s <space>` | Unshare a service |
| `cf-bind-route-service` | `cf bind-route-service <domain> <instance>` | Bind a route service |
| `cf-unbind-route-service` | `cf unbind-route-service <domain> <instance>` | Unbind a route service |
| `cf-enable-service-access` | `cf enable-service-access <service>` | Enable service access for orgs |
| `cf-disable-service-access` | `cf disable-service-access <service>` | Disable service access |

## Common workflows
```bash
cf marketplace
cf create-service xsuaa application my-xsuaa -c '{"xsappname":"my-app"}' --wait
cf bind-service my-app my-xsuaa
cf create-service-key my-xsuaa my-key
cf service-key my-xsuaa my-key      # read credentials
```

## Notes & gotchas
- `-c <parameters>` takes a **valid JSON object string** (not a file path) for create/update/bind/create-key.
- `--wait` blocks until the async operation finishes — useful before binding a freshly created instance.
- `cf update-service --upgrade` moves the instance to the latest version of its current plan.
- Deletes/unbinds use `-f` to skip confirmation — **confirm with the user first**. Service keys expose credentials; handle output carefully.

See `references/REFERENCE.md` for complete parameters and examples.
