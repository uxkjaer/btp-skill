---
name: cf-terraform
description: Use when provisioning or managing Cloud Foundry resources declaratively with the cloudfoundry/cloudfoundry Terraform provider — writing HCL for orgs, spaces, apps (push/docker/MTA), service instances/brokers/bindings, routes/domains, quotas, roles/users, security groups, isolation segments, and running terraform init/plan/apply/destroy/import.
---

# Cloud Foundry Terraform Provider

## Overview
Provision and manage **Cloud Foundry** resources declaratively with the official **`cloudfoundry/cloudfoundry`** Terraform provider (provider name `cloudfoundry`; registry: `registry.terraform.io/providers/cloudfoundry/cloudfoundry`). This is the infrastructure-as-code alternative to the `cf` CLI — the same orgs/spaces/apps/services/routes model, but defined as HCL and reconciled by `terraform`. It talks to the CF v3 API directly. For imperative one-off commands use the `cf` CLI skills ([[cf-cli-foundation]], [[cf-orgs]], [[cf-spaces]], [[cf-applications]], [[cf-services]], [[cf-users-roles]], [[cf-diagnostics]], [[cf-push-deploy]]).

> This is the **current** provider (`cloudfoundry/cloudfoundry`, v3-API based), not the older community `cloudfoundry-community/cloudfoundry`. See the provider's migration guide if porting from the community one.

## Prerequisites
- `terraform` (or `tofu`) installed and on `PATH`.
- The CF **API URL**, e.g. `https://api.cf.eu10.hana.ondemand.com`.
- Credentials for one auth flow (below). Never commit secrets — source them from env vars or a secrets manager. If none are given, the provider falls back to the CF CLI's `config.json` in `CF_HOME` (i.e. an existing `cf login` session).

## Provider configuration
```terraform
terraform {
  required_providers {
    cloudfoundry = { source = "cloudfoundry/cloudfoundry", version = "~> 1.17" }
  }
}

provider "cloudfoundry" {
  api_url = "https://api.cf.eu10.hana.ondemand.com"
  # user/password sourced from CF_USER / CF_PASSWORD (or falls back to `cf login` session)
}
```
| Argument | Required | Purpose |
|---|---|---|
| `api_url` | yes* | CF API entry point (`CF_API_URL`). |
| `user` / `password` | user/pass flow | Login user + password (`CF_USER` / `CF_PASSWORD`). Password sensitive. |
| `origin` | no | Identity provider for login (`CF_ORIGIN`). |
| `cf_client_id` / `cf_client_secret` | client-creds flow | UAA client id + secret (`CF_CLIENT_ID` / `CF_CLIENT_SECRET`). |
| `access_token` / `refresh_token` | token flow | OAuth access token (+ refresh) (`CF_ACCESS_TOKEN` / `CF_REFRESH_TOKEN`). |
| `assertion_token` | JWT-bearer flow | OAuth JWT assertion (usually with a custom `origin`). |
| `skip_ssl_validation` | no | Disable TLS verification. |

*If nothing is set (no attrs, no env vars), the provider reads credentials from the CF CLI config — so `cf login` first also works.

## Workflow
| Command | Purpose |
|---|---|
| `terraform init` | Download the `cloudfoundry/cloudfoundry` provider |
| `terraform plan` | Preview the changes |
| `terraform apply` | Create/update resources to match the config |
| `terraform destroy` | Tear down managed resources |
| `terraform import <addr> <guid>` | Bring an existing CF object under management |
| `terraform state list` / `terraform show` | Inspect current managed state |

## Resources (managed objects)
| Area | Key resources |
|---|---|
| Org / space | `cloudfoundry_org`, `cloudfoundry_space`, `cloudfoundry_org_quota`, `cloudfoundry_space_quota` |
| Roles / users | `cloudfoundry_org_role`, `cloudfoundry_space_role`, `cloudfoundry_user`, `cloudfoundry_user_cf`, `cloudfoundry_user_groups` |
| Apps | `cloudfoundry_app` (buildpack/docker push with processes, sidecars, routes, service bindings), `cloudfoundry_mta` (deploy a Multi-Target Application archive) |
| Services | `cloudfoundry_service_instance` (managed / user-provided), `cloudfoundry_service_credential_binding` (app binding or service key), `cloudfoundry_service_broker`, `cloudfoundry_service_instance_sharing`, `cloudfoundry_service_plan_visibility`, `cloudfoundry_service_route_binding` |
| Routing | `cloudfoundry_route`, `cloudfoundry_domain`, `cloudfoundry_network_policy` |
| Networking / security | `cloudfoundry_security_group`, `cloudfoundry_security_group_space_bindings` |
| Placement | `cloudfoundry_isolation_segment`, `cloudfoundry_isolation_segment_entitlement` |
| Buildpacks | `cloudfoundry_buildpack` |

## Data sources (read-only lookups)
Singular + plural pairs for most objects: `cloudfoundry_org`/`_orgs`, `cloudfoundry_space`/`_spaces`, `cloudfoundry_app`/`_apps`, `cloudfoundry_service_instance`/`_instances`, `cloudfoundry_service_plan`/`_plans`, `cloudfoundry_service_broker`/`_brokers`, `cloudfoundry_service_credential_binding`/`_bindings` (+ `_details`), `cloudfoundry_route`/`_routes`, `cloudfoundry_domain`/`_domains`, `cloudfoundry_org_quota`/`_quotas`, `cloudfoundry_space_quota`/`_quotas`, `cloudfoundry_org_role`/`_roles`, `cloudfoundry_space_role`/`_roles`, `cloudfoundry_user`/`_users`, `cloudfoundry_security_group`/`_groups`, `cloudfoundry_isolation_segment`/`_segments` (+ `_entitlement`), `cloudfoundry_stack`/`_stacks`, `cloudfoundry_buildpacks`, `cloudfoundry_mta`/`_mtas`, `cloudfoundry_remote_mtar_hash`, `cloudfoundry_service_route_binding`/`_bindings`.

## Common workflows
Create an org+space, deploy an app from a zip, provision a managed service, and bind it:
```terraform
resource "cloudfoundry_org" "shop" { name = "shop" }
resource "cloudfoundry_space" "dev" {
  name = "dev"
  org  = cloudfoundry_org.shop.id
}

resource "cloudfoundry_service_instance" "db" {
  name                  = "shop-db"
  space                 = cloudfoundry_space.dev.id
  type                  = "managed"
  service_plan_name     = "hana-shared"
  service_offering_name = "hana-cloud"
}

resource "cloudfoundry_app" "api" {
  name             = "shop-api"
  org_name         = cloudfoundry_org.shop.name
  space_name       = cloudfoundry_space.dev.name
  path             = "${path.module}/app.zip"
  source_code_hash = filebase64sha256("${path.module}/app.zip")
  buildpacks       = ["nodejs_buildpack"]
  instances        = 2
  memory           = "512M"
  strategy         = "rolling"
  service_bindings = [{ service_instance = cloudfoundry_service_instance.db.name }]
  routes           = [{ route = "shop-api.cfapps.eu10.hana.ondemand.com" }]
}
```

## Notes & gotchas
- **`cloudfoundry_app` identifies by name+org+space**, not GUID references — use `org_name`/`space_name` (strings), unlike most other resources which take GUIDs (`org`, `space`). Set `source_code_hash = filebase64sha256(path)` so Terraform detects code changes and redeploys. `strategy` ∈ `none` (default) / `rolling` / `blue-green`.
- **`service_instance`:** `type` is `managed` or `user-provided`. For managed, pick a plan by GUID (`service_plan`) **or** by name pair (`service_plan_name` + `service_offering_name`) — they conflict. `parameters`/`credentials` are JSON **strings** (sensitive) — wrap with `jsonencode`. Default create/update/delete timeout is 40 min.
- **`service_credential_binding`:** `type` is `app` (requires `app`) or `key` (a service key). `credential_binding` (the actual credentials) is a sensitive read-only attribute.
- **Roles:** `cloudfoundry_org_role`/`cloudfoundry_space_role` take a `type` (e.g. `organization_manager`, `space_developer`) and identify the user by `user` (GUID) or `username` (+ `origin`).
- **`cloudfoundry_mta`** deploys an MTA archive via the MTA deploy service — set `mtar_path` (local) **or** `mtar_url` (remote), plus `source_code_hash`. Complements [[cf-push-deploy]].
- **Quotas** apply to orgs/spaces via `orgs`/`spaces` GUID sets on the quota resource, or reference the quota from the org/space. `allow_paid_service_plans` is required.
- **Metadata:** most resources accept `labels` and `annotations` maps.
- **Import:** every resource imports by its CF **GUID**: `terraform import cloudfoundry_org.shop <org-guid>`. For IDs containing commas, use an import block with resource identity. See the provider's IMPORT guide.
- **Debugging:** set `ENABLE_CF_APP_LOG_TRACE=true` to print recent app error logs when a deploy fails.
- **Destructive:** `terraform destroy` and replacement-forcing changes delete live CF resources (apps, service instances, orgs) — always run `terraform plan` and **confirm with the user** before `apply`/`destroy`. Run all commands via the Bash tool.

See `references/REFERENCE.md` for the full resource/data-source catalog, per-resource arguments (including nested app `processes`/`sidecars`/`routes`), auth-flow details, and import syntax.
