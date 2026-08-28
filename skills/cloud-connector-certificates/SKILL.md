---
name: cloud-connector-certificates
description: Use when managing certificates on an SAP Cloud Connector — creating or uploading a CA certificate for principal propagation, a system certificate, truststore back-end certificates, or a UI certificate. Covers self-signed generation, CSR workflows, PKCS#12 upload, and truststore management.
---

# Cloud Connector Certificate Management

## Overview
Manage the three certificate types used by an SAP Cloud Connector for **principal propagation** and back-end TLS trust, plus the UI certificate for the admin console. All paths are under `https://{host}:{port}/api/v1/configuration/connector/onPremises/` (use `onPremise` without trailing `s` for versions before 2.18.0). For subaccounts, mappings, and other configuration see [[cloud-connector-administration]].

## Three certificates for principal propagation
| Certificate | Path segment | Purpose |
|---|---|---|
| CA cert for principal propagation | `ppCaCertificate` | Signs short-lived user certificates forwarded to the back end |
| System certificate | `systemCertificate` | SCC's own identity toward the back-end ABAP system |
| Back-end truststore | `truststore/certificates` | CA certs the SCC trusts when connecting to HTTPS back ends |

## Prerequisites
- Cloud Connector reachable at `https://{host}:8443` with admin credentials.
- **CSRF token** required for all writes — fetch via `HEAD /api/v1/connector/version` with `-H "x-csrf-token: Fetch"`.
- Use `curl -k` for the default self-signed UI cert.

## Operations

### CA certificate for principal propagation (`ppCaCertificate`)
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-get-pp-ca-cert` | `GET .../ppCaCertificate` | Get metadata (JSON) or binary (`Accept: application/pkix-cert`) |
| `cc-create-pp-ca-cert` | `POST .../ppCaCertificate` | Create self-signed or generate CSR (`{type, subjectDN}`) |
| `cc-upload-pp-ca-cert-chain` | `PATCH .../ppCaCertificate` | Upload signed cert chain (multipart `signedCertificate`) |
| `cc-upload-pp-ca-cert-pkcs12` | `PUT .../ppCaCertificate` | Upload PKCS#12 file (multipart `pkcs12, password`) |
| `cc-delete-pp-ca-cert` | `DELETE .../ppCaCertificate` | Delete the CA cert |

### System certificate (`systemCertificate`)
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-get-system-cert` | `GET .../systemCertificate` | Get metadata or binary |
| `cc-create-system-cert` | `POST .../systemCertificate` | Create self-signed or generate CSR |
| `cc-upload-system-cert-chain` | `PATCH .../systemCertificate` | Upload signed cert chain |
| `cc-upload-system-cert-pkcs12` | `PUT .../systemCertificate` | Upload PKCS#12 file |
| `cc-delete-system-cert` | `DELETE .../systemCertificate` | Delete the system cert |

### Truststore back-end certificates (`truststore`)
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-get-truststore` | `GET .../truststore` | Get config: `trustAllBackends` flag + cert list |
| `cc-set-truststore` | `PATCH .../truststore` | Set `trustAllBackends` flag |
| `cc-add-truststore-cert` | `POST .../truststore/certificates` | Add back-end CA cert(s) (multipart `certificates`, DER or PEM) |
| `cc-list-truststore-certs` | `GET .../truststore/certificates` | Download all trusted certs |
| `cc-get-truststore-cert` | `GET .../truststore/certificates/{alias}` | Download one cert by alias |
| `cc-delete-truststore-cert` | `DELETE .../truststore/certificates/{alias}` | Delete one cert |
| `cc-delete-all-truststore-certs` | `DELETE .../truststore/certificates` | Delete all trusted back-end certs |

### UI certificate (`/connector/ui/uiCertificate`)
| Operation | Method + Endpoint | Purpose |
|---|---|---|
| `cc-get-ui-certificate` | `GET /connector/ui/uiCertificate` | Get UI cert metadata |
| `cc-create-ui-certificate` | `POST /connector/ui/uiCertificate` | Create self-signed UI cert (`{type:"selfsigned", subjectDN}`) |

All cert endpoints (except UI cert) are under `https://{host}:{port}/api/v1/configuration/connector/onPremises/`.

## Common workflow — principal propagation setup
```bash
CC="https://scc.company.com:8443/api/v1/configuration"
U='-u admin:secret -k'
TOKEN=$(curl -sk $U -X HEAD -H "x-csrf-token: Fetch" \
  "https://scc.company.com:8443/api/v1/connector/version" \
  -D - | grep -i x-csrf-token | awk '{print $2}' | tr -d '\r')

# 1. Create self-signed CA cert for principal propagation
curl $U -X POST -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" \
  "$CC/connector/onPremises/ppCaCertificate" \
  -d '{"type":"selfsigned","subjectDN":"CN=SCC-PP-CA"}'

# 2. Create self-signed system certificate
curl $U -X POST -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" \
  "$CC/connector/onPremises/systemCertificate" \
  -d '{"type":"selfsigned","subjectDN":"CN=SCC-System"}'

# 3. Add ABAP system's CA cert to the truststore
curl $U -X POST -H "x-csrf-token: $TOKEN" \
  "$CC/connector/onPremises/truststore/certificates" \
  -F 'certificates=@backend-ca.crt'
```

## Notes & gotchas
- `type:"selfsigned"` generates a 1-year certificate. Use `type:"csr"` to generate a CSR for external signing instead.
- `keySize` can be `2048` or `4096` (default `4096`, available from 2.15.0).
- PATCH on `ppCaCertificate` or `systemCertificate` uploads a **signed chain** (PEM) produced by an external CA after signing your CSR.
- Truststore POST and DELETE are available from 2.15.0; multiple certs in one POST call from 2.18.0.
- Set `trustAllBackends: false` and add specific certs — trusting all backends is discouraged.
- Path uses `onPremises` (plural) from version 2.18.0; older versions use `onPremise` — both are accepted for now.

See `references/REFERENCE.md` for full parameter schemas and examples.
