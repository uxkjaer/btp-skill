# BTP Terraform Provider — Reference

Provider source: `SAP/btp` (`registry.terraform.io/providers/SAP/btp/latest/docs`). Repo: `github.com/SAP/terraform-provider-btp`.

## Provider block & authentication

```terraform
terraform {
  required_providers {
    btp = { source = "SAP/btp", version = "~> 1.26" }
  }
}
provider "btp" {
  globalaccount = "my-global-account-subdomain"
  username      = var.username   # or BTP_USERNAME
  password      = var.password   # or BTP_PASSWORD
}
```

| Argument | Required | Sensitive | Env var | Description |
|---|---|---|---|---|
| `globalaccount` | yes | no | — | Subdomain of the global account to manage (cockpit → global account view). |
| `username` | user/pass flow | no | `BTP_USERNAME` | Login user, usually an e-mail. Use S-/P-user ID if the e-mail maps to multiple accounts. |
| `password` | user/pass flow | yes | `BTP_PASSWORD` | Password. 2FA not supported; not compatible with SAP Universal ID (see SAP Note 3085908). |
| `idp` | custom IdP only | no | — | Identity provider **name** (Trust Configuration name in the cockpit), not a URL. |
| `cli_server_url` | no | no | — | BTP CLI server URL. Default `https://cli.btp.cloud.sap`; override for private-cloud landscapes. |
| `assertion` | alt (custom IdP) | yes | `BTP_ASSERTION` | Valid assertion JWT instead of username/password. |
| `idtoken` | alt (SAP-internal) | yes | `BTP_IDTOKEN` | Valid id token instead of username/password. |
| `tls_client_certificate` | X509 flow | no | — | PEM-encoded client certificate. |
| `tls_client_key` | X509 flow | no | — | PEM-encoded private key. |
| `tls_idp_url` | X509 flow | no | — | URL of the identity provider for X509 auth. |

**Auth flows:** (1) username/password with the default IdP; (2) username/password + `idp` for a custom IdP; (3) X509 with `tls_client_certificate` + `tls_client_key` + `tls_idp_url` (+ `idp`); (4) `assertion`/`idtoken` JWT.

## Terraform CLI workflow
```bash
terraform init                       # download SAP/btp provider
terraform plan -out tf.plan          # preview
terraform apply tf.plan              # create/update (confirm first)
terraform import <address> <id>      # adopt an existing resource
terraform state list                 # inspect managed resources
terraform destroy                    # tear down (confirm first)
```

---

## Resources

### Subaccount

#### btp_subaccount
Create/manage a subaccount.
| Argument | Required | Description |
|---|---|---|
| `name` | yes | Descriptive name for customer-facing UIs. |
| `region` | yes | Region (e.g. `eu10`). Immutable — change forces replacement. |
| `subdomain` | yes | Unique subdomain within the region. Immutable. |
| `description` | no | Description. |
| `parent_id` | no | ID of parent (directory or global account). |
| `labels` | no | Map of set of strings. |
| `usage` | no | `UNSET` / `NOT_USED_FOR_PRODUCTION` / `USED_FOR_PRODUCTION`. |
| `beta_enabled` | no | Allow beta services/apps. |
| `skip_auto_entitlement` | no | Skip auto-assignment of base entitlements. |

Read-only: `id`, `state`, `created_by`, `created_date`, `last_modified`, `contract_status`, `parent_features`.
```terraform
resource "btp_subaccount" "this" {
  name      = "sa-shop-dev"
  subdomain = "sd-shop-dev"
  region    = "eu10"
  usage     = "NOT_USED_FOR_PRODUCTION"
  labels    = { costcenter = ["1234"] }
}
```

#### btp_subaccount_entitlement
Assign a service-plan quota to a subaccount.
| Argument | Required | Description |
|---|---|---|
| `subaccount_id` | yes | Subaccount ID. |
| `service_name` | yes | Entitled service name. |
| `plan_name` | yes | Entitled plan name. |
| `amount` | no | Numeric quota. Only for categories `SERVICE`, `QUOTA_BASED_APPLICATION`, `PLATFORM`, `ENVIRONMENT`. Errors for `ELASTIC_SERVICE`/`ELASTIC_LIMITED`/`APPLICATION`. |
| `plan_unique_identifier` | no | Disambiguates identical plans with different pricing. |

Read-only: `id`, `plan_id`, `category`, `state`, `created_date`, `last_modified`.

#### btp_subaccount_environment_instance
Provision an environment (e.g. Cloud Foundry org).
| Argument | Required | Description |
|---|---|---|
| `subaccount_id` | yes | Subaccount ID. |
| `name` | yes | Environment instance name. |
| `environment_type` | yes | Environment type (e.g. `cloudfoundry`). |
| `service_name` | yes | Service name in the broker catalog. |
| `plan_name` | yes | Plan name in the broker catalog. |
| `parameters` | yes | Config parameters as a JSON **string** (use `jsonencode`). |
| `landscape_label` | no | Landscape within the region to deploy on. |
| `timeouts` | no | Nested `create`/`update`/`delete` timeouts. |

Read-only: `id`, `broker_id`, `dashboard_url`, `state`, `type`, `plan_id`, `service_id`, `platform_id`, `tenant_id`, `custom_labels`, `created_date`, `last_modified`, `operation`.

#### btp_subaccount_service_instance
| Argument | Required | Description |
|---|---|---|
| `subaccount_id` | yes | Subaccount ID. |
| `name` | yes | Service instance name. |
| `serviceplan_id` | no* | Plan ID (or supply `serviceplan_name` + `service_offering_name`). |
| `serviceplan_name` | no* | Plan name. |
| `service_offering_name` | no* | Offering name for the plan. |
| `parameters` | no | Config parameters as JSON string (sensitive). |
| `labels` | no | Map of set of strings. |
| `shared` | no | Enable instance sharing (plan must support it). |
| `timeouts` | no | Nested `create`/`update`/`delete`. |

Read-only: `id`, `state`, `ready`, `usable`, `dashboard_url`, `platform_id`, `context`, `referenced_instance_id`, `created_date`, `last_modified`.

#### btp_subaccount_service_binding
Bind to a service instance. Key args: `subaccount_id`, `service_instance_id`, `name`, `parameters` (JSON string). Read-only: `id`, `credentials`, `state`, `ready`.

#### btp_subaccount_service_broker
Register a service broker. Key args: `subaccount_id`, `name`, `url`, `username`, `password`.

#### btp_subaccount_subscription
Subscribe to a multitenant app. Key args: `subaccount_id`, `app_name`, `plan_name`, `parameters` (JSON string).

#### btp_subaccount_api_credential
Create API credentials (client id/secret or X509) for a subaccount. Key args: `subaccount_id`, `name`, plus optional `certificate_passed`/`read_only`.

#### btp_subaccount_security_settings
Manage subaccount security settings (token/session config, default IdP, redirect URIs).

### Directory

#### btp_directory
| Argument | Required | Description |
|---|---|---|
| `name` | yes | Directory name. |
| `parent_id` | no | Parent directory/global account ID. |
| `description` | no | Description. |
| `labels` | no | Map of set of strings. |
| `features` | no | Directory features (e.g. authorizations, entitlements management). |

- `btp_directory_entitlement` — like `btp_subaccount_entitlement` but with `directory_id`.
- `btp_directory_role`, `btp_directory_role_collection`, `btp_directory_role_collection_assignment` — role management at directory level.
- `btp_directory_api_credential` — API credentials scoped to a directory.

### Global account

- `btp_globalaccount_role`, `btp_globalaccount_role_collection`, `btp_globalaccount_role_collection_assignment` — global-account role management.
- `btp_globalaccount_trust_configuration` — establish trust to an IdP at global-account level.
- `btp_globalaccount_security_settings` — token/session/IdP settings for the global account.
- `btp_globalaccount_resource_provider` — register a hyperscaler resource provider (AWS/Azure/GCP).
- `btp_globalaccount_api_credential` — API credentials for the global account.

### Roles & trust (subaccount)
- `btp_subaccount_role` — create a role from a role template.
- `btp_subaccount_role_collection` — create a role collection.
- `btp_subaccount_role_collection_assignment` — assign a role collection to a user/group.
  | Argument | Required | Description |
  |---|---|---|
  | `subaccount_id` | yes | Subaccount ID. |
  | `role_collection_name` | yes | Role collection name. |
  | `user_name` | no | User to assign. |
  | `group_name` | no | Group to assign. |
  | `attribute_name` / `attribute_value` | no | Attribute-based assignment. |
  | `origin` | no | IdP hosting the user/group (custom IdP only). |
- `btp_subaccount_role_collection_base` / `btp_subaccount_role_collection_role` — lower-level role-collection composition.
- `btp_subaccount_trust_configuration` — trust to an IdP at subaccount level.

### Destinations
- `btp_subaccount_destination` — a typed destination (HTTP/RFC/MAIL/LDAP) at subaccount level. Mirrors [[destination-subaccount-config]].
- `btp_subaccount_destination_generic` — a destination defined via a free-form property map.
- `btp_subaccount_destination_fragment` — a reusable destination fragment.
- `btp_subaccount_destination_certificate` — upload/manage a destination certificate.

### Disaster recovery
- `btp_disaster_recovery_subaccount_pair` — pair a primary/secondary subaccount for DR.

---

## Data sources

Singular + plural pairs exist for most objects; supply the parent ID (`subaccount_id`/`directory_id`) and a selector.

| Data source | Returns |
|---|---|
| `btp_whoami` | The logged-in user context. |
| `btp_regions` | Available regions for the global account. |
| `btp_globalaccount` / `btp_globalaccount_with_hierarchy` | Global account details / full directory+subaccount tree. |
| `btp_directories` / `btp_directory` | List / one directory. |
| `btp_subaccounts` / `btp_subaccount` | List / one subaccount. |
| `btp_subaccount_entitlements` / `btp_subaccount_entitlement` | Entitlements of a subaccount. |
| `btp_globalaccount_entitlements` / `btp_globalaccount_entitlements_with_data_centers` | Global-account entitlements (with data-center detail). |
| `btp_subaccount_environments` / `btp_subaccount_environment_instances` / `btp_subaccount_environment_instance` | Environment types / instances. |
| `btp_subaccount_service_offerings` / `btp_subaccount_service_offering` | Marketplace offerings. |
| `btp_subaccount_service_plans` / `btp_subaccount_service_plan` | Plans of an offering. |
| `btp_subaccount_service_instances` / `btp_subaccount_service_instance` | Service instances. |
| `btp_subaccount_service_bindings` / `btp_subaccount_service_binding` | Service bindings. |
| `btp_subaccount_service_brokers` / `btp_subaccount_service_broker` | Service brokers. |
| `btp_subaccount_subscriptions` / `btp_subaccount_subscription` | App subscriptions. |
| `btp_subaccount_apps` / `btp_subaccount_app` | Subscribed apps. |
| `btp_subaccount_destinations` / `btp_subaccount_destination` (+ `_generic`, `_fragment(s)`, `_certificate(s)`, `_names`, `_trust`) | Destinations & related objects. |
| `btp_subaccount_users` / `btp_subaccount_user` | Users. |
| `btp_subaccount_roles` / `btp_subaccount_role` | Roles. |
| `btp_subaccount_role_collections` / `btp_subaccount_role_collection` (+ `_base(s)`, `_role(s)`) | Role collections. |
| `btp_subaccount_identity_providers` / `btp_subaccount_identity_provider` | Trust configurations. |
| `btp_subaccount_trust_configurations` / `btp_subaccount_trust_configuration` | Trust configs. |
| `btp_subaccount_security_settings` | Security settings. |
| `btp_subaccount_labels` / `btp_directory_labels` | Labels. |
| Directory / global-account equivalents | `btp_directory_*`, `btp_globalaccount_*` mirror the subaccount data sources (roles, role collections, users, entitlements, trust, identity providers). |

---

## Import

Every resource supports `terraform import <resource-address> <id>`. IDs:
- Simple resources (`btp_subaccount`, `btp_directory`, `btp_subaccount_service_instance`, …): the BTP resource GUID.
- Scoped resources (`btp_subaccount_entitlement`, `btp_subaccount_role`, …): a comma-separated composite key, e.g. `subaccount_id,service_name,plan_name` for an entitlement.
- Assignments (`btp_subaccount_role_collection_assignment`): composite of subaccount ID + role collection name + assignee.

Check the resource's own "Import" section in the registry docs for the exact key layout before importing.
