# Cloud Foundry Terraform Provider — Reference

Provider source: `cloudfoundry/cloudfoundry` (provider name `cloudfoundry`; `registry.terraform.io/providers/cloudfoundry/cloudfoundry/latest/docs`). Repo: `github.com/cloudfoundry/terraform-provider-cloudfoundry`. v3-API based (the current provider, not `cloudfoundry-community`).

## Provider block & authentication

```terraform
terraform {
  required_providers {
    cloudfoundry = { source = "cloudfoundry/cloudfoundry", version = "~> 1.17" }
  }
}
provider "cloudfoundry" {
  api_url  = "https://api.cf.eu10.hana.ondemand.com"
  user     = var.cf_user
  password = var.cf_password
}
```

| Argument | Required | Sensitive | Env var | Description |
|---|---|---|---|---|
| `api_url` | yes | no | `CF_API_URL` | CF API entry point. |
| `user` | user/pass flow | no | `CF_USER` | Login user. |
| `password` | user/pass flow | yes | `CF_PASSWORD` | Login password (requires `user`). |
| `origin` | no | no | `CF_ORIGIN` | Identity provider to log in with. |
| `cf_client_id` | client-creds flow | no | `CF_CLIENT_ID` | UAA client id. |
| `cf_client_secret` | client-creds flow | yes | `CF_CLIENT_SECRET` | UAA client secret (requires `cf_client_id`). |
| `access_token` | token flow | yes | `CF_ACCESS_TOKEN` | OAuth access token. |
| `refresh_token` | token flow | yes | `CF_REFRESH_TOKEN` | Refresh token (requires `access_token`). |
| `assertion_token` | JWT-bearer flow | yes | — | OAuth JWT assertion (JWT Bearer grant; typically with a custom `origin`). |
| `skip_ssl_validation` | no | no | — | Disable SSL certificate validation. |

**Fallback:** if no attributes and no env vars are set, the provider reads credentials from the CF CLI's `config.json` in `CF_HOME` — so an existing `cf login` session works.
**Extras:** `CF_APPEND_USER_AGENT` appends to the HTTP User-Agent; `ENABLE_CF_APP_LOG_TRACE=true` prints recent app error logs on a failed deploy.

## Terraform CLI workflow
```bash
terraform init                       # download cloudfoundry/cloudfoundry provider
terraform plan -out tf.plan          # preview
terraform apply tf.plan              # create/update (confirm first)
terraform import <address> <guid>    # adopt an existing object (by CF GUID)
terraform state list                 # inspect managed resources
terraform destroy                    # tear down (confirm first)
```

Most resources share read-only `id` (GUID), `created_at`, `updated_at`, and accept optional `labels` and `annotations` (maps of string).

---

## Resources

### cloudfoundry_org
| Argument | Required | Description |
|---|---|---|
| `name` | yes | Organization name. |
| `suspended` | no | Whether the org is suspended. |
| `labels` / `annotations` | no | Metadata. |

Read-only: `id`, `quota` (default quota assigned unless overridden), `created_at`, `updated_at`.

### cloudfoundry_space
| Argument | Required | Description |
|---|---|---|
| `name` | yes | Space name. |
| `org` | yes | Org GUID to create the space in. |
| `allow_ssh` | no | Allow SSH to app containers. |
| `isolation_segment` | no | Isolation segment GUID (must be entitled to the parent org). |
| `labels` / `annotations` | no | Metadata. |

Read-only: `id`, `quota` (assign via `cloudfoundry_space_quota`), timestamps.

### cloudfoundry_app
Push a buildpack or docker app. Identified by **name + org_name + space_name** (strings, not GUIDs).
| Argument | Required | Description |
|---|---|---|
| `name` | yes | App name. |
| `org_name` | yes | Org name. |
| `space_name` | yes | Space name. |
| `path` | no | Path to the app zip. Set `source_code_hash = filebase64sha256(path)` to trigger redeploys. |
| `docker_image` | no | Docker image URL (alternative to `path`); pair with nested `docker_credentials` for private repos. |
| `buildpacks` | no | List of buildpacks used to stage the app. |
| `stack` | no | Base OS/filesystem. |
| `command` | no | Custom start command. |
| `instances` | no | Instance count (default 1). |
| `memory` / `disk_quota` / `log_rate_limit_per_second` | no | Per-instance limits. |
| `environment` | no | Map of custom env vars. |
| `health_check_type` / `health_check_http_endpoint` / `health_check_interval` / `health_check_invocation_timeout` | no | Health check config (`port`/`process`/`http`). |
| `readiness_health_check_*` | no | Readiness health check equivalents. |
| `strategy` | no | `none` (default) / `rolling` / `blue-green`. |
| `app_deployed_running_check_interval` / `app_deployed_running_timeout` | no | Blue-green wait tuning. |
| `stopped` | no | Create the app stopped (default false = started). |
| `enable_ssh` | no | SSH access at app level. |
| `no_route` / `random_route` | no | Route creation control. |
| `timeout` | no | Health-check failure timeout (s). |
| `labels` / `annotations` | no | Metadata. |

Nested blocks:
- `routes` (list) — `{ route (FQDN), protocol (http2/http1/tcp) }`.
- `service_bindings` (list) — `{ service_instance (name), params (JSON string) }`.
- `processes` (list) — per-process overrides `{ type (required), command, instances, memory, disk_quota, health_check_*, readiness_health_check_*, log_rate_limit_per_second, timeout }`.
- `sidecars` (list) — `{ name (required), command, memory, process_types[] }`.
- `docker_credentials` — `{ username (required), password }`.

Read-only: `id`, timestamps.

### cloudfoundry_service_instance
| Argument | Required | Description |
|---|---|---|
| `name` | yes | Service instance name. |
| `space` | yes | Space GUID. |
| `type` | yes | `managed` or `user-provided`. |
| `service_plan` | no* | Plan GUID (conflicts with `service_plan_name`/`service_offering_name`). |
| `service_plan_name` + `service_offering_name` | no* | Plan by name (both together; conflicts with `service_plan`). |
| `parameters` | no | JSON string passed to the broker (managed; sensitive). |
| `credentials` | no | JSON string exposed to bound apps (user-provided; sensitive). |
| `route_service_url` / `syslog_drain_url` | no | User-provided only. |
| `tags` | no | List of tags shown in `VCAP_SERVICES`. |
| `labels` / `annotations` | no | Metadata. |

Nested `timeouts` (`create`/`update`/`delete`, default 40m). Read-only: `id`, `dashboard_url`, `upgrade_available`, `last_operation`, `maintenance_info`, timestamps.

### cloudfoundry_service_credential_binding
| Argument | Required | Description |
|---|---|---|
| `service_instance` | yes | Service instance GUID to bind. |
| `type` | yes | `app` (requires `app`) or `key` (service key). |
| `app` | when type=app | App GUID to bind. |
| `name` | no | Binding name (optional when type is app). |
| `parameters` | no | JSON string passed to the broker (sensitive). |
| `labels` / `annotations` | no | Metadata. |

Read-only: `id`, `credential_binding` (sensitive credentials), `last_operation`, timestamps.

### cloudfoundry_service_broker
| Argument | Required | Description |
|---|---|---|
| `name` | yes | Broker name. |
| `url` | yes | Broker URL. |
| `username` / `password` | yes | Broker auth credentials (password sensitive). |
| `space` | no | Restrict to a space GUID (omit for a global broker). |
| `labels` / `annotations` | no | Metadata. |

Other service resources: `cloudfoundry_service_instance_sharing` (share an instance into other spaces), `cloudfoundry_service_plan_visibility` (control plan visibility), `cloudfoundry_service_route_binding` (bind a route to a route service).

### cloudfoundry_route
| Argument | Required | Description |
|---|---|---|
| `domain` | yes | Domain GUID. |
| `space` | yes | Space GUID. |
| `host` | no | Hostname (not for tcp; wildcard `*` or <63 chars). |
| `path` | no | Path (not for tcp; <128 chars). |
| `port` | no | Port (tcp routes only). |
| `labels` / `annotations` | no | Metadata. |

Nested `destinations` (list) — `{ app_id, app_process_type, port, protocol, weight }`. Read-only: `id`, `url`, `protocol`, timestamps.

### cloudfoundry_domain
| Argument | Required | Description |
|---|---|---|
| `name` | yes | Domain name (3–253 chars, RFC 1035). |
| `internal` | no | Internal (container-to-container) vs external. |
| `org` | no | Scope to an org (else global). |
| `shared_orgs` | no | Additional orgs to share with. |
| `router_group` | no | Router group GUID (creates a tcp domain; not with `internal` or org-scoped). |
| `labels` / `annotations` | no | Metadata. |

Read-only: `id`, `supported_protocols`, timestamps.

### cloudfoundry_org_role / cloudfoundry_space_role
| Argument | Required | Description |
|---|---|---|
| `org` (org_role) / `space` (space_role) | yes | Target org/space GUID. |
| `type` | yes | Valid CF role type (e.g. `organization_manager`, `organization_auditor`, `space_developer`, `space_manager`). |
| `user` | no* | User GUID. |
| `username` | no* | Username (with `origin`). |
| `origin` | no | Identity provider for the UAA user. |

### cloudfoundry_org_quota / cloudfoundry_space_quota
| Argument | Required | Description |
|---|---|---|
| `name` | yes | Quota name. |
| `allow_paid_service_plans` | yes | Allow provisioning non-free plans. |
| `org` (space_quota only) | yes | Org GUID to create the space quota in. |
| `orgs` (org_quota) / `spaces` (space_quota) | no | GUID set to apply the quota to. |
| `total_memory` / `instance_memory` | no | Memory limits. |
| `total_app_instances` / `total_app_tasks` / `total_app_log_rate_limit` | no | App limits. |
| `total_routes` / `total_route_ports` | no | Route limits. |
| `total_services` / `total_service_keys` | no | Service limits. |
| `total_private_domains` (org_quota only) | no | Private-domain limit. |

### cloudfoundry_mta
Deploy a Multi-Target Application archive via the MTA deploy service.
| Argument | Required | Description |
|---|---|---|
| `space` | yes | Space GUID to deploy into. |
| `mtar_path` | no* | Local path to the `.mtar` (or use `mtar_url`). |
| `mtar_url` | no* | Remote `.mtar` URL. |
| `source_code_hash` | no | SHA256 of the archive to detect changes. |
| `deploy_strategy` | no | Deploy strategy (default normal). |
| `deploy_url` | no | Custom deploy-service URL (same landscape). |
| `extension_descriptors` / `extension_descriptors_string` | no | MTA extension file paths / contents. |
| `modules` | no | Deploy only named modules. |
| `namespace` | no | MTA namespace (host format). |
| `skip_idle_start` | no | Start the new version live, skip idle phase. |
| `version_rule` | no | Version rule for update deployments. |

Read-only: `id` (MTA ID), nested `mta` (services, metadata, modules).

### cloudfoundry_user
| Argument | Required | Description |
|---|---|---|
| `username` | yes | Username (typically email). |
| `email` | no | Email (defaults to username). |
| `given_name` / `family_name` | no | Names. |
| `origin` | no | IdP alias that authenticated the user. |
| `password` | no | Required if `origin` is `uaa` (sensitive). |
| `labels` / `annotations` | no | Metadata. |

Read-only: `id`, `groups` (UAA groups/roles), timestamps. Related: `cloudfoundry_user_cf`, `cloudfoundry_user_groups`.

### cloudfoundry_security_group
| Argument | Required | Description |
|---|---|---|
| `name` | yes | Security group name. |
| `globally_enabled_running` / `globally_enabled_staging` | no | Apply globally to running/staging apps. |
| `running_spaces` / `staging_spaces` | no | Space GUID sets to apply to at runtime/staging. |

Nested `rules` (list) — required `{ destination (CIDR/IP/range), protocol (tcp/udp/icmp/all) }`; optional `{ ports, code (icmp), type (icmp), description, log }`. Related: `cloudfoundry_security_group_space_bindings`.

### Other resources
- `cloudfoundry_isolation_segment` / `cloudfoundry_isolation_segment_entitlement` — dedicated placement pools + org entitlements.
- `cloudfoundry_buildpack` — manage a system buildpack.
- `cloudfoundry_network_policy` — container-to-container network policies.

---

## Data sources

Singular fetch-one + plural list pairs for most objects:

| Data source | Returns |
|---|---|
| `cloudfoundry_org` / `_orgs` | One / all orgs. |
| `cloudfoundry_space` / `_spaces` | One / all spaces. |
| `cloudfoundry_app` / `_apps` | One / all apps. |
| `cloudfoundry_service_instance` / `_instances` | Service instances. |
| `cloudfoundry_service_plan` / `_plans` | Service plans. |
| `cloudfoundry_service_broker` / `_brokers` | Service brokers. |
| `cloudfoundry_service_credential_binding` / `_bindings` (+ `_details`) | Credential bindings (+ credential details). |
| `cloudfoundry_service_route_binding` / `_bindings` | Route-service bindings. |
| `cloudfoundry_route` / `_routes` | Routes. |
| `cloudfoundry_domain` / `_domains` | Domains. |
| `cloudfoundry_org_quota` / `_quotas`, `cloudfoundry_space_quota` / `_quotas` | Quotas. |
| `cloudfoundry_org_role` / `_roles`, `cloudfoundry_space_role` / `_roles` | Roles. |
| `cloudfoundry_user` / `_users` | Users. |
| `cloudfoundry_security_group` / `_groups` | Security groups. |
| `cloudfoundry_isolation_segment` / `_segments` (+ `_entitlement`) | Isolation segments. |
| `cloudfoundry_stack` / `_stacks`, `cloudfoundry_buildpacks` | Stacks / buildpacks. |
| `cloudfoundry_mta` / `_mtas`, `cloudfoundry_remote_mtar_hash` | MTAs / remote mtar hash. |

---

## Import

Every resource imports by its CF **GUID**: `terraform import cloudfoundry_org.shop <org-guid>`. For IDs containing commas or special characters, use an `import` block with a resource identity (if the resource supports identity-based import). See the provider's IMPORT guide for the exact key per resource.
