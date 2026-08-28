# Cloud Connector Monitoring — Reference

Base URL for monitoring endpoints: `https://{host}:{port}/api/monitoring`. Default `port` is `8443`.
Health/role-check endpoints use `https://{host}:{port}/exposed?action=<action>` instead.

Every call uses basic auth and (for the default self-signed cert) `-k`:
- GET: `curl -k -X GET -H "Accept: application/json" -u '<user>:<pass>' "<url>"`
- DELETE: `curl -k -X DELETE -u '<user>:<pass>' "<url>"`

**Connection params (every operation):** `host` (req), `port` (opt, default 8443), `username` (req), `password` (req).

---

## cc-health-check
Verify the Cloud Connector process is up and reachable. Returns `"pong"` on success.
```bash
curl -k -X GET -u admin:secret \
  "https://{host}:8443/exposed?action=ping"
```
No additional parameters. Safe to call at any time.

## cc-master-role-check
Check whether this Cloud Connector instance currently holds the master role (relevant in HA setups).
Returns `true` or `false`.
```bash
curl -k -X GET -u admin:secret \
  "https://{host}:8443/exposed?action=hasMasterRole"
```
No additional parameters.

## cc-master-role-ensure
Ensure the instance has the master role. Returns HTTP **409 Conflict** when the instance is a shadow (not the master). Useful as a precondition check before running write operations.
```bash
curl -k -X GET -u admin:secret \
  "https://{host}:8443/exposed?action=ensureMasterRole"
```
No additional parameters.

---

## cc-subaccount-monitoring
List all connected subaccounts with their connection status, region, display name, location ID, and certificate validity.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/monitoring/subaccounts"
```
No additional parameters. Response is a JSON array of subaccount objects.

---

## cc-backend-connections
List all currently open on-premises backend connections (connections from the Cloud Connector to on-premises systems).
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/monitoring/connections/backends"
```
No additional parameters. Response includes virtual host/port, protocol, and open-connection count per system.

## cc-service-channel-connections
List all currently open service-channel connections (connections from the Cloud Connector to the SAP BTP cloud side).
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/monitoring/connections/serviceChannels"
```
No additional parameters.

---

## cc-performance-monitoring
Retrieve backend performance monitoring data — request counts, average response times, and error rates per virtual system.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/monitoring/performance/backends"
```
No additional parameters.

## cc-top-time-consumers
Retrieve the top time-consuming requests processed by the Cloud Connector, useful for identifying slow backends.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/monitoring/performance/topTimeConsumers"
```
No additional parameters.

---

## cc-memory-status
Retrieve the current JVM memory status of the Cloud Connector process (heap used/committed/max, non-heap).
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/monitoring/memory"
```
No additional parameters.

## cc-disk-status
Retrieve the current disk usage of the Cloud Connector installation directory (total, used, free bytes).
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/monitoring/disk"
```
No additional parameters.

## cc-cpu-status
Retrieve the current CPU usage as seen by the Cloud Connector process (system load, process CPU load).
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/monitoring/cpu"
```
No additional parameters.

---

## cc-certificate-status
Get an overview of all certificates employed by the Cloud Connector (system certificates, CA certificates, subaccount certificates), grouped by their expiry status.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/monitoring/certificates"
```
No additional parameters. Response includes summary counts for `expired`, `expiring`, and `ok` certificates.

## cc-certificate-selection
Get the subset of certificates filtered by their expiry status. Use this to obtain the exact list of certificates that are expired, about to expire, or currently valid.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/monitoring/certificates/{selection}"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `selection` | path | yes | One of `expired`, `expiring`, or `ok`. |

Examples:
```bash
# Certificates that have already expired
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/monitoring/certificates/expired"

# Certificates expiring soon (within the warning window)
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/monitoring/certificates/expiring"

# Certificates that are currently valid
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/monitoring/certificates/ok"
```

---

## cc-usage-statistics
Retrieve usage statistics for virtual systems and resources accessed through the Cloud Connector — request counts, data volume transferred, and resource-level breakdown.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/monitoring/usage"
```
No additional parameters.

---

## cc-alerts
Retrieve active alerts from the Cloud Connector instance (as of version 2.19.0).
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/monitoring/alerts"
```
Response: array of alert objects — each with `timestamp`, `status` (severity), `type` (cause), `origin` (HA role), `message`, and `entity` (unique marker for repeated same-type alerts).

---

## Common workflow
```bash
CC="https://scc.company.com:8443"

# 1. Is it alive and is this the master?
curl -k -X GET -u admin:secret "$CC/exposed?action=ping"
curl -k -X GET -u admin:secret "$CC/exposed?action=hasMasterRole"

# 2. What subaccounts are connected?
curl -k -X GET -H "Accept: application/json" -u admin:secret "$CC/api/monitoring/subaccounts"

# 3. How many backend connections are open right now?
curl -k -X GET -H "Accept: application/json" -u admin:secret "$CC/api/monitoring/connections/backends"

# 4. System health snapshot
curl -k -X GET -H "Accept: application/json" -u admin:secret "$CC/api/monitoring/memory"
curl -k -X GET -H "Accept: application/json" -u admin:secret "$CC/api/monitoring/disk"
curl -k -X GET -H "Accept: application/json" -u admin:secret "$CC/api/monitoring/cpu"

# 5. Which certificates are expiring?
curl -k -X GET -H "Accept: application/json" -u admin:secret "$CC/api/monitoring/certificates/expiring"

# 6. Performance — what's slow?
curl -k -X GET -H "Accept: application/json" -u admin:secret "$CC/api/monitoring/performance/backends"
curl -k -X GET -H "Accept: application/json" -u admin:secret "$CC/api/monitoring/performance/topTimeConsumers"
```
