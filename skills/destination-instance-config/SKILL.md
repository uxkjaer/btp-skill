---
name: destination-instance-config
description: Use when managing (CRUD) SAP BTP destinations, destination fragments, or certificates at the service-INSTANCE level — listing, creating, updating, or deleting them via the Destination service REST API.
---

# Destination Instance Configuration

## Overview
Create, read, update, and delete **instance-level** destination configurations, destination fragments, and certificates via the SAP BTP **Destination service** REST API (all under the **v1** `/instanceDestinations`, `/instanceDestinationFragments`, and `/instanceCertificates` endpoints). This is the instance-level counterpart to [[destination-subaccount-config]] — the request/response shapes are identical, only the path segment differs (`instance*` vs `subaccount*`). For read-only lookups see [[destination-lookup]].

## Prerequisites
- Logged in to Cloud Foundry and targeting the space with the Destination service instance — see [[cf-cli-foundation]].
- An OAuth bearer token — obtain it with `destination-get-oauth-token` in [[destination-lookup]]. Every call needs `Authorization: Bearer <token>`.
- Your region domain, e.g. `eu10.hana.ondemand.com` (substitute for `{region}` in every URL).

All URLs use the base `https://destination-configuration.cfapps.{region}/destination-configuration/v1/`.

## Operations
| Operation | Endpoint | Purpose |
|---|---|---|
| `destination-list-instance-destinations` | `GET /instanceDestinations` | List destinations (filter, paging, select names) |
| `destination-create-instance-destinations` | `POST /instanceDestinations` | Create one or many destinations |
| `destination-update-instance-destinations` | `PUT /instanceDestinations` | Update one or many destinations |
| `destination-delete-instance-destinations` | `DELETE /instanceDestinations?$filter=` | Bulk-delete by filter |
| `destination-get-instance-destination` | `GET /instanceDestinations/{name}` | Get a single destination |
| `destination-delete-instance-destination` | `DELETE /instanceDestinations/{name}` | Delete a single destination |
| `destination-list-instance-fragments` | `GET /instanceDestinationFragments` | List destination fragments |
| `destination-create-instance-fragment` | `POST /instanceDestinationFragments` | Create a fragment |
| `destination-update-instance-fragment` | `PUT /instanceDestinationFragments` | Update a fragment |
| `destination-get-instance-fragment` | `GET /instanceDestinationFragments/{name}` | Get a single fragment |
| `destination-delete-instance-fragment` | `DELETE /instanceDestinationFragments/{name}` | Delete a fragment |
| `destination-list-instance-certificates` | `GET /instanceCertificates` | List certificates |
| `destination-create-instance-certificates` | `POST /instanceCertificates` | Upload or generate certificates |
| `destination-update-instance-certificates` | `PUT /instanceCertificates` | Update or (re)generate certificates |
| `destination-delete-instance-certificates` | `DELETE /instanceCertificates?$filter=` | Bulk-delete by filter |
| `destination-get-instance-certificate` | `GET /instanceCertificates/{name}` | Get a single certificate |
| `destination-delete-instance-certificate` | `DELETE /instanceCertificates/{name}` | Delete a single certificate |
| `destination-get-instance-certificate-public-keys` | `GET /instanceCertificates/{name}/publicKeys` | Get a certificate's public keys |
| `destination-patch-instance-destination` | `PATCH /instanceDestinations` | Partially update a destination |
| `destination-patch-instance-fragment` | `PATCH /instanceDestinationFragments` | Partially update a fragment |
| `destination-get-instance-destination-labels` | `GET /instanceDestinations/{name}/labels` | Get destination labels |
| `destination-put-instance-destination-labels` | `PUT /instanceDestinations/{name}/labels` | Replace destination labels |
| `destination-patch-instance-destination-labels` | `PATCH /instanceDestinations/{name}/labels` | Add/remove destination labels |
| `destination-get-instance-fragment-labels` | `GET /instanceDestinationFragments/{name}/labels` | Get fragment labels |
| `destination-put-instance-fragment-labels` | `PUT /instanceDestinationFragments/{name}/labels` | Replace fragment labels |
| `destination-patch-instance-fragment-labels` | `PATCH /instanceDestinationFragments/{name}/labels` | Add/remove fragment labels |
| `destination-get-instance-certificate-labels` | `GET /instanceCertificates/{name}/labels` | Get certificate labels |
| `destination-put-instance-certificate-labels` | `PUT /instanceCertificates/{name}/labels` | Replace certificate labels |
| `destination-patch-instance-certificate-labels` | `PATCH /instanceCertificates/{name}/labels` | Add/remove certificate labels |

## Common workflows
```bash
TOKEN=$(curl -s -X POST "<uaa.url>/oauth/token" -u '<id>:<secret>' -d 'grant_type=client_credentials' | jq -r .access_token)
BASE="https://destination-configuration.cfapps.eu10.hana.ondemand.com/destination-configuration/v1"

# Create an instance-level HTTP destination
curl -X POST "$BASE/instanceDestinations" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"Name":"my-api","Type":"HTTP","URL":"https://example.com","Authentication":"NoAuthentication","ProxyType":"Internet"}'

# List then fetch one
curl -X GET "$BASE/instanceDestinations?\$select=Name" -H "Authorization: Bearer $TOKEN"
curl -X GET "$BASE/instanceDestinations/my-api" -H "Authorization: Bearer $TOKEN"
```

## Notes & gotchas
- All endpoints here are **v1** and operate on the **service-instance** level. Everything else mirrors [[destination-subaccount-config]] exactly.
- Instance-level destinations are scoped to the bound service instance; subaccount-level are shared across the subaccount. `destination-consume` resolves instance first, then subaccount.
- Create/update accept a single object (`destination`/`certificate`) or an array (bulk `destinations`/`certificates`) — bulk is one API call for many items.
- Destination `Type` is one of `HTTP`, `RFC`, `MAIL`, `LDAP`; the config object is otherwise open (passthrough).
- **On-premise + principal propagation**: set `ProxyType=OnPremise` and `Authentication=PrincipalPropagation`; `URL` is the Cloud Connector virtual host, e.g. `https://vhcals4hcs:44300`. The service **normalizes the stored `URL` scheme to `http://`** for OnPremise destinations (a re-GET shows `http://` even if you sent `https://`) — this is expected; the backend protocol is set by the CC system mapping. See [[destination-trust]] and [[cloud-connector-administration]].
- Certificates can be uploaded (base64 `Content`) or generated (`attributes` with `CN`, `Validity`, `AutomaticRenew`, `Password`).
- Bulk deletes require a `$filter` (in-list condition); single deletes use `/{name}` in the path.
- **Labels format:** `PUT /labels` body is a JSON array of `{"key","values"}` objects: `[{"key":"env","values":["prod"]}]`. `PATCH /labels` body is `{"action":"ADD"|"DELETE","labels":[{"key":"...","values":[...]}]}`.
- **Destructive:** all `delete-*` operations remove config — confirm before running. Run every call via the Bash tool.

See `references/REFERENCE.md` for complete parameters, schemas, and payload examples.
