---
name: btp-cicd-terraform
description: Use when provisioning or managing the SAP BTP Continuous Integration & Delivery (CI/CD) service declaratively with the SAP/btp-services Terraform provider — writing HCL for CI/CD repositories, jobs, timer triggers, allowed spaces, and the various credential types, and running terraform init/plan/apply/destroy/import (plus run/abort/delete-build actions).
---

# SAP BTP CI/CD Service Terraform Provider

## Overview
Provision and manage the **SAP BTP Continuous Integration & Delivery (CI/CD) service** declaratively with the official **`SAP/btp-services`** Terraform provider (provider name `btpservice`; registry: `registry.terraform.io/providers/SAP/btp-services`). All resources are prefixed `btpservice_cicd_` — connect Git repositories, define build jobs and pipelines, add timer triggers, manage the credentials (basic auth, service keys, Cloud Connector, container registry, Kubernetes, webhook secrets, etc.), and restrict which Cloud Foundry spaces jobs may deploy to. For provisioning the CI/CD service *instance* itself and other BTP resources see [[btp-terraform]]; for deploying the built artifacts see [[cf-push-deploy]].

## Prerequisites
- `terraform` (or `tofu`) installed and on `PATH`.
- A running **CI/CD service** subscription/instance and an OAuth2 service-key/binding for it (gives you `endpoint`, `token_url`, `client_id`, `client_secret`).
- Never commit secrets — source them from env vars or a secrets manager.

## Provider configuration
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
    # client_id / client_secret sourced from BTP_CICD_CLIENT_ID / BTP_CICD_CLIENT_SECRET env vars
  }
}
```
The provider uses the OAuth2 **client-credentials** flow. The `cicd` block (and each field) can be supplied via env vars: `BTP_CICD_ENDPOINT`, `BTP_CICD_TOKEN_URL`, `BTP_CICD_CLIENT_ID`, `BTP_CICD_CLIENT_SECRET`. `timeout` (seconds, default 60) tunes the HTTP request timeout.

## Workflow
| Command | Purpose |
|---|---|
| `terraform init` | Download the `SAP/btp-services` provider |
| `terraform plan` | Preview the changes |
| `terraform apply` | Create/update CI/CD config |
| `terraform destroy` | Tear down managed config |
| `terraform import <addr> <id>` | Adopt an existing CI/CD object |
| `terraform state list` / `terraform show` | Inspect managed state |

## Resources (managed objects)
| Area | Key resources |
|---|---|
| Repository & jobs | `btpservice_cicd_repository` (Git repo + event receiver/webhook), `btpservice_cicd_job` (pipeline build job), `btpservice_cicd_trigger` (timer schedule) |
| Deploy targets | `btpservice_cicd_allowed_spaces` (CF spaces jobs may deploy to) |
| Credentials | `btpservice_cicd_credential_basic_auth`, `btpservice_cicd_credential_basic_auth_custom_idp`, `btpservice_cicd_credential_cert_based_auth_custom_idp`, `btpservice_cicd_credential_service_key`, `btpservice_cicd_credential_cloud_connector`, `btpservice_cicd_credential_container_registry`, `btpservice_cicd_credential_kubernetes_config`, `btpservice_cicd_credential_secret_text`, `btpservice_cicd_credential_webhook_secret` |

**Actions** (imperative, via `action` blocks + `terraform apply`): `btpservice_cicd_run_build`, `btpservice_cicd_abort_build`, `btpservice_cicd_delete_build`.

## Data sources (read-only lookups)
`btpservice_cicd_repository`/`btpservice_cicd_repositories`, `btpservice_cicd_repository_event_receiver`, `btpservice_cicd_repository_jobs`, `btpservice_cicd_repository_webhook_config`, `btpservice_cicd_job`/`btpservice_cicd_jobs`, `btpservice_cicd_job_credentials`, `btpservice_cicd_trigger`/`btpservice_cicd_triggers`, `btpservice_cicd_credential`/`btpservice_cicd_credentials`, `btpservice_cicd_credential_usage`, `btpservice_cicd_builds`, `btpservice_cicd_allowed_spaces`.

## Common workflows
Add a credential, connect a repo (with a GitHub webhook), define a Cloud Foundry pipeline job, and schedule it:
```terraform
resource "btpservice_cicd_credential_basic_auth" "git" {
  name     = "git-pat"
  username = "ci-bot"
  password = var.git_token
}

resource "btpservice_cicd_repository" "app" {
  name                = "shop-app"
  clone_url           = "https://github.com/example/shop-app"
  clone_credential_id = btpservice_cicd_credential_basic_auth.git.id
  event_receiver = {
    active   = true
    scm_type = "GITHUB"
  }
}

resource "btpservice_cicd_job" "build" {
  name                = "shop-build"
  active              = true
  repository_id       = btpservice_cicd_repository.app.id
  branch              = "main"
  pipeline            = "cf-env"
  pipeline_version    = "3.0"
  pipeline_parameters = file("${path.module}/pipeline.yml")
  build_retention_days = 14
  max_builds_to_keep   = 50
}

resource "btpservice_cicd_trigger" "nightly" {
  job   = btpservice_cicd_job.build.id
  type  = "timer"
  timer = { cron = "0 2 * * *", branch = "main" }
}
```

## Notes & gotchas
- **Credential secrets are write-only:** `password`/`key`/`token` on the `btpservice_cicd_credential_*` resources are **not returned by the API on reads** — they live only in Terraform state. Keep state secure; losing it means re-entering the secret.
- **Credential names** must be lowercase letters, numbers, and hyphens only. Repository/job names use `[a-zA-Z0-9_-]` (max 64).
- **`btpservice_cicd_job` pipelines:** `pipeline` ∈ `cpi`, `cf-env`, `kyma-cnb`, `sap-ui5-abap-fes`; `pipeline_parameters` is a **YAML string** — load with `file()` / `templatefile()`. `build_retention_days` must be 1–28.
- **`btpservice_cicd_repository.event_receiver`:** `scm_type` ∈ `GITHUB`, `BITBUCKET_CLOUD`, `BITBUCKET`, `GITLAB`, `AZUREREPOS`; `webhook_token_credential_id` (a `btpservice_cicd_credential_webhook_secret`) is required for all SCM types **except** `BITBUCKET_CLOUD`.
- **`btpservice_cicd_trigger`:** `job` and `type` are immutable (changing forces recreation); `type` currently only supports `timer` with a nested `timer { cron, branch }`.
- **Cloud Connector cloning:** set `btpservice_cicd_repository.cloud_connector_credential_id` to a `btpservice_cicd_credential_cloud_connector` (holds a Location ID) to clone through an on-premise Cloud Connector.
- **`btpservice_cicd_allowed_spaces`** gates which CF spaces (by `space_guid`) jobs may deploy to — each entry needs a `comment`.
- **Provider is pre-1.0 / beta** — pin the `version` and re-check schemas after upgrades.
- **Import:** resources import by the API-assigned `id` (e.g. `terraform import btpservice_cicd_job.build <job-id>`). Check each resource's Import section in the registry docs.
- **Destructive:** `terraform destroy`, replacement-forcing changes, and the `btpservice_cicd_abort_build`/`btpservice_cicd_delete_build` actions affect live CI/CD config and builds — always run `terraform plan` and **confirm with the user** before `apply`/`destroy`. Run all commands via the Bash tool.

See `references/REFERENCE.md` for the full resource/data-source catalog, per-resource arguments, auth details, and import syntax.
