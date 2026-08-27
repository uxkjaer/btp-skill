---
name: scc-terraform
description: Use when provisioning or managing an SAP Cloud Connector declaratively with the SAP/scc Terraform provider — writing HCL for subaccount onboarding, system/domain mappings and mapping resources, ABAP/Kubernetes service channels, proxy settings, backend trust store, CA/system/UI certificates and subject pattern rules, and running terraform init/plan/apply/destroy/import.
---

# SAP Cloud Connector Terraform Provider

## Overview
Provision and manage an on-premises **SAP Cloud Connector (SCC)** declaratively with the official **`SAP/scc`** Terraform provider (provider name `scc`; registry: `registry.terraform.io/providers/SAP/scc`). This is the infrastructure-as-code alternative to driving the Cloud Connector admin REST API directly: onboard/connect subaccounts, define system & domain mappings and their resources, open ABAP/Kubernetes service channels, configure proxy settings, and manage the backend trust store and CA/system/UI certificates. For the imperative REST-API equivalents see [[cloud-connector-administration]] (writes) and [[cloud-connector-monitoring]] (read-only health/status). For BTP-side connectivity see [[btp-terraform]].

## Prerequisites
- `terraform` (or `tofu`) installed and on `PATH`.
- Network access to the Cloud Connector admin endpoint, e.g. `https://your-scc-host:8443`.
- Cloud Connector **administrator** credentials for one auth flow (below). Never commit secrets — source them from env vars or a secrets manager.
- For onboarding a subaccount: BTP cloud user/password (or a short-lived `authentication_data` blob) and the subaccount's `region_host` + `subaccount` id.

## Provider configuration
```terraform
terraform {
  required_providers {
    scc = { source = "sap/scc", version = "~> 1.6" }
  }
}

provider "scc" {
  instance_url   = "https://your-scc-host:8443"   # or SCC_INSTANCE_URL
  username       = var.scc_username                # or SCC_USERNAME
  password       = var.scc_password                # or SCC_PASSWORD (sensitive)
  ca_certificate = file("${path.module}/certs/ca.pem")  # verify the SCC UI cert
}
```
| Argument | Required | Purpose |
|---|---|---|
| `instance_url` | yes* | Cloud Connector base URL (`https://host:8443`). `SCC_INSTANCE_URL` env. |
| `username` / `password` | Basic-auth flow | SCC administrator credentials (`SCC_USERNAME` / `SCC_PASSWORD`). Password sensitive. |
| `client_certificate` / `client_key` | mTLS flow | PEM client cert + key for mutual-TLS auth (`SCC_CLIENT_CERTIFICATE` / `SCC_CLIENT_KEY`). Sensitive. |
| `ca_certificate` | no | PEM CA cert to verify the SCC **UI certificate** (`SCC_CA_CERTIFICATE`). Sensitive. |
| `skip_ssl_validation` | no | Skip TLS validation (self-signed default cert). `SCC_SKIP_SSL_VALIDATION`. **Not for production.** |

**Two auth flows — use one, not both:** (1) Basic (`username` + `password`); (2) mutual TLS (`client_certificate` + `client_key`).

## Workflow
| Command | Purpose |
|---|---|
| `terraform init` | Download the `SAP/scc` provider |
| `terraform plan` | Preview the changes |
| `terraform apply` | Create/update SCC configuration |
| `terraform destroy` | Tear down managed config |
| `terraform import <addr> <id>` | Adopt an existing SCC object |
| `terraform state list` / `terraform show` | Inspect managed state |

## Resources (managed objects)
| Area | Key resources |
|---|---|
| Subaccount | `scc_subaccount` (onboard with cloud user/password), `scc_subaccount_using_auth` (onboard with a short-lived `authentication_data` blob) |
| System mappings | `scc_system_mapping` (virtual→internal host route), `scc_system_mapping_resource` (allowed URL path / RFC function on a mapping) |
| Domain mappings | `scc_domain_mapping` (virtual→internal domain) |
| Service channels | `scc_subaccount_abap_service_channel`, `scc_subaccount_k8s_service_channel` |
| Connector config | `scc_proxy_settings` (outbound proxy) |
| Trust & certificates | `scc_backend_trust_store`, `scc_ca_certificate_{self_signed,signed_chain,pkcs12_certificate}`, `scc_system_certificate_{self_signed,signed_chain,pkcs12_certificate}`, `scc_ui_certificate_{self_signed,signed_chain,pkcs12_certificate}` |
| Access rules | `scc_subject_pattern_rule` (principal-propagation subject pattern) |

**Actions** (imperative, invoked via `terraform apply` on an `action` block): `scc_change_trust_store`, `scc_create_backup`, `scc_generate_csr`.

## Data sources (read-only lookups)
`scc_subaccounts`, `scc_subaccount_configuration`, `scc_system_mapping`/`scc_system_mappings`, `scc_system_mapping_resource`/`scc_system_mapping_resources`, `scc_domain_mapping`/`scc_domain_mappings`, `scc_proxy_settings`, `scc_subaccount_abap_service_channel`/`scc_subaccount_abap_service_channels`, `scc_subaccount_k8s_service_channel`/`scc_subaccount_k8s_service_channels`, `scc_subject_pattern_rule`/`scc_subject_pattern_rules`, `scc_backend_trust_store`, `scc_ca_certificate`, `scc_system_certificate`.

## Common workflows
Onboard a subaccount, connect it, then wire a backend HTTPS system mapping and expose one URL path:
```terraform
resource "scc_subaccount" "dev" {
  region_host    = "cf.eu10.hana.ondemand.com"
  subaccount     = "12345678-abcd-1234-abcd-1234567890ab"
  cloud_user     = var.btp_user
  cloud_password = var.btp_password
  connected      = true
  location_id    = "loc-dev"
}

resource "scc_system_mapping" "backend" {
  region_host         = scc_subaccount.dev.region_host
  subaccount          = scc_subaccount.dev.subaccount
  virtual_host        = "myvhost"
  virtual_port        = "443"
  internal_host       = "backend.corp"
  internal_port       = "8000"
  protocol            = "HTTPS"
  backend_type        = "abapSys"
  authentication_mode = "NONE"
}

resource "scc_system_mapping_resource" "api" {
  region_host  = scc_subaccount.dev.region_host
  subaccount   = scc_subaccount.dev.subaccount
  virtual_host = scc_system_mapping.backend.virtual_host
  virtual_port = scc_system_mapping.backend.virtual_port
  url_path     = "/sap/opu/odata"
  enabled      = true
  path_only    = false
}
```

## Notes & gotchas
- **`cloud_user`/`cloud_password` (or `authentication_data`) are required at create** even though marked optional — the optional flag exists to support `terraform import`. `authentication_data` is a short-lived blob (expires ~5 min after download), is persisted in state, and **changing it forces recreation**.
- **`connected` is not auto-reset on failure:** on `ConnectFailure` the provider warns but keeps `connected = true`. To recover, set `connected = false`, apply, then set back to `true`.
- **System-mapping virtual host/port are immutable** — changing `virtual_host`/`virtual_port` forces replacement. `allowed_clients`, `snc_partner_name`, `blacklisted_users`, `sap_router` apply to RFC-based protocols only; `host_in_header` and websocket upgrade apply to HTTP(S) only.
- **`authentication_mode`** ∈ `NONE`, `NONE_RESTRICTED`, `X509_GENERAL`, `X509_RESTRICTED`, `KERBEROS`. `backend_type` ∈ `abapSys`, `hana`, `applServerJava`, `netweaverCE`, `BC`, `PI`, `netweaverGW`, `otherSAPsys`, `nonSAPsys`. `protocol` ∈ `HTTP`, `HTTPS`, `RFC`, `RFCS`, `RFCWS`, `LDAP`, `LDAPS`, `TCP`, `TCPS`.
- **ABAP service channel:** keep `enabled = false` until SCC DNS/connectivity to `abap_cloud_tenant_host` is verified — activation is a separate call that returns HTTP 500 if unreachable; the provider persists the disabled state (no import needed), so fix connectivity and re-apply.
- **Auto-renewal:** `auto_certificate_renewal = true` lets the Cloud Connector renew the subaccount certificate natively (skips the provider's `auto_renew_before_days` check, min 7 / max 45 days); the BTP admin must also enable it in the cockpit.
- **Certificate resources come in three flavours** per store (CA / system / UI): `_self_signed`, `_signed_chain`, `_pkcs12_certificate`. Pick the one matching how you obtained the cert.
- **HA:** only the **master** node accepts configuration changes — point `instance_url` at the master (check role via [[cloud-connector-monitoring]]).
- **Import:** most resources import by their composite key (e.g. `region_host,subaccount` for a subaccount; add `virtual_host,virtual_port` for a mapping). `scc_proxy_settings` imports with the fixed id `proxy-settings`. Check each resource's Import section in the registry docs.
- **Destructive:** `terraform destroy`, disconnecting (`connected = false`), and replacement-forcing changes alter live connectivity — always run `terraform plan` and **confirm with the user** before `apply`/`destroy`. Run all commands via the Bash tool.

See `references/REFERENCE.md` for the full resource/data-source catalog, per-resource arguments, auth-flow details, and import syntax.
