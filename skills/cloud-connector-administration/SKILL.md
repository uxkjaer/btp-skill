---
name: cloud-connector-administration
description: Use when configuring an SAP Cloud Connector — adding/updating/deleting subaccounts, connecting/disconnecting them, renewing subaccount certificates, managing trust (IdPs/apps), creating/editing/deleting system mappings and their RFC access-control lists (allowed clients, blocked users), managing connector-level properties and proxy settings, configuring log/trace levels, high availability (HA) settings, domain mappings, and service channels.
---

# Cloud Connector Administration

## Overview
Configure an on-premises **SAP Cloud Connector** via its administration REST API under `https://{host}:{port}/api/v1/configuration/...`. Covers subaccount management (create/connect/renew), trust management (IdPs, apps, sync), system mappings (the virtual→on-premises host/port routes), RFC access control (allowed clients, blocked client/user pairs), connector-level properties (description, locationID), proxy settings, log/trace configuration, high availability (HA) settings, domain mappings, and service channels. For read-only health/status/usage checks see [[cloud-connector-monitoring]].

## Prerequisites
- Network access to the Cloud Connector admin endpoint, default `https://{host}:8443`.
- Cloud Connector **administrator** credentials (basic auth `username:password`).
- The Cloud Connector uses a self-signed cert by default, so `curl -k` is used to skip TLS verification.

GET calls: `curl -k -X GET -H "Accept: application/json" -u '<user>:<pass>' "https://{host}:{port}<endpoint>"`.
Write calls (POST/PUT/PATCH) add `-H "Content-Type: application/json" -d '<json body>'`.

## Operations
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
All paths hang off a system mapping: `.../systemMappings/{vhost}:{vport}/`.
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-list-allowed-clients` | `GET .../allowedClients` | List allowed RFC clients |
| `cc-create-allowed-clients` | `POST .../allowedClients` | Set the allowed-clients list |
| `cc-extend-allowed-clients` | `PATCH .../allowedClients` | Add to the allowed-clients list |
| `cc-delete-all-allowed-clients` | `DELETE .../allowedClients` | Delete all allowed clients |
| `cc-remove-allowed-client` | `DELETE .../allowedClients/{client}` | Remove one allowed client |
| `cc-list-blocked-users` | `GET .../blockedClientUsers` | List blocked client/user pairs |
| `cc-create-blocked-users` | `POST .../blockedClientUsers` | Set the blocked-users list |
| `cc-extend-blocked-users` | `PATCH .../blockedClientUsers` | Add to the blocked-users list |
| `cc-delete-all-blocked-users` | `DELETE .../blockedClientUsers` | Delete all blocked users |
| `cc-remove-blocked-user` | `DELETE .../blockedClientUsers/{client}:{user}` | Remove one blocked client/user pair |

### Connector properties
| Operation | Method | Endpoint | Purpose |
|---|---|---|---|
| `cc-get-connector-properties` | `GET` | `/connector` | Get Cloud Connector common properties |
| `cc-update-connector-properties` | `PUT` | `/connector` | Update common properties |

### Proxy settings
| Operation | Method | Endpoint | Purpose |
|---|---|---|---|
| `cc-get-proxy-settings` | `GET` | `/connector/proxy` | Get proxy settings |
| `cc-set-proxy-settings` | `PUT` | `/connector/proxy` | Set proxy settings |
| `cc-delete-proxy-settings` | `DELETE` | `/connector/proxy` | Remove proxy settings |

### Log configuration
| Operation | Method | Endpoint | Purpose |
|---|---|---|---|
| `cc-get-log-configuration` | `GET` | `/connector/logConfiguration` | Get log and trace levels |
| `cc-set-log-configuration` | `PUT` | `/connector/logConfiguration` | Set log and trace levels |

### High availability settings
| Operation | Method | Endpoint | Purpose |
|---|---|---|---|
| `cc-get-ha-settings` | `GET` | `/connector/ha` | Get high availability settings |
| `cc-set-ha-settings` | `PUT` | `/connector/ha` | Set high availability settings |

### Domain mappings
| Operation | Method | Endpoint | Purpose |
|---|---|---|---|
| `cc-list-domain-mappings` | `GET` | `/subaccounts/{rh}/{sa}/domainMappings` | List domain mappings |
| `cc-create-domain-mapping` | `POST` | `/subaccounts/{rh}/{sa}/domainMappings` | Create a domain mapping |
| `cc-delete-domain-mapping` | `DELETE` | `/subaccounts/{rh}/{sa}/domainMappings/{internalDomain}` | Delete a domain mapping |

### Service channels
| Operation | Method | Endpoint | Purpose |
|---|---|---|---|
| `cc-list-service-channels` | `GET` | `/subaccounts/{rh}/{sa}/channels/{type}` | List service channels of a given type |
| `cc-create-service-channel` | `POST` | `/subaccounts/{rh}/{sa}/channels/{type}` | Create a service channel |
| `cc-get-service-channel` | `GET` | `/subaccounts/{rh}/{sa}/channels/{type}/{id}` | Get a service channel |
| `cc-update-service-channel` | `PUT` | `/subaccounts/{rh}/{sa}/channels/{type}/{id}` | Update a service channel |
| `cc-delete-service-channel` | `DELETE` | `/subaccounts/{rh}/{sa}/channels/{type}/{id}` | Delete a service channel |

All endpoints are relative to the base `https://{host}:{port}/api/v1/configuration`.

## Connection parameters (all operations)
| Param | Required | Description |
|---|---|---|
| `host` | yes | Cloud Connector host (e.g. `localhost`, `scc.company.com`). |
| `port` | no (default `8443`) | Cloud Connector port. |
| `username` | yes | Cloud Connector administrator username. |
| `password` | yes | Cloud Connector administrator password. |

Path segments used across operations: `regionHost` (e.g. `eu10.hana.ondemand.com`), `subaccount` (technical name), and for mappings `virtualHost:virtualPort`. See `references/REFERENCE.md` for every operation's full body/parameter schema.

## Common workflows
```bash
CC="https://scc.company.com:8443/api/v1/configuration"
U='-u admin:secret -k'

# Onboard a subaccount, then wire up a backend system mapping
curl $U -X POST -H "Content-Type: application/json" "$CC/subaccounts" \
  -d '{"regionHost":"eu10.hana.ondemand.com","subaccount":"sub-tech-id","cloudUser":"me@corp.com","cloudPassword":"***"}'

curl $U -X POST -H "Content-Type: application/json" \
  "$CC/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings" \
  -d '{"virtualHost":"myvhost","virtualPort":"443","localHost":"backend.corp","localPort":"8000","protocol":"HTTPS","backendType":"abapSys","authenticationMode":"NONE"}'

# Lock down an RFC mapping's allowed clients
curl $U -X POST -H "Content-Type: application/json" \
  "$CC/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myrfc:3300/allowedClients" \
  -d '["001","100"]'

# Disconnect a subaccount without deleting it
curl $U -X PUT -H "Content-Type: application/json" \
  "$CC/subaccounts/eu10.hana.ondemand.com/sub-tech-id/state" -d '{"connected":false}'
```

## Notes & gotchas
- **Destructive operations** (all `delete-*`/`remove-*`, plus `cc-connect-subaccount` with `connected:false` and `cc-delete-all-*`) change live connectivity or config — **confirm before running**. `cc-delete-all-system-mappings`, `cc-delete-all-allowed-clients`, and `cc-delete-all-blocked-users` wipe entire lists in one call.
- `-k` skips TLS verification (self-signed default cert); drop it if the CC presents a trusted cert.
- System mappings are addressed by `virtualHost:virtualPort` in the path (colon-separated); blocked users by `client:user`.
- `hostInHeader` applies to `HTTP`/`HTTPS` only; `sncPartnerName` to `RFCS` only; `allowedClients`/`blacklistedUsers` to `RFC` only.
- Access-control POST replaces the list; PATCH extends it. Both send a bare JSON array as the body (`["001"]` for clients, `[{"client":"001","user":"BOB"}]` for blocked users).
- Only the **master** node accepts configuration changes in an HA setup — check with `cc-master-role-check` in [[cloud-connector-monitoring]] first.
- Run every call via the Bash tool.

See `references/REFERENCE.md` for complete parameters, body schemas, and payload examples.
