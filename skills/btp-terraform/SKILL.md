---
name: btp-terraform
description: Use when provisioning or managing SAP BTP resources declaratively with the SAP/btp Terraform provider — writing HCL for subaccounts, directories, entitlements, environment instances, services, destinations, roles/trust, and running terraform init/plan/apply/destroy/import.
---

# BTP Terraform Provider

## Overview
Provision and manage SAP BTP resources declaratively with the official **`SAP/btp`** Terraform provider (registry: `registry.terraform.io/providers/SAP/btp`). This is the infrastructure-as-code alternative to the `btp` CLI — the same global-account/directory/subaccount hierarchy, entitlements, environments, services, destinations, and security objects, but defined as HCL and reconciled by `terraform`. For imperative one-off commands use the `btp` CLI skills ([[btp-cli-foundation]], [[btp-subaccounts]], [[btp-entitlements]], [[btp-environments]], [[btp-services]], [[btp-security]]).

## Prerequisites
- `terraform` (or `tofu`) installed and on `PATH`.
- A BTP **global account subdomain** (the `globalaccount` — found in the cockpit's global account view).
- Credentials for one auth flow (below). Never commit secrets — source them from env vars or a secrets manager.

## Provider configuration
```terraform
terraform {
  required_providers {
    btp = { source = "SAP/btp", version = "~> 1.26" }
  }
}

provider "btp" {
  globalaccount = "my-global-account-subdomain"
  # username/password sourced from BTP_USERNAME / BTP_PASSWORD env vars
}
```
| Argument | Required | Purpose |
|---|---|---|
| `globalaccount` | yes | Subdomain of the global account to manage. |
| `username` / `password` | for user/pass flow | Credentials (`BTP_USERNAME` / `BTP_PASSWORD` env). Sensitive. Not compatible with SAP Universal ID — use S-/P-user ID. |
| `idp` | for custom IdP | Trust configuration **name** (not URL) as shown in the cockpit. |
| `cli_server_url` | no | BTP CLI server URL; defaults to `https://cli.btp.cloud.sap`. Override only for private-cloud landscapes. |
| `tls_client_certificate` / `tls_client_key` / `tls_idp_url` | for X509 flow | PEM cert/key + IdP URL for certificate-based auth. |
| `assertion` / `idtoken` | alt (custom IdP) | JWT assertion / id token instead of user+password (`BTP_ASSERTION` / `BTP_IDTOKEN`). |

## Related Terraform skills

BTP infrastructure often spans multiple providers. **Before writing any HCL, ask the user whether they also need any of the following skills loaded**, then invoke each confirmed skill via the Skill tool before continuing:

| Skill | When to load |
|---|---|
| `btp-skills:cf-terraform` | Creating a CF environment instance — load to handle spaces, apps, service instances, and roles inside the org |
| `btp-skills:sci-terraform` | Configuring SAP Cloud Identity Services (IAS) — load for applications, IdPs, users, and groups |
| `btp-skills:scc-terraform` | Provisioning Cloud Connector subaccount mappings and system/service channels |
| `btp-skills:btp-cicd-terraform` | Setting up the SAP BTP CI/CD service — load for repositories, jobs, and credentials |

> **Tip:** If the user's request mentions CF environments, identity, Cloud Connector, or CI/CD, suggest the relevant skill proactively rather than waiting to be asked.

## Workflow
| Command | Purpose |
|---|---|
| `terraform init` | Download the `SAP/btp` provider and init the working dir |
| `terraform plan` | Preview the changes Terraform will make |
| `terraform apply` | Create/update resources to match the config |
| `terraform destroy` | Tear down managed resources |
| `terraform import <addr> <id>` | Bring an existing BTP resource under management |
| `terraform state list` / `terraform show` | Inspect current managed state |

## Resources (managed objects)
| Area | Key resources |
|---|---|
| Directory | `btp_directory`, `btp_directory_entitlement`, `btp_directory_role`, `btp_directory_role_collection`, `btp_directory_role_collection_assignment`, `btp_directory_api_credential` |
| Subaccount | `btp_subaccount`, `btp_subaccount_entitlement`, `btp_subaccount_environment_instance`, `btp_subaccount_subscription`, `btp_subaccount_api_credential`, `btp_subaccount_security_settings` |
| Services | `btp_subaccount_service_instance`, `btp_subaccount_service_binding`, `btp_subaccount_service_broker` |
| Destinations | `btp_subaccount_destination`, `btp_subaccount_destination_generic`, `btp_subaccount_destination_fragment`, `btp_subaccount_destination_certificate` |
| Roles & trust | `btp_subaccount_role`, `btp_subaccount_role_collection`, `btp_subaccount_role_collection_assignment`, `btp_subaccount_trust_configuration`, `btp_globalaccount_role_collection`, `btp_globalaccount_role_collection_assignment`, `btp_globalaccount_trust_configuration`, `btp_globalaccount_security_settings`, `btp_globalaccount_resource_provider` |
| DR | `btp_disaster_recovery_subaccount_pair` |

## Data sources (read-only lookups)
Most resources have a singular (`data.btp_subaccount`) and plural/list (`data.btp_subaccounts`) data source. Notable extras: `btp_whoami`, `btp_regions`, `btp_subaccount_service_offerings`/`_plans`, `btp_subaccount_apps`, `btp_subaccount_users`, `btp_subaccount_labels`, `btp_globalaccount_with_hierarchy`, `btp_globalaccount_entitlements_with_data_centers`.

## Common workflows
Create a subaccount, entitle a service, deploy Cloud Foundry, then assign a role collection:
```terraform
resource "btp_subaccount" "dev" {
  name      = "sa-shop-dev"
  subdomain = "sd-shop-dev"
  region    = "eu10"
}

resource "btp_subaccount_entitlement" "cf" {
  subaccount_id = btp_subaccount.dev.id
  service_name  = "cloudfoundry"
  plan_name     = "standard"
}

resource "btp_subaccount_environment_instance" "cf" {
  subaccount_id    = btp_subaccount.dev.id
  name             = "shop-dev-cf"
  environment_type = "cloudfoundry"
  service_name     = "cloudfoundry"
  plan_name        = "standard"
  parameters       = jsonencode({ instance_name = "shop-dev-cf" })
  depends_on       = [btp_subaccount_entitlement.cf]
}

resource "btp_subaccount_role_collection_assignment" "admin" {
  subaccount_id        = btp_subaccount.dev.id
  role_collection_name = "Subaccount Administrator"
  user_name            = "jane@example.com"
}
```

## Notes & gotchas
- **Entitlement `amount`** applies only to numeric-quota plans (categories `SERVICE`, `QUOTA_BASED_APPLICATION`, `PLATFORM`, `ENVIRONMENT`). Setting it on `ELASTIC_SERVICE`/`ELASTIC_LIMITED`/`APPLICATION` plans errors — mirrors the CLI numeric-vs-multitenant split in [[btp-entitlements]].
- **JSON-in-string params:** `parameters` on environment instances and service instances is a **string** — wrap objects with `jsonencode({...})`.
- **Ordering:** entitle before you provision (use `depends_on` or implicit references); the environment instance needs the entitlement present first.
- **`idp` is a name, not a URL** — the Trust Configuration name from the cockpit.
- **Region & subdomain are immutable** on `btp_subaccount`; changing them forces replacement.
- **Import:** every resource supports `terraform import`; IDs are usually the BTP resource GUID (composite for assignments — see `references/REFERENCE.md`).
- **Destructive:** `terraform destroy` and any change that forces replacement delete live BTP resources — always run `terraform plan` and **confirm with the user** before `apply`/`destroy`. Run all commands via the Bash tool.

See `references/REFERENCE.md` for the full resource/data-source catalog, per-resource arguments, auth-flow details, and import syntax.
