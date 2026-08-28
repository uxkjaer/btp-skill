---
name: btp-services
description: Use when managing SAP BTP service instances, bindings, brokers, and platforms, or browsing the service catalog (offerings and plans) at the subaccount level via the btp CLI.
---

# BTP Services

## Overview
Manages the BTP service catalog and provisioned services at subaccount level: **service instances**, **service bindings**, **service brokers**, **platforms**, and the read-only catalog of **offerings** and **plans**. Operations use `btp ... services/*`.

## Prerequisites
- Logged in and targeting the subaccount — see [[btp-cli-foundation]].
- The service must be entitled to the subaccount — see [[btp-entitlements]].

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `btp-create-services-instance` | `btp create services/instance --name <n> --offering-name <o> --plan-name <p>` | Create a service instance |
| `btp-list-services-instance` | `btp list services/instance` | List service instances |
| `btp-get-services-instance` | `btp get services/instance --name <n>` | Get a service instance |
| `btp-update-services-instance` | `btp update services/instance --name <n>` | Update a service instance |
| `btp-delete-services-instance` | `btp delete services/instance --name <n>` | Delete a service instance |
| `btp-create-services-binding` | `btp create services/binding --binding <b> --instance-name <i>` | Create a binding |
| `btp-list-services-binding` | `btp list services/binding` | List service bindings |
| `btp-get-services-binding` | `btp get services/binding --name <b>` | Get a binding |
| `btp-delete-services-binding` | `btp delete services/binding --name <b>` | Delete a binding |
| `btp-list-services-offering` | `btp list services/offering` | List available offerings |
| `btp-get-services-offering` | `btp get services/offering --name <o>` | Get an offering |
| `btp-list-services-plan` | `btp list services/plan [--fields-filter "service_offering_name eq '<o>'"]` | List available plans |
| `btp-get-services-plan` | `btp get services/plan --name <p> [--offering-name <o>]` | Get a plan |
| `btp-share-services-instance` | `btp share services/instance --name <n>` | Share a service instance |
| `btp-unshare-services-instance` | `btp unshare services/instance --name <n>` | Unshare a service instance |
| `btp-list-services-platform` | `btp list services/platform` | List registered platforms |
| `btp-get-services-platform` | `btp get services/platform --name <n>` | Get a platform |
| `btp-register-services-platform` | `btp register services/platform --name <n> [--type <t>]` | Register a platform |
| `btp-update-services-platform` | `btp update services/platform <id> [--name <new-name>]` | Update a platform |
| `btp-unregister-services-platform` | `btp unregister services/platform --name <n>` | Unregister a platform |
| `btp-list-services-broker` | `btp list services/broker` | List service brokers |
| `btp-get-services-broker` | `btp get services/broker --name <n>` | Get a broker |
| `btp-register-services-broker` | `btp register services/broker --name <n> --url <url> [--user <u> --password <p>]` | Register a broker |
| `btp-update-services-broker` | `btp update services/broker --name <n>` | Update a broker |
| `btp-unregister-services-broker` | `btp unregister services/broker --name <n>` | Unregister a broker |

## Common workflows
**Discover a service, create an instance, and bind it:**
```bash
btp list services/offering
btp list services/plan --fields-filter "service_offering_name eq '<offering>'"
btp create services/instance --name my-inst --offering-name <offering> --plan-name <plan>
btp create services/binding --binding my-key --instance-name my-inst
btp get services/binding --name my-key   # read credentials
```

## Notes & gotchas
- `--parameters` for create/update takes a **JSON object** (inline or path to a JSON file) of configuration parameters.
- Create-instance may also accept `--subaccount` and `--data-center` in the MCP wrapper; in most targeted sessions the offering, plan, and name are what you need.
- Update-instance can change the plan (`--plan-name`) or parameters.
- Offerings and plans are **read-only** catalog lookups — safe to run freely.
- Deletes prompt unless `--confirm` — **confirm with the user first**.

See `references/REFERENCE.md` for complete parameters and examples.
