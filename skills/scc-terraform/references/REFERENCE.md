# SAP Cloud Connector Terraform Provider — Reference

Provider source: `sap/scc` (provider name `scc`; `registry.terraform.io/providers/SAP/scc/latest/docs`). Repo: `github.com/SAP/terraform-provider-scc`. Manages an on-premises SAP Cloud Connector via its admin API.

## Provider block & authentication

```terraform
terraform {
  required_providers {
    scc = { source = "sap/scc", version = "~> 1.6" }
  }
}
provider "scc" {
  instance_url = "https://your-scc-host:8443"
  username     = var.scc_username
  password     = var.scc_password
  ca_certificate = file("${path.module}/certs/ca.pem")
}
```

| Argument | Required | Sensitive | Env var | Description |
|---|---|---|---|---|
| `instance_url` | yes | no | `SCC_INSTANCE_URL` | Cloud Connector base URL, e.g. `https://localhost:8443`. |
| `username` | basic-auth | no | `SCC_USERNAME` | Admin username for Basic Authentication. |
| `password` | basic-auth | yes | `SCC_PASSWORD` | Admin password for Basic Authentication. |
| `client_certificate` | mTLS | yes | `SCC_CLIENT_CERTIFICATE` | PEM client certificate for mutual-TLS auth (client cert first, then intermediates). |
| `client_key` | mTLS | yes | `SCC_CLIENT_KEY` | PEM private key matching `client_certificate`. |
| `ca_certificate` | no | yes | `SCC_CA_CERTIFICATE` | PEM CA cert used to verify the SCC **UI certificate** (include intermediates for the chain). |
| `skip_ssl_validation` | no | no | `SCC_SKIP_SSL_VALIDATION` | Skip TLS validation (default self-signed cert). Not recommended for production. Defaults to false. |

**Auth flows — use exactly one:** (1) Basic (`username` + `password`); (2) mutual TLS (`client_certificate` + `client_key`). `ca_certificate`/`skip_ssl_validation` govern how the client trusts the server, independent of the auth flow.

## Terraform CLI workflow
```bash
terraform init                       # download SAP/scc provider
terraform plan -out tf.plan          # preview
terraform apply tf.plan              # create/update (confirm first)
terraform import <address> <id>      # adopt an existing object
terraform state list                 # inspect managed resources
terraform destroy                    # tear down (confirm first)
```

---

## Resources

### scc_subaccount
Onboard/connect a subaccount using cloud user credentials.
| Argument | Required | Description |
|---|---|---|
| `region_host` | yes | Region host name (e.g. `cf.eu10.hana.ondemand.com`). |
| `subaccount` | yes | Subaccount ID. |
| `cloud_user` | create-time | BTP cloud user (optional in schema for import, but required to create/renew). |
| `cloud_password` | create-time | Password for the cloud user (sensitive; required to create/renew). |
| `connected` | no | `true` establishes the tunnel, `false` disconnects. Persisted from config; not reset on `ConnectFailure`. |
| `location_id` | no | Location identifier for this Cloud Connector. |
| `display_name` / `description` | no | Display name / description. |
| `is_managed` | no | Create as a managed subaccount (v2.19+). Immutable. |
| `auto_certificate_renewal` | no | Native SCC cert auto-renewal (v2.19+); skips the provider-side threshold check. |
| `auto_renew_before_days` | no | Days before expiry to renew (min 7, max 45). Skipped when `auto_certificate_renewal=true`. |
| `auto_trust_sync` | no | `false` (default) = one-time manual trust sync on connect; `true` = also server-side auto re-sync. |

Read-only: `tunnel` (`state` ∈ Connected/ConnectFailure/Disconnected, `connected_since`, `connections`, `user`, nested `application_connections`, `service_channels`, `subaccount_certificate`).

### scc_subaccount_using_auth
Same as `scc_subaccount` but onboards with a short-lived auth blob instead of user/password.
| Argument | Required | Description |
|---|---|---|
| `authentication_data` | create-time | Sensitive blob downloaded from the subaccount, valid ~5 min. Persisted in state; **updating forces recreation** (v2.17+). |
| `connected`, `location_id`, `display_name`, `description`, `is_managed`, `auto_certificate_renewal`, `auto_trust_sync` | no | As in `scc_subaccount`. |

Read-only: `region_host`, `subaccount`, `tunnel` (as above).

### scc_system_mapping
A virtual→internal host route.
| Argument | Required | Description |
|---|---|---|
| `region_host` / `subaccount` | yes | Subaccount identifiers. |
| `virtual_host` / `virtual_port` | yes | Cloud-side host/port. **Immutable** (change forces replacement). |
| `internal_host` / `internal_port` | yes | On-premise host/port. Port: numeric 1–65535, or `sapmsSID` / `sapgwXX` / `sapgwXXs` for RFC. |
| `protocol` | yes | `HTTP` / `HTTPS` / `RFC` / `RFCS` / `RFCWS` / `LDAP` / `LDAPS` / `TCP` / `TCPS`. |
| `backend_type` | yes | `abapSys` / `hana` / `applServerJava` / `netweaverCE` / `BC` / `PI` / `netweaverGW` / `otherSAPsys` / `nonSAPsys`. |
| `authentication_mode` | no | `NONE` / `NONE_RESTRICTED` / `X509_GENERAL` / `X509_RESTRICTED` / `KERBEROS`. |
| `host_in_header` | no | HTTP(S) only: `internal`/`INTERNAL` or `virtual`/`VIRTUAL` (default virtual). |
| `allowed_clients` | no | RFC only: list of 3-char SAP client IDs. |
| `snc_partner_name` | no | RFCS only: `p:<Distinguished_Name>`. |
| `sap_router` | no | RFC only: SAP router string (`/H/host/S/port` hops). |
| `sid` | no | System ID. |
| `description` | no | Description. |

Nested `blacklisted_users` (list): `{ client (3 chars), user }`. Read-only: `creation_date`, `enabled_resources_count`, `total_resources_count`.

### scc_system_mapping_resource
An allowed resource (URL path or RFC function) on a system mapping.
| Argument | Required | Description |
|---|---|---|
| `region_host` / `subaccount` | yes | Subaccount identifiers. |
| `virtual_host` / `virtual_port` | yes | Owning mapping's virtual host/port. |
| `url_path` | yes | URL path prefix or RFC function name. |
| `enabled` | no | Whether the resource is enabled. |
| `path_only` | no | true = exact match only (sub-paths excluded); false = path and all sub-paths. |
| `websocket_upgrade_allowed` | no | HTTP(S) only: allow websocket upgrade. |
| `description` | no | Description. |

### scc_domain_mapping
| Argument | Required | Description |
|---|---|---|
| `region_host` / `subaccount` | yes | Subaccount identifiers. |
| `internal_domain` | yes | On-premise-side domain. |
| `virtual_domain` | yes | Cloud-side domain. |

### scc_proxy_settings
| Argument | Required | Description |
|---|---|---|
| `host` | yes | Proxy host name. |
| `port` | yes | Proxy port (number). |
| `user` | no | Proxy auth username. |
| `password` | no | Proxy auth password (sensitive). |

Read-only: `id` (always `proxy-settings`).

### scc_subaccount_abap_service_channel
| Argument | Required | Description |
|---|---|---|
| `region_host` / `subaccount` | yes | Subaccount identifiers. |
| `abap_cloud_tenant_host` | yes | Host of the ABAP Cloud tenant. |
| `instance_number` | yes | Local instance number the ABAP system is reachable under. |
| `connections` | yes | Max open connections. |
| `snc_encrypted` | yes | Whether the channel is SNC-encrypted. |
| `enabled` | no | Open the channel. Default false — keep false until connectivity verified (activation is a separate call, HTTP 500 if host unreachable; disabled state is persisted). |
| `comment` | no | Comment. |

Read-only: `id`, `port` (`33<instance>` or `48<instance>` if SNC), `type`, `state` (`connected`, `connected_since_time_stamp`, `opened_connections`).

### scc_subaccount_k8s_service_channel
| Argument | Required | Description |
|---|---|---|
| `region_host` / `subaccount` | yes | Subaccount identifiers. |
| `k8s_cluster_host` | yes | Kubernetes cluster host. |
| `k8s_service_id` | yes | Service host inside the cluster. |
| `local_port` | yes | Local port for the channel. |
| `connections` | yes | Max open connections. |
| `enabled` | no | Open the channel. |
| `description` | no | Comment. |
| `id` | no | Unique channel id (positive integer). |

Read-only: `type`, `state` (as ABAP channel).

### scc_subject_pattern_rule
Principal-propagation subject pattern rule.
| Argument | Required | Description |
|---|---|---|
| `description` | yes | Rule description. |
| `index` | no | Rule index. |

Nested `condition` (required `operator`, `variable`; optional `value` — required when operator is `is`/`is_not`); `subject_pattern` (optional `cn`, `c`, `o`, `ou`, `l`, `st`, `email`).

### scc_backend_trust_store
Add a CA cert to the backend trust store.
| Argument | Required | Description |
|---|---|---|
| `certificate` | yes | PEM CA certificate (sensitive; `file("rootCA.pem")` or inline). Validated as PEM before upload. |

Read-only: `alias`, `issuer`, `valid_to`, `subject_dn` (`cn`, `c`, `o`, `ou`, `l`, `st`, `email`).

### Certificate resources (CA / system / UI stores)
Three variants per store, matching how the cert is obtained:
- `scc_ca_certificate_self_signed`, `scc_ca_certificate_signed_chain`, `scc_ca_certificate_pkcs12_certificate`
- `scc_system_certificate_self_signed`, `scc_system_certificate_signed_chain`, `scc_system_certificate_pkcs12_certificate`
- `scc_ui_certificate_self_signed`, `scc_ui_certificate_signed_chain`, `scc_ui_certificate_pkcs12_certificate`

`_self_signed` generates a self-signed cert (subject DN attributes); `_signed_chain` uploads a CA-signed cert + chain; `_pkcs12_certificate` imports a PKCS#12 bundle (base64 content + password). See the registry docs for each variant's exact fields.

### Actions (imperative)
Invoked with `action "scc_..." "name" { config { ... } }` + `terraform apply`:
- `scc_change_trust_store` — swap/rotate a trust store.
- `scc_create_backup` — create a Cloud Connector configuration backup.
- `scc_generate_csr` — generate a certificate signing request.

---

## Data sources

| Data source | Returns |
|---|---|
| `scc_subaccounts` | All configured subaccounts. |
| `scc_subaccount_configuration` | Full configuration of one subaccount. |
| `scc_system_mapping` / `scc_system_mappings` | One / all system mappings. |
| `scc_system_mapping_resource` / `scc_system_mapping_resources` | One / all mapping resources. |
| `scc_domain_mapping` / `scc_domain_mappings` | One / all domain mappings. |
| `scc_proxy_settings` | Proxy settings. |
| `scc_subaccount_abap_service_channel` / `_channels` | One / all ABAP service channels. |
| `scc_subaccount_k8s_service_channel` / `_channels` | One / all Kubernetes service channels. |
| `scc_subject_pattern_rule` / `scc_subject_pattern_rules` | One / all subject pattern rules. |
| `scc_backend_trust_store` | Backend trust store certificates. |
| `scc_ca_certificate` | CA certificate details. |
| `scc_system_certificate` | System certificate details. |

---

## Import

`terraform import <resource-address> <id>`. IDs are usually the composite key of the resource:
- `scc_subaccount` / `scc_subaccount_using_auth`: `region_host,subaccount`.
- `scc_system_mapping`: `region_host,subaccount,virtual_host,virtual_port`.
- `scc_system_mapping_resource`: the mapping key plus `url_path`.
- `scc_domain_mapping`: `region_host,subaccount,virtual_domain`.
- `scc_proxy_settings`: fixed id `proxy-settings`.
- Service channels: `region_host,subaccount,id`.

Check each resource's own "Import" section in the registry docs for the exact key layout.
