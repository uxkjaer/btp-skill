---
name: sci-terraform
description: Use when provisioning or managing SAP Cloud Identity Services (Identity Authentication / IAS) declaratively with the SAP/sap-cloud-identity-services Terraform provider — writing HCL for applications, application secrets, corporate IdPs, users, groups (and group assignments/bases), and custom SCIM schemas, and running terraform init/plan/apply/destroy/import.
---

# SAP Cloud Identity Services Terraform Provider

## Overview
Provision and manage **SAP Cloud Identity Services** (Identity Authentication Service / IAS, `*.accounts.ondemand.com`) declaratively with the official **`SAP/sap-cloud-identity-services`** Terraform provider (provider name `sci`; registry: `registry.terraform.io/providers/SAP/sap-cloud-identity-services`). This is the infrastructure-as-code way to manage the identity tenant: applications and their SSO/authentication schemas, application secrets, corporate (upstream) identity providers, users, SCIM groups and group assignments, and custom user schemas. For BTP-side role collections / trust configuration see [[btp-security]] and [[btp-terraform]].

## Prerequisites
- `terraform` (or `tofu`) installed and on `PATH`.
- Your SCI **tenant URL**, e.g. `https://<tenant>.accounts.ondemand.com`.
- Administrator credentials for one auth flow (below). Never commit secrets — source them from env vars or a secrets manager.

## Provider configuration
```terraform
terraform {
  required_providers {
    sci = { source = "SAP/sap-cloud-identity-services", version = "~> 0.7" }
  }
}

provider "sci" {
  tenant_url = "https://my-tenant.accounts.ondemand.com"
  # OAuth2 client creds sourced from SCI_CLIENT_ID / SCI_CLIENT_SECRET env vars
}
```
| Argument | Required | Purpose |
|---|---|---|
| `tenant_url` | yes | URL of the SCI tenant (`https://<tenant>.accounts.ondemand.com`). |
| `username` / `password` | Basic auth flow | User-administrator credentials (`SCI_USERNAME` / `SCI_PASSWORD` env). Sensitive. |
| `client_id` / `client_secret` | OAuth2 flow | System-administrator OAuth2 client creds (`SCI_CLIENT_ID` / `SCI_CLIENT_SECRET` env). Sensitive. |
| `p12_certificate_content` / `p12_certificate_password` | X.509 flow | Base64 PKCS#12 bundle (use `filebase64("cert.p12")`) + its password. Sensitive. |

**Three auth flows:** (1) Basic (username/password); (2) X.509 certificate (`p12_certificate_content` + `p12_certificate_password`); (3) OAuth2 client (`client_id` + `client_secret`). X.509 and OAuth2 require a **System** administrator; Basic requires a **User** administrator.

## Workflow
| Command | Purpose |
|---|---|
| `terraform init` | Download the `SAP/sap-cloud-identity-services` provider |
| `terraform plan` | Preview the changes |
| `terraform apply` | Create/update resources to match the config |
| `terraform destroy` | Tear down managed resources |
| `terraform import <addr> <id>` | Bring an existing SCI object under management |
| `terraform state list` / `terraform show` | Inspect current managed state |

## Resources (managed objects)
| Resource | Purpose |
|---|---|
| `sci_application` | An application with its `authentication_schema` (SSO type `saml2`/`openIdConnect`/`saml2oidc`, subject name identifier, assertion attributes, conditional authentication, SAML2/OIDC config, REST-API client auth). |
| `sci_application_secret` | A client-credentials secret for an application (API access scopes; `secret` returned only on create). |
| `sci_corporate_idp` | A corporate/upstream identity provider (`sapSSO`/`microsoftADFS`/`saml2`/`openIdConnect`) with identity federation and login-hint config. |
| `sci_user` | A SCIM user (name, emails, user type, custom schemas, initial password, SAP extension). |
| `sci_group` | A SCIM group with members and group extension (name/description). |
| `sci_group_base` | A SCIM group **without** managing its members (member assignments handled separately). |
| `sci_group_assignment` | Assign a single user/group member into a group (pairs with `sci_group_base`). |
| `sci_schema` | A custom SCIM schema definition (typed, multivalued, mutability, uniqueness attributes). |

## Data sources (read-only lookups)
Singular + plural pairs exist for most objects: `sci_application`/`sci_applications`, `sci_application_secret`/`sci_application_secrets`, `sci_corporate_idp`/`sci_corporate_idps`, `sci_user`/`sci_users`, `sci_group`/`sci_groups`, `sci_group_base`/`sci_group_bases`, `sci_group_assignment`/`sci_group_assignments`, `sci_schema`/`sci_schemas`.

## Common workflows
Create a user, a group, then assign the user to the group; and register an application with SAML2 SSO:
```terraform
resource "sci_user" "jane" {
  user_name = "jane@example.com"
  active    = true
  name      = { given_name = "Jane", family_name = "Doe" }
  emails    = [{ type = "work", value = "jane@example.com", primary = true }]
}

resource "sci_group_base" "eng" {
  display_name    = "Engineering"
  group_extension = { name = "engineering" }
}

resource "sci_group_assignment" "jane_eng" {
  group_id     = sci_group_base.eng.id
  group_member = { type = "User", value = sci_user.jane.id }
}

resource "sci_application" "shop" {
  name         = "Shop"
  display_name = "Shop Login"
  authentication_schema = {
    sso_type = "saml2"
    subject_name_identifier = { source = "Identity Directory", value = "mail" }
  }
}
```

## Notes & gotchas
- **`sci_group` vs `sci_group_base` + `sci_group_assignment`:** use `sci_group` to manage a group *and* its members in one resource; use `sci_group_base` (members unmanaged) together with `sci_group_assignment` when membership is managed elsewhere or per-member. Don't mix both styles on the same group.
- **`application_secret.secret` is only returned on create** — it is stored (sensitive) in state and never re-read by the API. Losing state means regenerating the secret. `application_id` is immutable (change forces a new secret).
- **`sso_type` acceptable values:** `openIdConnect`, `saml2`, `saml2oidc`. `corporate_idp.type`: `sapSSO`, `microsoftADFS`, `saml2`, `openIdConnect`.
- **`user.custom_schemas`** takes a JSON **string** — wrap with `jsonencode({...})`. Default SCIM `schemas` must be re-supplied if you override them with custom ones.
- **`user.send_mail`** (SAP extension) only affects initial creation and isn't returned by the API — expect an in-place diff on later runs if set to `true`.
- **Provider is pre-1.0 / beta** — pin the `version` and re-check the schema after upgrades. The `application` `authentication_schema` is deeply nested; see `references/REFERENCE.md` for the nested-attribute breakdown.
- **Import:** every resource supports `terraform import <addr> <scim-id>` (the object's SCIM/UUID id).
- **Destructive:** `terraform destroy` and replacement-forcing changes delete live identity objects (users, apps, groups) — always run `terraform plan` and **confirm with the user** before `apply`/`destroy`. Run all commands via the Bash tool.

See `references/REFERENCE.md` for the full resource/data-source catalog, per-resource arguments (including nested `authentication_schema`), auth-flow details, and import syntax.
