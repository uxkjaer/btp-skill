---
name: destination-trust
description: Use when working with the SAP BTP Destination service's SAML trust — fetching SAML2 IdP metadata, or getting/generating/rotating/deleting the active and passive X.509 trust certificates.
---

# Destination Trust (SAML & X.509)

## Overview
Manage the SAP BTP **Destination service**'s SAML trust and its X.509 signing certificates via the **v1** `/saml2Metadata` REST endpoints. Use these when configuring SAML-based trust with an identity provider, or when rotating the certificate the Destination service uses to sign SAML assertions. All operations are **subaccount-level** and take **no parameters** (beyond region + token). Read-only lookups live in [[destination-lookup]].

## Prerequisites
- Logged in to Cloud Foundry and targeting the space with the Destination service instance — see [[cf-cli-foundation]].
- An OAuth bearer token — obtain it with `destination-get-oauth-token` in [[destination-lookup]]. Every call needs `Authorization: Bearer <token>`.
- Your region domain, e.g. `eu10.hana.ondemand.com` (substitute for `{region}` in every URL).

Base: `https://destination-configuration.cfapps.{region}/destination-configuration/v1/`

## Operations
| Operation | Endpoint | Purpose |
|---|---|---|
| `destination-get-saml-metadata` | `GET /saml2Metadata` | Get the SAML IdP metadata document |
| `destination-get-trust-certificate` | `GET /saml2Metadata/certificate` | Get the active X.509 trust certificate |
| `destination-generate-trust-certificate` | `POST /saml2Metadata/certificate` | Generate/renew the active X.509 trust certificate |
| `destination-get-passive-trust-certificate` | `GET /saml2Metadata/certificate/passive` | Get the passive X.509 trust certificate |
| `destination-generate-passive-trust-certificate` | `POST /saml2Metadata/certificate/passive` | Generate/renew the passive X.509 trust certificate |
| `destination-delete-passive-trust-certificate` | `DELETE /saml2Metadata/certificate/passive` | Delete the passive X.509 trust certificate |
| `destination-rotate-trust-certificates` | `POST /saml2Metadata/rotateCertificate` | Rotate active ↔ passive trust certificates |
| `destination-delete-ias-cache` | `DELETE /maintenance/v1/caches/ias` | Delete IAS caches for subaccount (base: `https://destination-configuration.cfapps.{region}`) |

## Commands
```bash
TOKEN=$(curl -s -X POST "<uaa.url>/oauth/token" -u '<id>:<secret>' -d 'grant_type=client_credentials' | jq -r .access_token)
BASE="https://destination-configuration.cfapps.eu10.hana.ondemand.com/destination-configuration/v1"

# SAML IdP metadata
curl -X GET "$BASE/saml2Metadata" -H "Authorization: Bearer $TOKEN"

# Active trust certificate
curl -X GET  "$BASE/saml2Metadata/certificate" -H "Authorization: Bearer $TOKEN"
curl -X POST "$BASE/saml2Metadata/certificate" -H "Authorization: Bearer $TOKEN"    # generate/renew

# Passive trust certificate
curl -X GET    "$BASE/saml2Metadata/certificate/passive" -H "Authorization: Bearer $TOKEN"
curl -X POST   "$BASE/saml2Metadata/certificate/passive" -H "Authorization: Bearer $TOKEN"    # generate/renew
curl -X DELETE "$BASE/saml2Metadata/certificate/passive" -H "Authorization: Bearer $TOKEN"    # delete

# Rotate active <-> passive
curl -X POST "$BASE/saml2Metadata/rotateCertificate" -H "Authorization: Bearer $TOKEN"
```

## Common workflow — zero-downtime certificate rotation
1. `POST /saml2Metadata/certificate/passive` — generate a new passive certificate.
2. Register the passive certificate with your identity provider (so it trusts both).
3. `POST /saml2Metadata/rotateCertificate` — promote passive to active.
4. `DELETE /saml2Metadata/certificate/passive` — remove the now-retired certificate once the IdP no longer needs it.

## Notes & gotchas
- The **active** certificate signs SAML assertions today; the **passive** one is staged so an IdP can trust it *before* you rotate — this enables rotation without downtime.
- On a subaccount that has never had a trust keypair, `GET /saml2Metadata/certificate` returns **404** (`Keypair for subaccount … does not exist`); the first `POST /saml2Metadata/certificate` **establishes** it (returns `201` with the PEM). This trust certificate is what the Destination service uses to sign forwarded user assertions — establishing it is a prerequisite for **on-premise principal propagation** (see [[destination-subaccount-config]] and [[cloud-connector-administration]]).
- `rotateCertificate` swaps active and passive; make sure the IdP already trusts the passive cert first.
- **Destructive:** `destination-delete-passive-trust-certificate` and `destination-rotate-trust-certificates` change live trust config — confirm before running. Run every call via the Bash tool.
- All endpoints are **v1** and operate on the subaccount level; none take request parameters.
