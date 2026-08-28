---
name: cloud-connector-monitoring
description: Use when monitoring an SAP Cloud Connector — health/master-role checks, listing connected subaccounts, backend & service-channel connections, performance/top-time-consumers, memory/disk/CPU status, certificate status, or usage statistics.
---

# Cloud Connector Monitoring

## Overview
Read-only monitoring of an on-premises **SAP Cloud Connector** via its administration REST API (`https://{host}:{port}/api/monitoring/...` and `/exposed`). Covers health, master-role state, connected subaccounts, backend & service-channel connections, performance, system resources (memory/disk/CPU), certificate status, and usage statistics. For changing configuration (subaccounts, mappings, trust, access control) see [[cloud-connector-administration]].

## Prerequisites
- Network access to the Cloud Connector admin endpoint, default `https://{host}:8443`.
- Cloud Connector **administrator** credentials (basic auth `username:password`).
- The Cloud Connector uses a self-signed cert by default, so `curl -k` is used to skip TLS verification.

Every call: `curl -k -X GET -H "Accept: application/json" -u '<user>:<pass>' "https://{host}:{port}<endpoint>"`.

## Operations
| Operation | Endpoint (GET) | Purpose |
|---|---|---|
| `cc-health-check` | `/exposed?action=ping` | Verify the Cloud Connector is up |
| `cc-master-role-check` | `/exposed?action=hasMasterRole` | Check if this instance has the master role |
| `cc-master-role-ensure` | `/exposed?action=ensureMasterRole` | Ensure master role (409 if not) |
| `cc-subaccount-monitoring` | `/api/monitoring/subaccounts` | List connected subaccounts with details |
| `cc-backend-connections` | `/api/monitoring/connections/backends` | List open on-premises backend connections |
| `cc-service-channel-connections` | `/api/monitoring/connections/serviceChannels` | List open service-channel connections to cloud |
| `cc-performance-monitoring` | `/api/monitoring/performance/backends` | Backend performance monitoring data |
| `cc-top-time-consumers` | `/api/monitoring/performance/topTimeConsumers` | Top time-consuming requests |
| `cc-memory-status` | `/api/monitoring/memory` | Current memory status |
| `cc-disk-status` | `/api/monitoring/disk` | Current disk usage |
| `cc-cpu-status` | `/api/monitoring/cpu` | Current CPU usage |
| `cc-certificate-status` | `/api/monitoring/certificates` | Overview of employed certificates |
| `cc-certificate-selection` | `/api/monitoring/certificates/{selection}` | Certificates filtered by `expired`/`expiring`/`ok` |
| `cc-usage-statistics` | `/api/monitoring/usage` | Usage statistics for systems and resources |
| `cc-alerts` | `/api/monitoring/alerts` | Active alerts (severity, type, origin, message) — as of 2.19.0 |

## Connection parameters (all operations)
| Param | Required | Description |
|---|---|---|
| `host` | yes | Cloud Connector host (e.g. `localhost`, `scc.company.com`). |
| `port` | no (default `8443`) | Cloud Connector port. |
| `username` | yes | Cloud Connector administrator username. |
| `password` | yes | Cloud Connector administrator password. |

`cc-certificate-selection` also takes `selection` — one of `expired`, `expiring`, `ok`.

## Common workflows
```bash
CC="https://scc.company.com:8443"
AUTH='-u admin:secret -k -H "Accept: application/json"'

# Is it alive and is this the master?
curl -k -X GET -u admin:secret "$CC/exposed?action=ping"
curl -k -X GET -u admin:secret "$CC/exposed?action=hasMasterRole"

# What's connected and how healthy is the box?
curl -k -X GET -H "Accept: application/json" -u admin:secret "$CC/api/monitoring/subaccounts"
curl -k -X GET -H "Accept: application/json" -u admin:secret "$CC/api/monitoring/connections/backends"
curl -k -X GET -H "Accept: application/json" -u admin:secret "$CC/api/monitoring/memory"

# Which certificates are expiring?
curl -k -X GET -H "Accept: application/json" -u admin:secret "$CC/api/monitoring/certificates/expiring"
```

## Notes & gotchas
- **All operations here are read-only** and safe to run freely.
- `-k` skips TLS verification (Cloud Connector's default cert is self-signed); drop it if the CC presents a trusted cert.
- Only the **master** instance answers monitoring in an HA setup; `cc-master-role-check`/`cc-master-role-ensure` tell you which node you're hitting (`ensureMasterRole` returns HTTP 409 when the node is a shadow).
- Run every call via the Bash tool.

See `references/REFERENCE.md` in [[cloud-connector-administration]] for the config side; connection params above apply identically there.
