# Cloud Connector Administration — Reference

Base URL: `https://{host}:{port}/api/v1/configuration`. Default `port` is `8443`. Every call uses basic auth and (for the default self-signed cert) `-k`:
- GET: `curl -k -X GET -H "Accept: application/json" -u '<user>:<pass>' "<base><endpoint>"`
- POST/PUT/PATCH: add `-H "Content-Type: application/json" -d '<json>'`
- DELETE: like GET but `-X DELETE`.

**Connection params (every operation):** `host` (req), `port` (opt, default 8443), `username` (req), `password` (req).
**Common path params:** `regionHost` (e.g. `eu10.hana.ondemand.com`), `subaccount` (technical name), `virtualHost`/`virtualPort` (mapping identity).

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

## Connector properties

### cc-get-connector-properties
Retrieves Cloud Connector common properties (description, locationID, etc.). No extra params.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector"
```
Response fields include `description`, `locationID`, and other connector-level metadata.

### cc-update-connector-properties
Updates Cloud Connector common properties. Send only the fields to change.
```bash
curl -k -X PUT -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector" \
  -d '{"description":"Production CC","locationID":"LOC1"}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `description` | body | no | Human-readable description for the connector. |
| `locationID` | body | no | Location identifier for this Cloud Connector instance. |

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
Retrieves the current log and trace level settings. No extra params.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/logConfiguration"
```
Response fields include log level and trace level for the connector components.

### cc-set-log-configuration
Sets the log and trace level settings.
```bash
curl -k -X PUT -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/logConfiguration" \
  -d '{"logLevel":"INFO","traceLevel":"NONE"}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `logLevel` | body | yes | Log level (e.g. `DEBUG`, `INFO`, `WARNING`, `ERROR`). |
| `traceLevel` | body | yes | Trace level (e.g. `NONE`, `NETWORK`, `NETWORK_AND_PAYLOAD`). |

---

## High availability settings

### cc-get-ha-settings
Retrieves high availability (HA) configuration. No extra params.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/ha"
```
Response fields describe the HA role and shadow-host configuration.

### cc-set-ha-settings
Sets high availability configuration.
```bash
curl -k -X PUT -H "Content-Type: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/ha" \
  -d '{"masterHost":"scc-master.corp.com","masterPort":"8443"}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `masterHost` | body | yes | Hostname of the master Cloud Connector node. |
| `masterPort` | body | yes | Port of the master Cloud Connector node. |

---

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
