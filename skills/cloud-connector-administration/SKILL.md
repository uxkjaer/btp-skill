---
name: cloud-connector-administration
description: Use when configuring an SAP Cloud Connector — initial setup (password, HA role), managing subaccounts, trust (IdPs/apps), system mappings, RFC access control, connector properties, authentication (basic/LDAP), proxy settings, log/trace configuration, high availability, backup, domain mappings, or service channels. For certificate management (principal propagation, system cert, truststore) see [[cloud-connector-certificates]].
---

# Cloud Connector Administration

## Overview
Configure an on-premises **SAP Cloud Connector** via its REST API under `https://{host}:{port}/api/v1/configuration/...`. For read-only health/status checks see [[cloud-connector-monitoring]]; for certificate management see [[cloud-connector-certificates]].

## Prerequisites
- Network access to the Cloud Connector admin endpoint, default `https://{host}:8443`.
- Cloud Connector **administrator** credentials (basic auth `username:password`).
- Default cert is self-signed — use `curl -k`. **All write operations require a CSRF token:** fetch via `HEAD /api/v1/connector/version` with `-H "x-csrf-token: Fetch"` and pass the returned header value on each write.

## Operations
### Initial setup (first-time only)
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-change-password` | `PUT /connector/authentication/basic` | Change admin password — required before anything else on a fresh install |
| `cc-set-ha-role` | `POST /connector/haRole` | Set HA role — body is JSON string `"master"` or `"shadow"` |

### Subaccount management
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-list-subaccounts` | `GET /subaccounts` | List all configured subaccounts |
| `cc-create-subaccount` | `POST /subaccounts` | Create and connect a new subaccount |
| `cc-get-subaccount` | `GET /subaccounts/{regionHost}/{subaccount}` | Get one subaccount's config |
| `cc-update-subaccount` | `PUT /subaccounts/{regionHost}/{subaccount}` | Update locationID/displayName/description |
| `cc-delete-subaccount` | `DELETE /subaccounts/{regionHost}/{subaccount}` | Delete a subaccount config |
| `cc-connect-subaccount` | `PUT /subaccounts/{regionHost}/{subaccount}/state` | Connect or disconnect a subaccount |
| `cc-renew-certificate` | `POST /subaccounts/{regionHost}/{subaccount}/validity` | Renew the subaccount certificate |

### Trust management
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-sync-trust` | `POST /subaccounts/{rh}/{sa}/trust` | Synchronize the trust list |
| `cc-get-trust-idps` | `GET /subaccounts/{rh}/{sa}/trust/idps` | List trusted Identity Providers |
| `cc-get-trust-apps` | `GET /subaccounts/{rh}/{sa}/trust/apps` | List trusted applications |
| `cc-enable-trust` | `PUT /subaccounts/{rh}/{sa}/trust/{type}/{id}` | Enable/disable trust for an IdP or app |
| `cc-get-trust-properties` | `GET /subaccounts/{rh}/{sa}/trust/{type}/{id}` | Get properties of one trusted IdP/app |

### System mappings
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-list-system-mappings` | `GET /subaccounts/{rh}/{sa}/systemMappings` | List all system mappings |
| `cc-get-system-mapping` | `GET /subaccounts/{rh}/{sa}/systemMappings/{vhost}:{vport}` | Get one mapping |
| `cc-create-system-mapping` | `POST /subaccounts/{rh}/{sa}/systemMappings` | Create a mapping |
| `cc-update-system-mapping` | `PUT /subaccounts/{rh}/{sa}/systemMappings/{vhost}:{vport}` | Update a mapping |
| `cc-delete-system-mapping` | `DELETE /subaccounts/{rh}/{sa}/systemMappings/{vhost}:{vport}` | Delete one mapping |
| `cc-delete-all-system-mappings` | `DELETE /subaccounts/{rh}/{sa}/systemMappings` | Delete all mappings |

### Access control (RFC mappings)
All paths hang off `.../systemMappings/{vhost}:{vport}/`.
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-list-allowed-clients` | `GET .../allowedClients` | List allowed RFC clients |
| `cc-create-allowed-clients` | `POST .../allowedClients` | Set the allowed-clients list (replaces) |
| `cc-extend-allowed-clients` | `PATCH .../allowedClients` | Add to the allowed-clients list |
| `cc-delete-all-allowed-clients` | `DELETE .../allowedClients` | Delete all allowed clients |
| `cc-remove-allowed-client` | `DELETE .../allowedClients/{client}` | Remove one allowed client |
| `cc-list-blocked-users` | `GET .../blockedClientUsers` | List blocked client/user pairs |
| `cc-create-blocked-users` | `POST .../blockedClientUsers` | Set the blocked-users list (replaces) |
| `cc-extend-blocked-users` | `PATCH .../blockedClientUsers` | Add to the blocked-users list |
| `cc-delete-all-blocked-users` | `DELETE .../blockedClientUsers` | Delete all blocked users |
| `cc-remove-blocked-user` | `DELETE .../blockedClientUsers/{client}:{user}` | Remove one blocked client/user pair |

### Accessible resources (HTTP/HTTPS mappings)
For HTTP/HTTPS system mappings you must expose one or more URL paths ("resources") before the backend is reachable. All paths hang off `.../systemMappings/{vhost}:{vport}/resources`; a resource is identified by its URL path in the `id` field (e.g. `/`).
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-list-resources` | `GET .../resources` | List accessible resources for a mapping |
| `cc-create-resource` | `POST .../resources` | Add an accessible resource (URL path) |
| `cc-get-resource` | `GET .../resources/{id}` | Get one resource (`id` = URL-encoded path) |
| `cc-update-resource` | `PUT .../resources/{id}` | Update a resource |
| `cc-delete-resource` | `DELETE .../resources/{id}` | Delete a resource |

- Body: `{"id":"/","enabled":true,"exactMatchOnly":false,"description":"...","websocketUpgradeAllowed":false}`.
- **`exactMatchOnly:false`** = the path **and all sub-paths** are accessible; **`true`** = only the exact path. To allow everything under a backend, add resource `id` `/` with `exactMatchOnly:false`.

### Connector properties
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-get-connector-properties` | `GET /connector` | Get HA role + description |
| `cc-update-connector-properties` | `PUT /connector` | Set description |
| `cc-get-version` | `GET /api/v1/connector/version` | Get version — root path, **not** under `/configuration` (also: HEAD here to fetch CSRF token) |
| `cc-get-cipher-suites` | `GET /availableCipherSuites` | List available TLS cipher suites |

### Authentication settings
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-get-auth-settings` | `GET /connector/authentication` | Get current auth type (`basic` or `ldap`) |
| `cc-change-basic-password` | `PUT /connector/authentication/basic` | Change admin password `{oldPassword, newPassword}` |
| `cc-change-basic-user` | `PUT /connector/authentication/basic` | Change admin username `{password, user}` |
| `cc-set-ldap-auth` | `PUT /connector/authentication/ldap` | Enable/configure LDAP authentication |

### Proxy settings
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-get-proxy-settings` | `GET /connector/proxy` | Get proxy settings |
| `cc-set-proxy-settings` | `PUT /connector/proxy` | Set proxy settings |
| `cc-delete-proxy-settings` | `DELETE /connector/proxy` | Remove proxy settings |

### Log configuration
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-get-log-configuration` | `GET /connector/logAndTrace` | Get log/trace levels (cross-account) |
| `cc-set-log-configuration` | `PATCH /connector/logAndTrace` | Set log/trace levels — send only changed fields |
| `cc-get-subaccount-log-config` | `GET /connector/logAndTrace/subaccounts/{rh}/{sa}` | Get subaccount-specific trace settings |
| `cc-set-subaccount-log-config` | `PATCH /connector/logAndTrace/subaccounts/{rh}/{sa}` | Set subaccount-specific trace settings |

### High availability settings
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-get-ha-role` | `GET /connector/haRole` | Get HA role (returns plain string `master` or `shadow`) |
| `cc-set-ha-role` | `POST /connector/haRole` | Set HA role — body is JSON string `"master"` or `"shadow"` |

### Backup
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-create-backup` | `POST /backup` | Create encrypted config backup — returns ZIP |
| `cc-restore-backup` | `PUT /backup` | Restore from backup (multipart); triggers CC restart |

### Domain mappings
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-list-domain-mappings` | `GET /subaccounts/{rh}/{sa}/domainMappings` | List domain mappings |
| `cc-create-domain-mapping` | `POST /subaccounts/{rh}/{sa}/domainMappings` | Create a domain mapping |
| `cc-delete-domain-mapping` | `DELETE /subaccounts/{rh}/{sa}/domainMappings/{internalDomain}` | Delete a domain mapping |

### Service channels
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-list-service-channels` | `GET /subaccounts/{rh}/{sa}/channels/{type}` | List service channels of a given type |
| `cc-create-service-channel` | `POST /subaccounts/{rh}/{sa}/channels/{type}` | Create a service channel |
| `cc-get-service-channel` | `GET /subaccounts/{rh}/{sa}/channels/{type}/{id}` | Get a service channel |
| `cc-update-service-channel` | `PUT /subaccounts/{rh}/{sa}/channels/{type}/{id}` | Update a service channel |
| `cc-delete-service-channel` | `DELETE /subaccounts/{rh}/{sa}/channels/{type}/{id}` | Delete a service channel |

All endpoints are relative to `https://{host}:{port}/api/v1/configuration`.

## Common workflows
```bash
CC="https://scc.company.com:8443/api/v1/configuration"
U='-u admin:secret -k'

# Fetch CSRF token (HEAD on /api/v1/connector/version, not the target endpoint)
TOKEN=$(curl -sk $U -X HEAD -H "x-csrf-token: Fetch" \
  "https://scc.company.com:8443/api/v1/connector/version" \
  -D - | grep -i x-csrf-token | awk '{print $2}' | tr -d '\r')

# First-time setup: change password, set HA role
curl -sk -u 'Administrator:manage' -X PUT -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" \
  "$CC/connector/authentication/basic" -d '{"oldPassword":"manage","newPassword":"YourPass"}'
curl $U -X POST -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" \
  "$CC/connector/haRole" -d '"master"'

# Onboard a subaccount, create a system mapping
curl $U -X POST -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" "$CC/subaccounts" \
  -d '{"regionHost":"eu10.hana.ondemand.com","subaccount":"sub-tech-id","cloudUser":"me@corp.com","cloudPassword":"***"}'
curl $U -X POST -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" \
  "$CC/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings" \
  -d '{"virtualHost":"myvhost","virtualPort":"443","localHost":"backend.corp","localPort":"8000","protocol":"HTTPS","backendType":"abapSys","authenticationMode":"NONE"}'
```

## Notes & gotchas
- **CSRF token**: always fetch via `HEAD /api/v1/connector/version` — not from the target endpoint. One token per session; re-fetch on 403.
- **Fresh install**: all calls blocked until `cc-change-password` + `cc-set-ha-role` (`"master"`) are run.
- **HA role body**: JSON string literal `"master"` — use `-d '"master"'` (quoted inside the body).
- **Log config**: uses PATCH (not PUT); send only the fields to change.
- **Access control**: POST replaces the list; PATCH extends it. Body is a bare JSON array.
- **HTTP/HTTPS mappings need resources**: a system mapping alone does not expose anything — you must add at least one accessible resource (see *Accessible resources*). `exactMatchOnly:false` on `/` exposes the whole backend.
- **Principal propagation**: set the system mapping `authenticationMode` to `X509_GENERAL` (all users) or `X509_RESTRICTED`; the cloud-side destination then uses `Authentication=PrincipalPropagation` (see [[destination-subaccount-config]]).
- **Destructive ops**: `cc-delete-all-*`, `cc-connect-subaccount` with `connected:false` — confirm before running.
- Only the **master** node accepts writes — check with `cc-master-role-check` in [[cloud-connector-monitoring]] first.

See `references/REFERENCE.md` for full parameter schemas and examples.
