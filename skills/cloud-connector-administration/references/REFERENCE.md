# Cloud Connector Administration — Reference

Base URL: `https://{host}:{port}/api/v1/configuration`. Default `port` is `8443`. Every call uses basic auth and (for the default self-signed cert) `-k`:
- GET: `curl -k -X GET -H "Accept: application/json" -u '<user>:<pass>' "<base><endpoint>"`
- POST/PUT/PATCH: add `-H "Content-Type: application/json" -H "x-csrf-token: <token>" -d '<json>'`
- DELETE: like GET but `-X DELETE`.

**CSRF tokens:** All write operations (POST/PUT/PATCH) require a CSRF token. Fetch one by issuing a **HEAD** request to `/api/v1/connector/version` (not to the target endpoint) with `-H "x-csrf-token: Fetch"`:
```bash
TOKEN=$(curl -sk -u 'user:pass' -X HEAD -H "x-csrf-token: Fetch" \
  "https://{host}:8443/api/v1/connector/version" \
  -D - | grep -i x-csrf-token | awk '{print $2}' | tr -d '\r')
```
One token is valid for the session. Re-fetch after a 403 on a write.

**Connection params (every operation):** `host` (req), `port` (opt, default 8443), `username` (req), `password` (req).
**Common path params:** `regionHost` (e.g. `eu10.hana.ondemand.com`), `subaccount` (technical name), `virtualHost`/`virtualPort` (mapping identity).

---

## Initial setup

### cc-change-password
Changes the administrator password. **Must be the first call on a fresh install** — all other endpoints return `FORBIDDEN_REQUEST` until this is done. Body fields are `oldPassword` and `newPassword`.
```bash
TOKEN=$(curl -sk -u 'Administrator:manage' -X HEAD -H "x-csrf-token: Fetch" \
  "https://{host}:8443/api/v1/connector/version" \
  -D - | grep -i x-csrf-token | awk '{print $2}' | tr -d '\r')
curl -sk -u 'Administrator:manage' -X PUT \
  -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" \
  "https://{host}:8443/api/v1/configuration/connector/authentication/basic" \
  -d '{"oldPassword":"manage","newPassword":"YourNewPass"}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `oldPassword` | body | yes | Current password. |
| `newPassword` | body | yes | New password to set. |

### cc-set-ha-role
Sets the HA role. **Required immediately after `cc-change-password` on a fresh install.** Body is a JSON string literal `"master"` or `"shadow"` (quoted).
```bash
TOKEN=$(curl -sk -u 'Administrator:YourPass' -X HEAD -H "x-csrf-token: Fetch" \
  "https://{host}:8443/api/v1/connector/version" \
  -D - | grep -i x-csrf-token | awk '{print $2}' | tr -d '\r')
curl -sk -u 'Administrator:YourPass' -X POST \
  -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" \
  "https://{host}:8443/api/v1/configuration/connector/haRole" \
  -d '"master"'
```
| Param | Where | Required | Description |
|---|---|---|---|
| body | body | yes | JSON string: `"master"` or `"shadow"` (with quotes). |

---

## Subaccount management

### cc-list-subaccounts
Lists all configured subaccounts. No extra params.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts"
```

### cc-create-subaccount
Creates and connects a new subaccount.
```bash
curl -k -X POST -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts" \
  -d '{"regionHost":"eu10.hana.ondemand.com","subaccount":"sub-tech-id","cloudUser":"me@corp.com","cloudPassword":"***","locationID":"loc1","displayName":"My Sub","description":"prod sub"}'
```
| Param | Required | Description |
|---|---|---|
| `regionHost` | yes | Region host name (e.g. `eu10.hana.ondemand.com`). |
| `subaccount` | yes | Subaccount technical name. |
| `cloudUser` | yes | User for the specified subaccount and region. |
| `cloudPassword` | yes | Password for the cloud user. |
| `locationID` | no | Location identifier for Cloud Connector instance. |
| `displayName` | no | Display name of the subaccount. |
| `description` | no | Subaccount description. |

### cc-get-subaccount
Retrieves configuration for a specific subaccount.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `regionHost` | path | yes | Region host name. |
| `subaccount` | path | yes | Subaccount technical name. |

### cc-update-subaccount
Updates configuration for a specific subaccount. Send only the fields to change.
```bash
curl -k -X PUT -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id" \
  -d '{"locationID":"loc2","displayName":"Renamed","description":"updated"}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `regionHost` | path | yes | Region host name. |
| `subaccount` | path | yes | Subaccount technical name. |
| `locationID` | body | no | Location identifier. |
| `displayName` | body | no | Display name. |
| `description` | body | no | Description. |

### cc-delete-subaccount
**Destructive.** Deletes a subaccount configuration.
```bash
curl -k -X DELETE -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `regionHost` | path | yes | Region host name. |
| `subaccount` | path | yes | Subaccount technical name. |

### cc-connect-subaccount
Connects or disconnects a subaccount (disconnecting is disruptive — **confirm**).
```bash
curl -k -X PUT -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/state" \
  -d '{"connected":true}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `regionHost` | path | yes | Region host name. |
| `subaccount` | path | yes | Subaccount technical name. |
| `connected` | body | yes | Whether subaccount should be connected (`true`) or disconnected (`false`). |

### cc-renew-certificate
Renews the subaccount certificate.
```bash
curl -k -X POST -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/validity" \
  -d '{"user":"me@corp.com","password":"***"}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `regionHost` | path | yes | Region host name. |
| `subaccount` | path | yes | Subaccount technical name. |
| `user` | body | yes | Cloud user for the region and subaccount. |
| `password` | body | yes | Password for the cloud user. |

---

## Trust management

### cc-sync-trust
Synchronizes the trust list for a subaccount.
```bash
curl -k -X POST -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/trust"
```
Path params: `regionHost`, `subaccount` (both required).

### cc-get-trust-idps
Retrieves the list of trusted Identity Providers.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/trust/idps"
```
Path params: `regionHost`, `subaccount`.

### cc-get-trust-apps
Retrieves the list of trusted applications.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/trust/apps"
```
Path params: `regionHost`, `subaccount`.

### cc-enable-trust
Enables or disables trust for a specific IDP or application.
```bash
curl -k -X PUT -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/trust/idps/idp-id-123" \
  -d '{"enabled":true}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `regionHost` | path | yes | Region host name. |
| `subaccount` | path | yes | Subaccount technical name. |
| `type` | path | yes | Trust type: `apps` or `idps`. |
| `id` | path | yes | Trust ID. |
| `enabled` | body | yes | Whether trust should be enabled (`true`) or disabled (`false`). |

### cc-get-trust-properties
Retrieves properties of a specific trusted IDP or application.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/trust/apps/app-id-123"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `regionHost` | path | yes | Region host name. |
| `subaccount` | path | yes | Subaccount technical name. |
| `type` | path | yes | Trust type: `apps` or `idps`. |
| `id` | path | yes | Trust ID. |

---

## System mappings

### cc-list-system-mappings
Retrieves all system mappings for a subaccount.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings"
```
Path params: `regionHost`, `subaccount`.

### cc-get-system-mapping
Retrieves a specific system mapping (addressed by `virtualHost:virtualPort`).
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myvhost:443"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `regionHost` | path | yes | Region host name. |
| `subaccount` | path | yes | Subaccount technical name. |
| `virtualHost` | path | yes | Virtual host used on cloud side. |
| `virtualPort` | path | yes | Virtual port used on cloud side. |

### cc-create-system-mapping
Creates a new system mapping.
```bash
curl -k -X POST -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings" \
  -d '{"virtualHost":"myvhost","virtualPort":"443","localHost":"backend.corp","localPort":"8000","protocol":"HTTPS","backendType":"abapSys","authenticationMode":"NONE","hostInHeader":"virtual","description":"prod ABAP"}'
```
| Param | Required | Description |
|---|---|---|
| `regionHost` | yes (path) | Region host name. |
| `subaccount` | yes (path) | Subaccount technical name. |
| `virtualHost` | yes | Virtual host used on cloud side. |
| `virtualPort` | yes | Virtual port used on cloud side. |
| `localHost` | yes | Host on the on-premises side. |
| `localPort` | yes | Port on the on-premises side. |
| `protocol` | yes | One of `HTTP`, `HTTPS`, `RFC`, `RFCS`, `LDAP`, `LDAPS`, `TCP`, `TCPS`. |
| `backendType` | yes | One of `abapSys`, `netweaverCE`, `netweaverGW`, `applServerJava`, `BC`, `PI`, `hana`, `otherSAPsys`, `nonSAPsys`. |
| `authenticationMode` | yes | One of `NONE`, `NONE_RESTRICTED`, `X509_GENERAL`, `X509_RESTRICTED`, `KERBEROS`. |
| `hostInHeader` | no | Policy for setting the host in the response header — `internal` or `virtual` (**HTTP/HTTPS only**). |
| `description` | no | Description for the system mapping. |
| `sncPartnerName` | no | SNC name of ABAP Server (**RFCS only**). |
| `sapRouter` | no | SAP router route. |
| `allowedClients` | no | Array of allowed SAP client strings (**RFC only**). |
| `blacklistedUsers` | no | Array of `{client, user}` objects (**RFC only**). |

### cc-update-system-mapping
Updates an existing system mapping (same body shape as create; the mapping is identified by `virtualHost:virtualPort` in the path).
```bash
curl -k -X PUT -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myvhost:443" \
  -d '{"virtualHost":"myvhost","virtualPort":"443","localHost":"backend2.corp","localPort":"8000","protocol":"HTTPS","backendType":"abapSys","authenticationMode":"NONE"}'
```
Params: same as `cc-create-system-mapping` (`virtualHost`/`virtualPort` also appear in the path).

### cc-delete-system-mapping
**Destructive.** Deletes a specific system mapping.
```bash
curl -k -X DELETE -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myvhost:443"
```
Path params: `regionHost`, `subaccount`, `virtualHost`, `virtualPort`.

### cc-delete-all-system-mappings
**Destructive.** Deletes all system mappings for a subaccount in one call.
```bash
curl -k -X DELETE -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings"
```
Path params: `regionHost`, `subaccount`.

---

## Access control (RFC mappings)

All endpoints are under a specific system mapping:
`.../subaccounts/{regionHost}/{subaccount}/systemMappings/{virtualHost}:{virtualPort}/`.
Path params for every operation below: `regionHost`, `subaccount`, `virtualHost`, `virtualPort`.

### cc-list-allowed-clients
Retrieves list of allowed clients for an RFC system mapping.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myrfc:3300/allowedClients"
```

### cc-create-allowed-clients
Creates (replaces) the list of allowed clients. Body is a bare JSON array of client strings.
```bash
curl -k -X POST -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myrfc:3300/allowedClients" \
  -d '["001","100"]'
```
| Param | Required | Description |
|---|---|---|
| `clients` | yes | Array of client strings (sent as the request body). |

### cc-extend-allowed-clients
Extends (adds to) the list of allowed clients. Same body as create, sent via PATCH.
```bash
curl -k -X PATCH -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myrfc:3300/allowedClients" \
  -d '["200"]'
```
| Param | Required | Description |
|---|---|---|
| `clients` | yes | Array of client strings to add. |

### cc-delete-all-allowed-clients
**Destructive.** Deletes all allowed clients for the RFC system mapping.
```bash
curl -k -X DELETE -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myrfc:3300/allowedClients"
```

### cc-remove-allowed-client
**Destructive.** Removes a specific client from the allowed clients list.
```bash
curl -k -X DELETE -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myrfc:3300/allowedClients/001"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `client` | path | yes | Client to remove. |

### cc-list-blocked-users
Retrieves list of blocked client/user pairs for an RFC system mapping.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myrfc:3300/blockedClientUsers"
```

### cc-create-blocked-users
Creates (replaces) the list of blocked client/user pairs. Body is a bare JSON array of `{client, user}` objects.
```bash
curl -k -X POST -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myrfc:3300/blockedClientUsers" \
  -d '[{"client":"001","user":"BOB"}]'
```
| Param | Required | Description |
|---|---|---|
| `blockedUsers` | yes | Array of `{client, user}` objects (sent as body). `client` = ABAP client, `user` = ABAP user. |

### cc-extend-blocked-users
Extends (adds to) the list of blocked client/user pairs. Same body as create, sent via PATCH.
```bash
curl -k -X PATCH -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myrfc:3300/blockedClientUsers" \
  -d '[{"client":"100","user":"ALICE"}]'
```
| Param | Required | Description |
|---|---|---|
| `blockedUsers` | yes | Array of `{client, user}` objects to add. |

### cc-delete-all-blocked-users
**Destructive.** Deletes all blocked client/user pairs for the RFC system mapping.
```bash
curl -k -X DELETE -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myrfc:3300/blockedClientUsers"
```

### cc-remove-blocked-user
**Destructive.** Removes a specific client/user pair from the blocked list (addressed as `client:user`).
```bash
curl -k -X DELETE -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myrfc:3300/blockedClientUsers/001:BOB"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `client` | path | yes | Client to remove. |
| `user` | path | yes | User to remove. |

---

## Accessible resources (HTTP/HTTPS mappings)

For HTTP/HTTPS system mappings, the backend is only reachable on the URL paths ("resources") you expose. All endpoints are under a specific system mapping:
`.../subaccounts/{regionHost}/{subaccount}/systemMappings/{virtualHost}:{virtualPort}/resources`.
Path params for every operation below: `regionHost`, `subaccount`, `virtualHost`, `virtualPort`. A single resource is addressed by its **URL-encoded path** as `{id}`.

Resource object fields:
| Field | Required | Description |
|---|---|---|
| `id` | yes | URL path of the resource (e.g. `/`, `/sap/opu/odata`). |
| `enabled` | no | Whether the resource is active (default `true`). |
| `exactMatchOnly` | no | `false` = path **and all sub-paths** accessible; `true` = exact path only. Default `false`. |
| `description` | no | Human-readable description. |
| `websocketUpgradeAllowed` | no | Allow WebSocket upgrade on this path (bool). |

### cc-list-resources
Lists accessible resources for an HTTP/HTTPS system mapping.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myvhost:44300/resources"
```

### cc-create-resource
Adds an accessible resource. To allow the whole backend, use `id` `/` with `exactMatchOnly:false`.
```bash
curl -k -X POST -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myvhost:44300/resources" \
  -d '{"id":"/","enabled":true,"exactMatchOnly":false,"description":"root and all sub-paths"}'
```

### cc-get-resource
Gets one resource by its URL-encoded path.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myvhost:44300/resources/%2F"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `id` | path | yes | URL-encoded resource path (e.g. `%2F` for `/`). |

### cc-update-resource
Updates a resource (same body shape as create; identified by URL-encoded path).
```bash
curl -k -X PUT -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myvhost:44300/resources/%2F" \
  -d '{"id":"/","enabled":true,"exactMatchOnly":false,"description":"updated"}'
```

### cc-delete-resource
**Destructive.** Deletes a resource by its URL-encoded path.
```bash
curl -k -X DELETE -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/systemMappings/myvhost:44300/resources/%2F"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `id` | path | yes | URL-encoded resource path to delete. |

---

## Connector properties

### cc-get-connector-properties
Retrieves Cloud Connector common properties. No extra params.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector"
```
Response: `{ha, description}` — `ha` is `"master"` or `"shadow"`.

### cc-update-connector-properties
Sets the Cloud Connector description. Send only `description`.
```bash
curl -k -X PUT -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector" \
  -d '{"description":"Production CC"}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `description` | body | yes | Human-readable description; empty string removes it. |

### cc-get-version
Returns the Cloud Connector version string. Also the endpoint used to **fetch CSRF tokens** (use HEAD with `x-csrf-token: Fetch`).
```bash
# Get version
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/connector/version"
# Fetch CSRF token
TOKEN=$(curl -sk -u admin:secret -X HEAD -H "x-csrf-token: Fetch" \
  "https://{host}:8443/api/v1/connector/version" \
  -D - | grep -i x-csrf-token | awk '{print $2}' | tr -d '\r')
```

### cc-get-cipher-suites
Lists available TLS cipher suite names.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/availableCipherSuites"
```

---

## Authentication settings

### cc-get-auth-settings
Returns current authentication type (`basic` or `ldap`) and, if LDAP, its configuration.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/authentication"
```

### cc-change-basic-password
Changes the administrator password. Body uses `oldPassword`/`newPassword`. On a fresh install, `oldPassword` is `manage`.
```bash
TOKEN=$(curl -sk -u 'Administrator:manage' -X HEAD -H "x-csrf-token: Fetch" \
  "https://{host}:8443/api/v1/connector/version" -D - \
  | grep -i x-csrf-token | awk '{print $2}' | tr -d '\r')
curl -sk -u 'Administrator:manage' -X PUT \
  -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" \
  "https://{host}:8443/api/v1/configuration/connector/authentication/basic" \
  -d '{"oldPassword":"manage","newPassword":"YourNewPass"}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `oldPassword` | body | yes | Current password. |
| `newPassword` | body | yes | New password. |
Errors: `INVALID_REQUEST` (400) — passwords are the same, or current password is wrong.

### cc-change-basic-user
Changes the administrator username. Body uses `password` (current) and `user` (new username).
```bash
curl -sk -u 'Administrator:pass' -X PUT \
  -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" \
  "https://{host}:8443/api/v1/configuration/connector/authentication/basic" \
  -d '{"password":"pass","user":"NewAdmin"}'
```

---

## Proxy settings

### cc-get-proxy-settings
Retrieves the outbound proxy configuration. No extra params.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/proxy"
```
Response fields: `host`, `port`, `user`.

### cc-set-proxy-settings
Sets the outbound proxy configuration.
```bash
curl -k -X PUT -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/proxy" \
  -d '{"host":"proxy.corp.com","port":"8080","user":"proxyuser","password":"***"}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `host` | body | yes | Proxy server hostname or IP address. |
| `port` | body | yes | Proxy server port. |
| `user` | body | no | Username for proxy authentication. |
| `password` | body | no | Password for proxy authentication. |

### cc-delete-proxy-settings
**Destructive.** Removes the outbound proxy configuration entirely.
```bash
curl -k -X DELETE -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/proxy"
```

---

## Log configuration

### cc-get-log-configuration
Gets cross-account log and trace settings.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/logAndTrace"
```
Response: `{sccLogLevel, otherLogLevel, tlsTrace, isTlsTraceActive, cpicTraceLevel, cleanup, rolloverThreshold, logAndTracePath}`

### cc-set-log-configuration
Changes cross-account log/trace settings via PATCH (send only the fields to change).
```bash
curl -k -X PATCH -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/logAndTrace" \
  -d '{"sccLogLevel":"DEBUG"}'
```
| Param | Description |
|---|---|
| `sccLogLevel` | Log level for SCC loggers: OFF, ERROR, WARN, INFO, DEBUG, TRACE, ALL |
| `otherLogLevel` | Log level for other loggers (change only if requested by SAP support) |
| `tlsTrace` | Enable TLS trace (bool; requires restart to activate) |
| `cpicTraceLevel` | CPIC trace level: 0=off, 1=general, 2=detailed, 3=verbose |
| `cleanup` | Days to retain log files (0 = keep forever) |
| `rolloverThreshold` | Max size of scc_core.trc files e.g. `"75 MB"` (20 files kept before oldest overwritten) |

### cc-get-subaccount-log-config
Gets subaccount-specific trace settings.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/logAndTrace/subaccounts/{regionHost}/{subaccount}"
```
Response: `{trafficTrace, payloadSncTrace}`

### cc-set-subaccount-log-config
Changes subaccount-specific trace settings via PATCH.
```bash
curl -k -X PATCH -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/logAndTrace/subaccounts/{regionHost}/{subaccount}" \
  -d '{"trafficTrace":true}'
```
| Param | Description |
|---|---|
| `trafficTrace` | Enable payload trace for this subaccount (bool) |
| `payloadSncTrace` | Enable SNC payload trace for Cloud ABAP communication (bool) |

---

## High availability settings

### cc-get-ha-role
Returns the current HA role as a plain string (`"master"` or `"shadow"`).
```bash
curl -k -X GET -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/haRole"
```

### cc-set-ha-role
Sets the HA role on a fresh install, or triggers role switchover (master → requests shadow to take over). Body is a JSON string literal `"master"` or `"shadow"`.
```bash
curl -k -X POST -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/haRole" \
  -d '"master"'
```
| Param | Where | Required | Description |
|---|---|---|---|
| body | body | yes | Plain JSON string: `"master"` or `"shadow"`. |
Errors: `INVALID_REQUEST` (400) — invalid role value. `ILLEGAL_STATE` (409) — role already set and no shadow connected.

---

## Backup

### cc-create-backup
Creates an encrypted configuration backup. Returns a ZIP archive (sensitive data encrypted with the supplied password).
```bash
curl -k -X POST -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/backup" \
  -d '{"password":"backupPassword"}' -o backup.zip
```
| Param | Where | Required | Description |
|---|---|---|---|
| `password` | body | yes | Password to encrypt sensitive data in the backup. Required for restore. |
Errors: `INVALID_REQUEST` (400) — no password. `FORBIDDEN` (403) — instance is shadow.

### cc-restore-backup
Restores from a backup file. **Triggers a Cloud Connector restart.**
```bash
curl -k -X PUT -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/backup" \
  -F 'password=backupPassword' -F backup=@backup.zip
```
| Param | Where | Required | Description |
|---|---|---|---|
| `backup` | multipart | yes | Backup ZIP file. |
| `password` | multipart | yes | Password used when creating the backup. |
Errors: `INVALID_REQUEST` (400), `FORBIDDEN` (403) — shadow instance, `INTERNAL_SERVER_ERROR` (500).

---

> Certificate management (CA cert for principal propagation, system cert, truststore, UI cert) has moved to the [[cloud-connector-certificates]] skill and its `references/REFERENCE.md`.


## Domain mappings

### cc-list-domain-mappings
Lists all domain mappings configured for a subaccount.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/domainMappings"
```
Path params: `regionHost`, `subaccount` (both required).

### cc-create-domain-mapping
Creates a new domain mapping for a subaccount.
```bash
curl -k -X POST -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/domainMappings" \
  -d '{"virtualDomain":"virtual.corp.com","internalDomain":"internal.corp.com"}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `regionHost` | path | yes | Region host name. |
| `subaccount` | path | yes | Subaccount technical name. |
| `virtualDomain` | body | yes | Virtual domain name used on the cloud side. |
| `internalDomain` | body | yes | Internal (on-premises) domain name. |

### cc-delete-domain-mapping
**Destructive.** Deletes a specific domain mapping identified by its internal (on-premises) domain.
```bash
curl -k -X DELETE -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/domainMappings/internal.corp.com"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `regionHost` | path | yes | Region host name. |
| `subaccount` | path | yes | Subaccount technical name. |
| `internalDomain` | path | yes | Internal (on-premises) domain name to delete. |

---

## Service channels

Service channels allow on-premises systems to connect back to the cloud side. The path segment uses the channel **type** (`ABAPCloud`, `ABAPCloudSNC`, or `K8S`), not a generic `serviceChannels` collection.

### cc-list-service-channels
Lists all service channels of a given type configured for a subaccount.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/channels/ABAPCloud"
```
Path params: `regionHost`, `subaccount` (both required), `type` (`ABAPCloud`, `ABAPCloudSNC`, or `K8S`).

### cc-create-service-channel
Creates a new service channel for a subaccount. The channel type is a **path segment** (`ABAPCloud`, `ABAPCloudSNC`, or `K8S`), not a body field.

**ABAP Cloud service channel (`ABAPCloud` or `ABAPCloudSNC`):**
```bash
curl -k -X POST -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/channels/ABAPCloud" \
  -d '{"abapCloudTenantHost":"<guid>.abap.eu10.hana.ondemand.com","instanceNumber":20,"connections":1,"enabled":true}'
```

**Kubernetes service channel (`K8S`):**
```bash
curl -k -X POST -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/channels/K8S" \
  -d '{"k8sCluster":"my-cluster.example.com","k8sService":"my-k8s-svc","port":3300,"connections":1,"enabled":true}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `regionHost` | path | yes | Region host name. |
| `subaccount` | path | yes | Subaccount technical name. |
| `type` | path | yes | Channel type: `ABAPCloud`, `ABAPCloudSNC`, or `K8S`. |
| `abapCloudTenantHost` | body | yes (ABAP) | Host name of the ABAP Cloud tenant. |
| `instanceNumber` | body | yes (ABAP) | Instance number (port = `33<instanceNumber>`). |
| `k8sCluster` | body | yes (K8S) | Kubernetes cluster host. |
| `k8sService` | body | yes (K8S) | Kubernetes service ID. |
| `port` | body | yes (K8S) | Local port for the K8S service channel. |
| `enabled` | body | no | Whether the channel is enabled (default `false`). |
| `connections` | body | no | Number of connections to open. |
| `comment` | body | no | Comment or description. |

### cc-get-service-channel
Retrieves a specific service channel by its type and numeric ID.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/channels/ABAPCloud/1"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `regionHost` | path | yes | Region host name. |
| `subaccount` | path | yes | Subaccount technical name. |
| `type` | path | yes | Channel type: `ABAPCloud`, `ABAPCloudSNC`, or `K8S`. |
| `id` | path | yes | Numeric service channel ID. |

### cc-update-service-channel
Updates an existing service channel. The channel state (enabled/disabled) is set via a separate `/state` sub-resource (PUT with `{"connected":true/false}`).
```bash
curl -k -X PUT -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/channels/ABAPCloud/1" \
  -d '{"abapCloudTenantHost":"<guid>.abap.eu10.hana.ondemand.com","instanceNumber":20,"connections":2}'
```
Params: same as `cc-create-service-channel` plus `id` in the path.

### cc-delete-service-channel
**Destructive.** Deletes a specific service channel by its type and ID.
```bash
curl -k -X DELETE -u admin:secret \
  "https://{host}:8443/api/v1/configuration/subaccounts/eu10.hana.ondemand.com/sub-tech-id/channels/ABAPCloud/1"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `regionHost` | path | yes | Region host name. |
| `subaccount` | path | yes | Subaccount technical name. |
| `type` | path | yes | Channel type: `ABAPCloud`, `ABAPCloudSNC`, or `K8S`. |
| `id` | path | yes | Numeric service channel ID to delete. |
