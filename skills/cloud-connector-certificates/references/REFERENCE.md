# Cloud Connector Certificate Management — Reference

Base URL for on-premises cert endpoints: `https://{host}:{port}/api/v1/configuration/connector/onPremises/`.
UI certificate endpoint: `https://{host}:{port}/api/v1/configuration/connector/ui/uiCertificate`.

**CSRF tokens:** All write operations require a CSRF token fetched via `HEAD /api/v1/connector/version`.
```bash
TOKEN=$(curl -sk -u 'user:pass' -X HEAD -H "x-csrf-token: Fetch" \
  "https://{host}:8443/api/v1/connector/version" \
  -D - | grep -i x-csrf-token | awk '{print $2}' | tr -d '\r')
```

**Path note:** Use `onPremises` (plural) from version 2.18.0; older versions use `onPremise` — both are accepted.

---

## CA Certificate for Principal Propagation (`ppCaCertificate`)

### cc-get-pp-ca-cert
Get metadata (JSON) or binary content of the CA cert for principal propagation.
```bash
# Metadata
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/ppCaCertificate"
# Binary download
curl -k -X GET -H "Accept: application/pkix-cert" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/ppCaCertificate" \
  --output ppca.crt
```
Response JSON: `{subjectDN, issuer, notBeforeTimeStamp, notAfterTimeStamp, subjectAltNames}`
Errors: `NOT_FOUND` (404) — no CA cert exists.

### cc-create-pp-ca-cert
Create a self-signed CA cert (`type:"selfsigned"`) or generate a CSR (`type:"csr"`). CSR returns PEM-encoded output.
```bash
# Self-signed (1-year validity)
curl -k -X POST -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/ppCaCertificate" \
  -d '{"type":"selfsigned","subjectDN":"CN=SCC-PP-CA"}'
# CSR
curl -k -X POST -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/ppCaCertificate" \
  -d '{"type":"csr","subjectDN":"CN=SCC-PP-CA"}' -o csr.pem
```
| Param | Required | Description |
|---|---|---|
| `type` | yes | `"selfsigned"` or `"csr"` |
| `subjectDN` | yes | Subject distinguished name |
| `keySize` | no | `2048` or `4096` (default `4096`, as of 2.15.0) |
| `subjectAltNames` | no | Array of `{type, value}` — type is `DNS`, `URI`, `IP`, or `RFC822` |

### cc-upload-pp-ca-cert-chain
Upload a signed certificate chain (PEM) after signing the CSR externally.
```bash
curl -k -X PATCH -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/ppCaCertificate" \
  -F signedCertificate=@signedchain.pem
```
Errors: `INVALID_REQUEST` (400) — chain doesn't match the CSR, or invalid PEM format.

### cc-upload-pp-ca-cert-pkcs12
Upload a PKCS#12 file as the CA cert.
```bash
curl -k -X PUT -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/ppCaCertificate" \
  -F 'password=p12pass' -F pkcs12=@cert.p12
# Generate a test PKCS#12
keytool -genkeypair -alias key -keyalg RSA -keysize 2048 -validity 365 \
  -keypass test20 -keystore test.p12 -storepass test20 -storetype PKCS12 -dname 'CN=test'
```
| Param | Required | Description |
|---|---|---|
| `pkcs12` | yes | PKCS#12 file contents |
| `password` | yes | Password to decrypt the PKCS#12 file |
| `keyPassword` | no | Private key password (defaults to `password` if omitted) |

### cc-delete-pp-ca-cert
```bash
curl -k -X DELETE -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/ppCaCertificate"
```
Errors: `NOT_FOUND` (404) — no CA cert exists.

---

## System Certificate (`systemCertificate`)

Same operations as `ppCaCertificate` — only the path segment differs.

### cc-get-system-cert
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/systemCertificate"
```

### cc-create-system-cert
```bash
curl -k -X POST -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/systemCertificate" \
  -d '{"type":"selfsigned","subjectDN":"CN=SCC-System"}'
```
Same body params as `cc-create-pp-ca-cert`. Note: `subjectAltNames` is accepted but has no effect on system certs (ignored since 2.16.1).

### cc-upload-system-cert-chain
```bash
curl -k -X PATCH -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/systemCertificate" \
  -F signedCertificate=@signedchain.pem
```

### cc-upload-system-cert-pkcs12
```bash
curl -k -X PUT -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/systemCertificate" \
  -F 'password=p12pass' -F pkcs12=@cert.p12
```

### cc-delete-system-cert
```bash
curl -k -X DELETE -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/systemCertificate"
```

---

## Truststore Back-End Certificates

### cc-get-truststore
Returns `{trustAllBackends, trustedBackendSystems[]}`. Each cert: `{alias, subjectDN, issuer, notAfterTimeStamp}`.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/truststore"
```

### cc-set-truststore
Set the `trustAllBackends` flag. Strongly recommend `false` — trust specific certs instead.
```bash
curl -k -X PATCH -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/truststore" \
  -d '{"trustAllBackends":false}'
```

### cc-add-truststore-cert
Add one or more back-end CA certificates in DER or PEM format (multipart). Available from 2.15.0; multi-cert upload from 2.18.0.
```bash
curl -k -X POST -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/truststore/certificates" \
  -F 'certificates=@backend-ca.crt'
```
Errors: `INVALID_REQUEST` — cert already in truststore.

### cc-list-truststore-certs
Download all trusted back-end certs (PEM or binary).
```bash
curl -k -X GET -H "Accept: application/x-pem-file" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/truststore/certificates" \
  --output trusted-certs.pem
```

### cc-get-truststore-cert
```bash
curl -k -X GET -H "Accept: application/pkix-cert" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/truststore/certificates/{alias}" \
  --output cert.crt
```

### cc-delete-truststore-cert
```bash
curl -k -X DELETE -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/truststore/certificates/{alias}"
```

### cc-delete-all-truststore-certs
**Destructive.** Removes all trusted back-end certificates.
```bash
curl -k -X DELETE -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/onPremises/truststore/certificates"
```

---

## UI Certificate

### cc-get-ui-certificate
Get metadata for the admin UI certificate.
```bash
curl -k -X GET -H "Accept: application/json" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/ui/uiCertificate"
```
Response: `{subjectDN, issuer, notBeforeTimeStamp, notAfterTimeStamp, subjectAltNames}`

### cc-create-ui-certificate
Create a self-signed UI certificate (1-year validity).
```bash
curl -k -X POST -H "Content-Type: application/json" -H "x-csrf-token: $TOKEN" -u admin:secret \
  "https://{host}:8443/api/v1/configuration/connector/ui/uiCertificate" \
  -d '{"type":"selfsigned","subjectDN":"CN=SCC-UI"}'
```
| Param | Required | Description |
|---|---|---|
| `type` | yes | `"selfsigned"` |
| `subjectDN` | yes | Subject distinguished name |
| `keySize` | no | `2048` or `4096` (default `4096`, as of 2.15.0) |
| `subjectAltNames` | no | Array of `{type, value}` objects |
