---
name: destination-lookup
description: Use when finding or consuming an SAP BTP destination at runtime (by name, or at a specific level), or when obtaining the OAuth bearer token needed for any Destination service REST call.
---

# Destination Lookup

## Overview
Runtime read access to the SAP BTP **Destination service** via its REST API: find/consume a destination configuration (optionally at a specific level), and obtain the OAuth token that every Destination REST call requires. This is the auth foundation for the other `destination-*` skills.

## Prerequisites
- Logged in to Cloud Foundry and targeting the space with the Destination service instance — see [[cf-cli-foundation]].
- An OAuth bearer token — obtain it with the `destination-get-oauth-token` procedure below.
- Your region domain, e.g. `eu10.hana.ondemand.com` (substitute for `{region}` in every URL).

## Operations
| Operation | Endpoint | Purpose |
|---|---|---|
| `destination-find` | `GET /destination-configuration/v1/destinations/{name}` | Find a destination by name (instance level first, then subaccount) |
| `destination-consume` | `GET /destination-configuration/v2/destinations/{name}` | Consume a destination at the default instance level |
| `destination-consume-with-level` | `GET /destination-configuration/v2/destinations/{name}@{level}` | Consume at a specific level |
| `destination-get-oauth-token` | *(procedure — see below)* | Get an OAuth bearer token for Destination REST calls |

Levels for `consume-with-level`: `provider_subaccount`, `provider_instance`, `subaccount`, `instance`.

## Getting an OAuth token (destination-get-oauth-token)
The MCP server automated this; as a skill, run the equivalent `cf` steps:
```bash
# 1. Ensure a destination service instance + key exist (create if missing)
cf services
cf create-service destination lite destination-service --wait     # if none exists
cf create-service-key destination-service destination-key --wait   # if no key exists
# 2. Read the key to get uaa.url, uaa.clientid, uaa.clientsecret
cf service-key destination-service destination-key
# 3. Exchange client credentials for a token
curl -s -X POST "<uaa.url>/oauth/token" \
  -u '<clientid>:<clientsecret>' \
  -d 'grant_type=client_credentials' | jq -r .access_token
```
Use the result as `Authorization: Bearer <token>` on all Destination REST calls.

## Common workflows
```bash
TOKEN=$(curl -s -X POST "<uaa.url>/oauth/token" -u '<id>:<secret>' -d 'grant_type=client_credentials' | jq -r .access_token)
curl -X GET "https://destination-configuration.cfapps.eu10.hana.ondemand.com/destination-configuration/v1/destinations/my-dest" \
  -H "Authorization: Bearer $TOKEN"
```
To manage (CRUD) destinations rather than consume them, see [[destination-subaccount-config]] and [[destination-instance-config]]; for trust certificates see [[destination-trust]].

## Notes & gotchas
- `find` uses the **v1** API; `consume`/`consume-with-level` use **v2**.
- Query flags: `$skipCredentials=true`, `$skipTokenRetrieval=true`, `$includeMetadata=owner`.
- Auth-flow headers (`X-user-token`, `X-subject-token`, `X-refresh-token`, `X-client-assertion`, etc.) support the various destination auth types — see `references/REFERENCE.md`.
- These lookups are read-only and safe to run freely.

See `references/REFERENCE.md` for the full header/query catalog and examples.
