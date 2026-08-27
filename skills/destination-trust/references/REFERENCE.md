# Destination Trust (SAML & X.509) — Reference

All URLs use the base `https://destination-configuration.cfapps.{region}/destination-configuration/v1/`. Replace `{region}` with e.g. `eu10.hana.ondemand.com`. Every call requires `Authorization: Bearer <token>` (obtain via `destination-get-oauth-token` in [[destination-lookup]]).

Obtain a token:
```bash
TOKEN=$(curl -s -X POST "<uaa.url>/oauth/token" \
  -u '<clientId>:<clientSecret>' \
  -d 'grant_type=client_credentials' | jq -r .access_token)
BASE="https://destination-configuration.cfapps.{region}/destination-configuration/v1"
```

---

## destination-get-saml-metadata
Get the SAML IdP metadata document for the subaccount's Destination service instance. Returns a standard SAML 2.0 XML metadata document describing the entity ID, signing certificate, and SSO endpoints.
```bash
curl -X GET "$BASE/saml2Metadata" \
  -H "Authorization: Bearer $TOKEN"
```
No parameters. Response is an XML SAML metadata document.

---

## destination-get-trust-certificate
Get the currently **active** X.509 trust certificate used by the Destination service to sign SAML assertions.
```bash
curl -X GET "$BASE/saml2Metadata/certificate" \
  -H "Authorization: Bearer $TOKEN"
```
No parameters. Response includes the certificate's subject, issuer, validity period, and PEM-encoded value.

## destination-generate-trust-certificate
Generate or renew the **active** X.509 trust certificate. The new certificate immediately replaces the current active one — ensure your identity provider is updated accordingly, or use the passive/rotate flow to avoid downtime.
```bash
curl -X POST "$BASE/saml2Metadata/certificate" \
  -H "Authorization: Bearer $TOKEN"
```
No request body or parameters. Response includes the newly generated certificate details.

> ⚠ **Destructive:** Immediately replaces the live signing certificate. Use the passive + rotate workflow for zero-downtime rotation.

---

## destination-get-passive-trust-certificate
Get the currently staged **passive** X.509 trust certificate. The passive certificate is not yet used for signing but can be pre-registered with an identity provider before rotation.
```bash
curl -X GET "$BASE/saml2Metadata/certificate/passive" \
  -H "Authorization: Bearer $TOKEN"
```
No parameters. Returns HTTP 404 if no passive certificate exists.

## destination-generate-passive-trust-certificate
Generate or renew the **passive** X.509 trust certificate. The passive certificate is staged but not yet active — register it with your IdP first, then rotate to promote it.
```bash
curl -X POST "$BASE/saml2Metadata/certificate/passive" \
  -H "Authorization: Bearer $TOKEN"
```
No request body or parameters. Response includes the newly generated passive certificate details.

## destination-delete-passive-trust-certificate
Delete the **passive** X.509 trust certificate. Use this after a successful rotation to clean up the retired certificate once the IdP no longer references it.
```bash
curl -X DELETE "$BASE/saml2Metadata/certificate/passive" \
  -H "Authorization: Bearer $TOKEN"
```
No parameters. Returns HTTP 204 on success.

> ⚠ **Destructive:** Permanently removes the passive certificate.

---

## destination-rotate-trust-certificates
Rotate the trust certificates: the current **passive** certificate is promoted to **active**, and the current **active** certificate becomes **passive**. Ensure the IdP already trusts the passive certificate before rotating.
```bash
curl -X POST "$BASE/saml2Metadata/rotateCertificate" \
  -H "Authorization: Bearer $TOKEN"
```
No request body or parameters. Response reflects the new active certificate.

> ⚠ **Destructive:** Changes the live signing certificate. The previous active certificate moves to passive (it is not deleted). Confirm the IdP trusts the passive cert before running.

---

## destination-delete-ias-cache (IAS cache invalidation)
Delete the cached IAS (Identity Authentication Service) token/metadata held by the Destination service for the subaccount. Use this when IAS configuration has changed and you need the Destination service to re-fetch the metadata immediately rather than waiting for the cache TTL.

> **Note:** This endpoint uses a different base path — `https://destination-configuration.cfapps.{region}` — **not** the `/destination-configuration/v1/` prefix used by other operations.

```bash
curl -X DELETE "https://destination-configuration.cfapps.{region}/maintenance/v1/caches/ias" \
  -H "Authorization: Bearer $TOKEN"
```
No parameters. Returns HTTP 200 on success.

---

## Zero-downtime certificate rotation workflow
```bash
TOKEN=$(curl -s -X POST "<uaa.url>/oauth/token" \
  -u '<clientId>:<clientSecret>' \
  -d 'grant_type=client_credentials' | jq -r .access_token)
BASE="https://destination-configuration.cfapps.{region}/destination-configuration/v1"

# Step 1 — generate a new passive certificate
curl -X POST "$BASE/saml2Metadata/certificate/passive" \
  -H "Authorization: Bearer $TOKEN"

# Step 2 — inspect the passive certificate and register it with your IdP
curl -X GET "$BASE/saml2Metadata/certificate/passive" \
  -H "Authorization: Bearer $TOKEN"
# (configure the passive cert in your IdP so it trusts BOTH active and passive)

# Step 3 — rotate: passive becomes active, active becomes passive
curl -X POST "$BASE/saml2Metadata/rotateCertificate" \
  -H "Authorization: Bearer $TOKEN"

# Step 4 — after confirming the IdP no longer needs the old cert, clean up
curl -X DELETE "$BASE/saml2Metadata/certificate/passive" \
  -H "Authorization: Bearer $TOKEN"
```
