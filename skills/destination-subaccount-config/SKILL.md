---
name: destination-subaccount-config
description: Use when managing (CRUD) SAP BTP destinations, destination fragments, or certificates at the SUBACCOUNT level — listing, creating, updating, or deleting them via the Destination service REST API.
---

# Destination Subaccount Configuration

## Overview
Create, read, update, and delete **subaccount-level** destination configurations, destination fragments, and certificates via the SAP BTP **Destination service** REST API (all under the **v1** `/subaccountDestinations`, `/subaccountDestinationFragments`, and `/subaccountCertificates` endpoints). This is the management counterpart to the read-only lookups in [[destination-lookup]]; for the same operations at instance level see [[destination-instance-config]].

## Prerequisites
- Logged in to Cloud Foundry and targeting the space with the Destination service instance — see [[cf-cli-foundation]].
- An OAuth bearer token — obtain it with `destination-get-oauth-token` in [[destination-lookup]]. Every call needs `Authorization: Bearer <token>`.
- Your region domain, e.g. `eu10.hana.ondemand.com` (substitute for `{region}` in every URL).

All URLs use the base `https://destination-configuration.cfapps.{region}/destination-configuration/v1/`.

## Operations
| Operation | Endpoint | Purpose |
|---|---|---|
| `destination-list-subaccount-destinations` | `GET /subaccountDestinations` | List destinations (filter, paging, select names) |
| `destination-create-subaccount-destinations` | `POST /subaccountDestinations` | Create one or many destinations |
| `destination-update-subaccount-destinations` | `PUT /subaccountDestinations` | Update one or many destinations |
| `destination-delete-subaccount-destinations` | `DELETE /subaccountDestinations?$filter=` | Bulk-delete by filter |
| `destination-get-subaccount-destination` | `GET /subaccountDestinations/{name}` | Get a single destination |
| `destination-delete-subaccount-destination` | `DELETE /subaccountDestinations/{name}` | Delete a single destination |
| `destination-list-subaccount-fragments` | `GET /subaccountDestinationFragments` | List destination fragments |
| `destination-create-subaccount-fragment` | `POST /subaccountDestinationFragments` | Create a fragment |
| `destination-update-subaccount-fragment` | `PUT /subaccountDestinationFragments` | Update a fragment |
| `destination-get-subaccount-fragment` | `GET /subaccountDestinationFragments/{name}` | Get a single fragment |
| `destination-delete-subaccount-fragment` | `DELETE /subaccountDestinationFragments/{name}` | Delete a fragment |
| `destination-list-subaccount-certificates` | `GET /subaccountCertificates` | List certificates |
| `destination-create-subaccount-certificates` | `POST /subaccountCertificates` | Upload or generate certificates |
| `destination-update-subaccount-certificates` | `PUT /subaccountCertificates` | Update or (re)generate certificates |
| `destination-delete-subaccount-certificates` | `DELETE /subaccountCertificates?$filter=` | Bulk-delete by filter |
| `destination-get-subaccount-certificate` | `GET /subaccountCertificates/{name}` | Get a single certificate |
| `destination-delete-subaccount-certificate` | `DELETE /subaccountCertificates/{name}` | Delete a single certificate |
| `destination-get-subaccount-certificate-public-keys` | `GET /subaccountCertificates/{name}/publicKeys` | Get a certificate's public keys |
| `destination-patch-subaccount-destination` | `PATCH /subaccountDestinations` | Partially update a destination |
| `destination-patch-subaccount-fragment` | `PATCH /subaccountDestinationFragments` | Partially update a fragment |
| `destination-get-subaccount-destination-labels` | `GET /subaccountDestinations/{name}/labels` | Get destination labels |
| `destination-put-subaccount-destination-labels` | `PUT /subaccountDestinations/{name}/labels` | Replace destination labels |
| `destination-patch-subaccount-destination-labels` | `PATCH /subaccountDestinations/{name}/labels` | Add/remove destination labels |
| `destination-get-subaccount-fragment-labels` | `GET /subaccountDestinationFragments/{name}/labels` | Get fragment labels |
| `destination-put-subaccount-fragment-labels` | `PUT /subaccountDestinationFragments/{name}/labels` | Replace fragment labels |
| `destination-patch-subaccount-fragment-labels` | `PATCH /subaccountDestinationFragments/{name}/labels` | Add/remove fragment labels |
| `destination-get-subaccount-certificate-labels` | `GET /subaccountCertificates/{name}/labels` | Get certificate labels |
| `destination-put-subaccount-certificate-labels` | `PUT /subaccountCertificates/{name}/labels` | Replace certificate labels |
| `destination-patch-subaccount-certificate-labels` | `PATCH /subaccountCertificates/{name}/labels` | Add/remove certificate labels |

## Common workflows
```bash
TOKEN=$(curl -s -X POST "<uaa.url>/oauth/token" -u '<id>:<secret>' -d 'grant_type=client_credentials' | jq -r .access_token)
BASE="https://destination-configuration.cfapps.eu10.hana.ondemand.com/destination-configuration/v1"

# Create an HTTP destination
curl -X POST "$BASE/subaccountDestinations" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"Name":"my-api","Type":"HTTP","URL":"https://example.com","Authentication":"NoAuthentication","ProxyType":"Internet"}'

# List then fetch one
curl -X GET "$BASE/subaccountDestinations?\$select=Name" -H "Authorization: Bearer $TOKEN"
curl -X GET "$BASE/subaccountDestinations/my-api" -H "Authorization: Bearer $TOKEN"
```

## Notes & gotchas
- All endpoints here are **v1** and operate on the **subaccount** level.
- Create/update accept either a single object (`destination`/`certificate`) or an array (bulk `destinations`/`certificates`) — bulk is one API call for many items.
- Destination `Type` is one of `HTTP`, `RFC`, `MAIL`, `LDAP`; the config object is otherwise open (passthrough) — add `URL`, `Authentication`, `ProxyType`, etc. as needed.
- **On-premise + principal propagation**: set `ProxyType=OnPremise` and `Authentication=PrincipalPropagation`; `URL` is the Cloud Connector virtual host, e.g. `https://vhcals4hcs:44300`. The backend protocol is governed by the CC system mapping, so the service **normalizes the stored `URL` scheme to `http://`** for OnPremise destinations (a re-GET after create/update shows `http://` even if you sent `https://`) — this is expected. The matching CC mapping must use an X.509 auth mode and the subaccount trust certificate must exist (see [[destination-trust]] and [[cloud-connector-administration]]).
- Certificates can be **uploaded** (base64 `Content`) or **generated** (`attributes` with `CN`, `Validity`, `AutomaticRenew`, `Password`).
- Bulk deletes require a `$filter` (in-list condition); single deletes use `/{name}` in the path.
- **Labels format:** `PUT /labels` body is a JSON array of `{"key","values"}` objects: `[{"key":"env","values":["prod"]}]`. `PATCH /labels` body is `{"action":"ADD"|"DELETE","labels":[{"key":"...","values":[...]}]}`.
- **Destructive:** all `delete-*` operations remove config — confirm before running. Run every call via the Bash tool.

See `references/REFERENCE.md` for complete parameters, schemas, and payload examples.
