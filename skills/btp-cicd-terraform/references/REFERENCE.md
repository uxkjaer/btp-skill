# SAP BTP CI/CD Service Terraform Provider — Reference

Provider source: `sap/btp-services` (provider name `btpservice`; `registry.terraform.io/providers/SAP/btp-services/latest/docs`). Repo: `github.com/SAP/terraform-provider-btp-services`. All objects are prefixed `btpservice_cicd_` (the SAP BTP Continuous Integration & Delivery service).

## Provider block & authentication

```terraform
terraform {
  required_providers {
    btpservice = { source = "sap/btp-services", version = "~> 0.1" }
  }
}
provider "btpservice" {
  cicd {
    endpoint      = "https://cicd-service-url.cfapps.us10.hana.ondemand.com"
    token_url     = "https://your-subaccount.authentication.us10.hana.ondemand.com/oauth/token"
    client_id     = var.cicd_client_id
    client_secret = var.cicd_client_secret
  }
}
```

The provider uses the OAuth2 **client-credentials** flow. Configuration lives in a `cicd` block:

| Field | Sensitive | Env var | Description |
|---|---|---|---|
| `endpoint` | no | `BTP_CICD_ENDPOINT` | CI/CD service base URL. |
| `token_url` | no | `BTP_CICD_TOKEN_URL` | OAuth2 token endpoint. |
| `client_id` | no | `BTP_CICD_CLIENT_ID` | OAuth2 client ID. |
| `client_secret` | yes | `BTP_CICD_CLIENT_SECRET` | OAuth2 client secret. |
| `timeout` | no | — | HTTP request timeout in seconds (default 60). |

Get these values from a service key / binding of the CI/CD service instance.

## Terraform CLI workflow
```bash
terraform init                       # download SAP/btp-services provider
terraform plan -out tf.plan          # preview
terraform apply tf.plan              # create/update (confirm first)
terraform import <address> <id>      # adopt an existing object (by API id)
terraform state list                 # inspect managed resources
terraform destroy                    # tear down (confirm first)
```

Every resource has a read-only `id` (assigned by the API on creation) and an optional `description`.

---

## Resources

### btpservice_cicd_repository
Connect a Git repository.
| Argument | Required | Description |
|---|---|---|
| `name` | yes | Repository name (`[a-zA-Z0-9_-]`, max 64). |
| `clone_url` | yes | Git clone URL (max 255). |
| `clone_credential_id` | no | Credential id used to authenticate to the Git server (max 63). |
| `cloud_connector_credential_id` | no | `btpservice_cicd_credential_cloud_connector` id (Location ID) for on-premise cloning. |

Nested `event_receiver`: required `active` (bool), `scm_type` (`GITHUB`/`BITBUCKET_CLOUD`/`BITBUCKET`/`GITLAB`/`AZUREREPOS`); optional `webhook_token_credential_id` (required for all SCM types except `BITBUCKET_CLOUD`, max 63); read-only `webhook_id`. Read-only: `id`.

### btpservice_cicd_job
A pipeline build job.
| Argument | Required | Description |
|---|---|---|
| `name` | yes | Job name (`[a-zA-Z0-9_-]{1,64}`). |
| `active` | yes | Whether the job is active (inactive jobs cannot run). |
| `repository_id` | yes | Source repository id. |
| `branch` | yes | Branch pattern (required when `repository_id` is set). |
| `pipeline` | yes | `cpi` / `cf-env` / `kyma-cnb` / `sap-ui5-abap-fes`. |
| `pipeline_version` | yes | Pipeline version (e.g. `3.0`, `1.0`). |
| `pipeline_parameters` | yes | Pipeline parameters as a YAML **string** (`file()`/`templatefile()`). |
| `build_retention_days` | yes | Artifact retention, 1–28. |
| `max_builds_to_keep` | yes | Max retained builds. |
| `description` | no | Description. |

Nested `notification_configuration.ans`: required `active`, `credential_id`; optional `custom_tag`. Read-only: `id`.

### btpservice_cicd_trigger
| Argument | Required | Description |
|---|---|---|
| `job` | yes | Job name or id this trigger belongs to. **Immutable** (change forces recreation). |
| `type` | yes | Currently only `timer`. **Immutable**. |

Nested `timer`: optional `cron` (e.g. `0 9 * * 1-5`), `branch`. Read-only: `id`.

### btpservice_cicd_allowed_spaces
Restrict which CF spaces jobs may deploy to.
Nested `allowed_spaces` (list): required `space_guid` (CF space UUID), `comment` (why allowed, max 255).

### Credential resources
All share: required `name` (lowercase letters/numbers/hyphens only), optional `description`, read-only `id`. Secret fields are **not returned on reads** (state-only).

| Resource | Key (secret) fields |
|---|---|
| `btpservice_cicd_credential_basic_auth` | `username`, `password` (sensitive). |
| `btpservice_cicd_credential_basic_auth_custom_idp` | Basic auth against a custom IdP (username/password + IdP details). |
| `btpservice_cicd_credential_cert_based_auth_custom_idp` | Certificate-based auth against a custom IdP. |
| `btpservice_cicd_credential_service_key` | `key` (sensitive) — a BTP service key, must be valid JSON. |
| `btpservice_cicd_credential_cloud_connector` | `location_id` — Cloud Connector Location ID. |
| `btpservice_cicd_credential_container_registry` | Container registry credentials. |
| `btpservice_cicd_credential_kubernetes_config` | Kubernetes kubeconfig. |
| `btpservice_cicd_credential_secret_text` | A free-form secret text value (sensitive). |
| `btpservice_cicd_credential_webhook_secret` | `token` (sensitive) — webhook secret for a repository event receiver. |

### Actions (imperative)
Invoked with `action "btpservice_cicd_..." "name" { config { ... } }` + `terraform apply`:
- `btpservice_cicd_run_build` — trigger a build.
- `btpservice_cicd_abort_build` — abort a running build.
- `btpservice_cicd_delete_build` — delete a build.

---

## Data sources

| Data source | Returns |
|---|---|
| `btpservice_cicd_repository` / `btpservice_cicd_repositories` | One / all repositories. |
| `btpservice_cicd_repository_event_receiver` | A repository's event receiver. |
| `btpservice_cicd_repository_jobs` | Jobs of a repository. |
| `btpservice_cicd_repository_webhook_config` | A repository's webhook configuration. |
| `btpservice_cicd_job` / `btpservice_cicd_jobs` | One / all jobs. |
| `btpservice_cicd_job_credentials` | Credentials used by a job. |
| `btpservice_cicd_trigger` / `btpservice_cicd_triggers` | One / all triggers. |
| `btpservice_cicd_credential` / `btpservice_cicd_credentials` | One / all credentials. |
| `btpservice_cicd_credential_usage` | Where a credential is used. |
| `btpservice_cicd_builds` | Builds (history) of a job. |
| `btpservice_cicd_allowed_spaces` | Configured allowed CF spaces. |

---

## Import

`terraform import <resource-address> <id>` where `<id>` is the API-assigned identifier (the `id` read-only attribute), e.g. `terraform import btpservice_cicd_job.build <job-id>`. Check each resource's own "Import" section in the registry docs for the exact key layout.
