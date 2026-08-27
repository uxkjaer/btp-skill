# SAP Cloud Identity Services Terraform Provider — Reference

Provider source: `SAP/sap-cloud-identity-services` (provider name `sci`; `registry.terraform.io/providers/SAP/sap-cloud-identity-services/latest/docs`). Repo: `github.com/SAP/terraform-provider-sap-cloud-identity-services`.

## Provider block & authentication

```terraform
terraform {
  required_providers {
    sci = { source = "SAP/sap-cloud-identity-services", version = "~> 0.7" }
  }
}
provider "sci" {
  tenant_url = "https://my-tenant.accounts.ondemand.com"
}
```

| Argument | Required | Sensitive | Env var | Description |
|---|---|---|---|---|
| `tenant_url` | yes | no | — | URL of the SCI tenant (`https://<tenant>.accounts.ondemand.com`). |
| `username` | basic-auth flow | no | `SCI_USERNAME` | User name for Basic Authentication (requires a User administrator). |
| `password` | basic-auth flow | yes | `SCI_PASSWORD` | Password for Basic Authentication. |
| `client_id` | oauth2 flow | yes | `SCI_CLIENT_ID` | Client ID for OAuth2 client authentication (requires a System administrator). |
| `client_secret` | oauth2 flow | yes | `SCI_CLIENT_SECRET` | Client secret for OAuth2 client authentication. |
| `p12_certificate_content` | x509 flow | yes | — | Base64-encoded `.p12` (PKCS#12) bundle for X.509 auth. Use `filebase64("cert.p12")`. |
| `p12_certificate_password` | x509 flow | yes | — | Password to decrypt the `.p12` content. |

**Auth flows:** (1) Basic — `username`+`password`; (2) X.509 — `p12_certificate_content`+`p12_certificate_password`; (3) OAuth2 — `client_id`+`client_secret`. For X.509/OAuth2 use a System administrator; for Basic use a User administrator (see the "Add administrators" help page — fetch credentials from the admin's Certificates/Secrets section).

## Terraform CLI workflow
```bash
terraform init                       # download SAP/sap-cloud-identity-services provider
terraform plan -out tf.plan          # preview
terraform apply tf.plan              # create/update (confirm first)
terraform import <address> <scim-id> # adopt an existing object
terraform state list                 # inspect managed resources
terraform destroy                    # tear down (confirm first)
```

---

## Resources

### sci_application
Create an application and configure its authentication/SSO behaviour.

| Argument | Required | Description |
|---|---|---|
| `name` | yes | Name of the application. |
| `description` | no | Free-text description. |
| `display_name` | no | Display name shown on the logon screen. |
| `parent_application_id` | no | ID of the parent application to inherit configuration from. |
| `multi_tenant_app` | no | Internal use only. |
| `authentication_schema` | no | SSO/authentication config (nested, below). |

Read-only: `id`, `meta`.

**`authentication_schema` (nested)** — key optional attributes:
- `sso_type` — `openIdConnect` / `saml2` / `saml2oidc`.
- `subject_name_identifier` — `{ source, value, fallback_attribute }`; `source` e.g. `Identity Directory`.
- `subject_name_identifier_function` — `none` / `upperCase` / `lowerCase`.
- `assertion_attributes` (list) — `{ attribute_name, attribute_value }` sourced from the Identity Directory.
- `advanced_assertion_attributes` (list) — like assertion attributes but `source` can be `Corporate Identity Provider` / `Expression`.
- `conditional_authentication` (list) — rules `{ identity_provider_id, user_email_domain, user_type, user_group, ip_network_range }`; `user_type` ∈ `public|employee|customer|partner|external|onboardee`.
- `default_authenticating_idp` — IdP UUID used when no conditional rule matches.
- `saml2_config` — `{ acs_endpoints[], slo_endpoints[], signing_certificates[], encryption_certificate, digest_algorithm (sha1|sha256|sha512), sign_assertions, sign_auth_responses, require_signed_auth_requests, response_elements_to_encrypt (none|wholeAssertion|subjectNameId|attributes|subjectNameIdAndAttributes), default_name_id_format, saml_metadata_url, ... }`.
- `oidc_config` — `{ redirect_uris[], post_logout_redirect_uris[], front_channel_logout_uris[], back_channel_logout_uris[], restricted_grant_types[], proxy_config{acrs}, token_policy{access_token_format(default|jwt|opaque), jwt_validity, refresh_validity, refresh_parallel, refresh_token_rotation_scenario(off|online|mobile), max_exchange_period} }`.
- `rest_api_authentication` — `{ allow_public_client_flows, all_apis_access, allow_locking, unlock }`.

```terraform
resource "sci_application" "shop" {
  name         = "Shop"
  display_name = "Shop Login"
  authentication_schema = {
    sso_type = "saml2"
    subject_name_identifier = { source = "Identity Directory", value = "mail" }
    assertion_attributes = [{ attribute_name = "mail", attribute_value = "mail" }]
  }
}
```

### sci_application_secret
Client-credentials secret for an application.
| Argument | Required | Description |
|---|---|---|
| `application_id` | yes | Application this secret belongs to. **Immutable** — changing forces a new secret. |
| `description` | no | Human-readable description. |
| `authorization_scopes` | no | Set of scopes: `manageApp`, `oAuth`, `readUserProfile`, `manageUsers`, `manageAMSPolicies`. |
| `api_names` | no | Set of API names the secret may access. |
| `all_apis_access` | no | If true, grants access to all APIs regardless of scopes. |
| `valid_to` | no | Expiry, full UTC `YYYY-MM-DDTHH:MM:SSZ`. |

Read-only: `id`, `client_id`, `hint`, `secret` (**sensitive; only available right after creation** — not returned on subsequent reads).

### sci_corporate_idp
An upstream/corporate identity provider.
| Argument | Required | Description |
|---|---|---|
| `display_name` | yes | Display name of the corporate IdP. |
| `name` | no | Unique name. |
| `type` | no | `sapSSO` / `microsoftADFS` / `saml2` / `openIdConnect`. |
| `logout_url` | no | Redirect URL after logout. |
| `forward_all_sso_requests` | no | If true, all auth requests go to this IdP when it's the default. |
| `login_hint_config` | no | `{ login_hint_type (none|userInput|mail|loginName), send_method (urlParam|authRequest) }`. |

Nested config (per type): `identity_federation` `{ use_local_user_store, allow_local_users_only, apply_local_idp_auth_and_checks, required_groups[] }`; `oidc_config` `{ discovery_url, client_id, client_secret, scopes[], enable_pkce, subject_name_identifier (none|email), token_endpoint_auth_method (clientSecretPost|clientSecretBasic|privateKeyJwt|privateKeyJwtRfc7523) }`; plus SAML2 config. Read-only: `id`.

### sci_user
A SCIM user.
| Argument | Required | Description |
|---|---|---|
| `user_name` | yes | Unique user name. |
| `active` | no | Whether the user is active (default false). |
| `display_name` | no | Display name. |
| `user_type` | no | `public` (default) / `partner` / `customer` / `external` / `onboardee` / `employee`. |
| `initial_password` | no | Sensitive; forces a password change on first login. |
| `custom_schemas` | no | JSON **string** of custom-schema attributes (use `jsonencode`). |
| `schemas` | no | SCIM schemas set (defaults to core + SAP extension). |

Nested: `name` `{ given_name, family_name, honorific_prefix }`; `emails` (list) `{ type (work|home|other), value, primary }`; `sap_extension_user` `{ mail_verified, send_mail }`. Read-only: `id`.

### sci_group
A SCIM group with membership.
| Argument | Required | Description |
|---|---|---|
| `display_name` | yes | Display name of the group. |
| `schemas` | no | SCIM schemas set (defaults to core Group + SAP custom Group). |

Nested: `group_extension` `{ name, description }`; `group_members` (list) `{ type (User|Group), value (SCIM id) }`. Read-only: `id`.

### sci_group_base
Same schema as `sci_group` but **does not manage members** — pair with `sci_group_assignment`.

### sci_group_assignment
Assign one member into a group.
| Argument | Required | Description |
|---|---|---|
| `group_id` | yes | Target group's SCIM id. |
| `group_member` | yes | `{ value (SCIM id, required), type (User|Group) }`. |

### sci_schema
A custom SCIM schema.
| Argument | Required | Description |
|---|---|---|
| `id` | yes | Unique id, pattern `urn:<namespace>:<resource-type>`. |
| `name` | yes | Unique schema name. |
| `description` | no | Description. |
| `schemas` | no | SCIM schemas set (defaults to core Schema). |

Nested `attributes` (list) — required per attribute: `name`, `type` (`string`/`boolean`/`decimal`/`integer`/`dateTime`/`binary`/`reference`/`complex`), `multivalued`, `mutability` (`readOnly`/`readWrite`/`writeOnly`/`immutable`), `returned` (`always`/`never`/`default`/`request`), `uniqueness` (`none`/`server`/`global`); optional: `description`, `required`, `case_exact`, `canonical_values[]`.

---

## Data sources

Singular fetch-one + plural list pairs. Supply the object id (or a filter) as documented per data source.

| Data source | Returns |
|---|---|
| `sci_application` / `sci_applications` | One / all applications. |
| `sci_application_secret` / `sci_application_secrets` | One / all secrets of an application. |
| `sci_corporate_idp` / `sci_corporate_idps` | One / all corporate IdPs. |
| `sci_user` / `sci_users` | One / all users. |
| `sci_group` / `sci_groups` | One / all groups (with members). |
| `sci_group_base` / `sci_group_bases` | One / all groups (without members). |
| `sci_group_assignment` / `sci_group_assignments` | One / all group member assignments. |
| `sci_schema` / `sci_schemas` | One / all custom schemas. |

---

## Import

Every resource supports `terraform import <resource-address> <id>` where `<id>` is the object's SCIM/UUID identifier (the `id` read-only attribute). Check each resource's own "Import" section in the registry docs for the exact key before importing (e.g. `sci_group_assignment` uses a composite of group id + member).
