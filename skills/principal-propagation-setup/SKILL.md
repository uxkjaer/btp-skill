---
name: principal-propagation-setup
description: Use when setting up principal propagation (user/SSO propagation) on SAP BTP — forwarding a cloud user's identity to an on-premise system via the Cloud Connector (authentication `PrincipalPropagation`) or to another cloud system via the Destination service (`OAuth2SAMLBearerAssertion`/`OAuth2JWTBearer`). Guides the operator + developer steps end to end, interactively, with the user.
---

# Principal Propagation Setup

## Overview
**Principal propagation** (a.k.a. user propagation) forwards the identity of a logged-in cloud user to a remote system **without a password**, using a JSON Web Token (JWT) as the exchange format. Two scenarios exist:

- **Cloud → On-Premise** (Connectivity service + **Cloud Connector**): the app propagates the user to the Connectivity proxy; the Cloud Connector verifies the JWT and issues a **short-lived X.509 certificate** (or Kerberos ticket) to log the same identity on into the backend. Destination auth type is **`PrincipalPropagation`**.
- **Cloud → Cloud** (Destination service): the Destination service wraps the user in a SAML assertion (or JWT), signs it with the **subaccount's private key**, and exchanges it at the target's OAuth token service. Destination auth type is **`OAuth2SAMLBearerAssertion`** or **`OAuth2JWTBearer`**.

This skill is a **workflow/orchestrator** — each concrete step is executed via an existing skill (linked below). It is meant to be run **together with the user**, one step at a time.

## How to run this with the user
Work through the checklist **interactively**:
1. First ask **which scenario** applies (on-premise vs cloud-to-cloud) and the **protocol** (HTTP/HTTPS or RFC). Then confirm the concrete inputs (Cloud Connector host, subaccount ID + region host, backend virtual host:port, backend type, IdP).
2. Do **one step at a time**. Show the exact command, run it (read-only checks freely), and **confirm before any write/destructive operation** (create/update/delete, trust changes, cert generation).
3. **Verify each step** (GET the resource you just changed) before moving on.
4. Track progress with a todo list so the user can see what remains.

## Prerequisites
- **Operator** access to the Cloud Connector admin REST API (`https://{host}:8443`) — see [[cloud-connector-administration]].
- **Subaccount admin** on BTP + the subaccount already onboarded to the Cloud Connector — see [[btp-subaccounts]] and [[cloud-connector-administration]] (`cc-create-subaccount`).
- For destinations: an OAuth token from a `destination` service instance/key — see [[destination-lookup]] and [[cf-cli-foundation]].
- Trust between the cloud app's identity provider and the Cloud Connector (on-premise) or the target system (cloud-to-cloud).

---

## Scenario A — Cloud → On-Premise (HTTP/HTTPS)

Order matters: operator/Cloud Connector first, then backend, then the cloud-side destination.

**Step type legend** — 🔧 **[API]** a runnable command exists (via the linked skill); 🖱️ **[Manual]** the user must do this in a GUI/backend (no command — follow the instructions in *Manual steps* below). Do not fabricate commands for 🖱️ steps.

| # | Step | Type | Skill / where | Key operation(s) |
|---|---|---|---|---|
| 1 | **Establish trust to the IdP** in the Cloud Connector — synchronize the subaccount's trusted identity providers and mark the IdP `trusted` | 🔧 API (or 🖱️ CC UI) | [[cloud-connector-administration]] | `cc-sync-trust`, `cc-get-trust-idps`, `cc-enable-trust` |
| 2 | **Configure a CA certificate** (`ppCaCertificate`) — local self-signed CA, CSR, or a Secure Login Server. Signs the short-lived user X.509 certs | 🔧 API (or 🖱️ CC UI) | [[cloud-connector-certificates]] | `cc-create-pp-ca-cert` (+ `cc-upload-pp-ca-cert-chain` for CSR) |
| 3 | **Install a system certificate** (`systemCertificate`) — the Cloud Connector's own identity toward the backend (TLS/mutual-auth handshake) | 🔧 API (or 🖱️ CC UI) | [[cloud-connector-certificates]] | `cc-create-system-cert` (+ upload signed chain) |
| 4 | **Create the system mapping** for the backend with an X.509 auth mode | 🔧 API (or 🖱️ CC UI) | [[cloud-connector-administration]] | `cc-create-system-mapping` with `protocol:HTTPS`, `authenticationMode:X509_GENERAL` (all users) or `X509_RESTRICTED` |
| 5 | **Expose accessible resources** on that mapping (e.g. `/` with all sub-paths) + choose the ICF logon behaviour (*System Certificate for Logon*) | 🔧 API + 🖱️ CC UI | [[cloud-connector-administration]] | `cc-create-resource` `{"id":"/","exactMatchOnly":false}`; the *System Certificate for Logon* toggle is UI-only (see Manual step M3) |
| 6 | **Backend trust & user mapping** — make the target ABAP system trust the CC system certificate (mTLS), trust it as a reverse proxy, and map the short-lived cert subject to backend users | 🖱️ **Manual (backend)** | Backend/ABAP admin | see **Manual steps → M1–M4** and REFERENCE.md |
| 7 | **Create the destination** (`PrincipalPropagation`, `OnPremise`) pointing at the CC virtual host | 🔧 API (or 🖱️ cockpit) | [[destination-subaccount-config]] or [[destination-instance-config]] | `destination-create-subaccount-destinations` with `ProxyType:OnPremise`, `Authentication:PrincipalPropagation`, `URL:https://<vhost>:<vport>`; add `CloudConnectorLocationId` **only if** more than one Cloud Connector |
| 8 | **App/consumption** — obtain a **user exchange token** (JWT Bearer grant) and call the Connectivity proxy with `Proxy-Authorization: Bearer <token>`; or just consume the destination | developer code | — | see REFERENCE.md → "Token exchange" |

> ### For RFC instead of HTTP
> Use `protocol:RFC`/`RFCS` on the mapping; for **RFC SNC** use an SNC PSE instead of the system certificate; access control is via `allowedClients`/`blockedClientUsers` (`cc-create-allowed-clients`), not HTTP resources. The destination is `Type:RFC` with `Authentication:PrincipalPropagation`.

### Manual steps (GUI / backend) — what the user does by hand
These have **no command**. Present them to the user as tasks to perform, then wait for confirmation before continuing.

**GUI alternative for the operator steps 1–4 (Cloud Connector admin UI)** — if the user prefers the UI over the REST API:
- **Trust (step 1):** in the Cloud Connector UI, open the subaccount → *Cloud To On-Premises* → *Principal Propagation* tab → *Trust Configuration* → **Synchronize**; then *Edit* the IdP entry and tick **Trusted**. (Enable *Automatic Trust Synchronization* if signing-key rotation is active.)
- **CA cert (step 2):** *Configuration* → *On Premise* tab → *Principal Propagation* → CA certificate: **Import a certificate** (PKCS#12), **Generate a certificate signing request**, or **Create and import a self-signed certificate**. The CA must have `KeyUsage: keyCertSign`.
- **System cert (step 3):** *Configuration* → *On Premise* → **System Certificate**: import PKCS#12 or generate a CSR.
- **Mapping (step 4):** *Cloud To On-Premises* → *Access Control* → **Add** a system mapping (virtual host:port, backend host:port, protocol HTTPS, backend type). Set **Principal Type** to `X.509 Certificate` and tick **Allow Principal Propagation**.

**Backend ABAP configuration (step 6) — SAPGUI, done by the backend administrator:**
- **M1 — Trust the CC system cert (transaction `STRUST`):** open *Trust Manager* → double-click *SSL-Server Standard* → **Import certificate** (the issuer/CA of the CC system certificate, DER; if self-signed, the system cert itself) → **Add to Certificate List**.
- **M2 — Trust the CC as reverse proxy (transaction `RZ10`):** edit the profile (e.g. DEFAULT), *Extended maintenance* → add `icm/trusted_reverse_proxy_<x> = SUBJECT="<system-cert-subject>", ISSUER="<system-cert-issuer>"`. Ensure the `icm/server_port` has `VCLIENT`=1 or 2. Save, then restart ICM via `SMICM` (*Administration → ICM → Exit Hard → Global*). (Kernel < 7.53 requires blanks after each comma in SUBJECT/ISSUER.)
- **M3 — ICF logon method (transaction `SICF`):** ensure the target ICF services allow *Logon Through SSL Certificate* (and *Basic Authentication* if mixed). In the CC mapping, *System Certificate for Logon* controls whether the system cert is also used for user auth (CC ≥ 2.15).
- **M4 — Map the certificate subject to a user:**
  - *Recommended, rule-based (`CERTRULE`):* in `RZ10` set `login/certificate_mapping_rulebased = 1`; in the CC UI *Configuration → On Premise → Principal Propagation → Subject Patterns* add a pattern and **Generate a sample certificate**; import it in `CERTRULE` (*Import certificate*) and create *Rule* mappings → *Save*.
  - *Manual (older releases, `EXTID_DN`):* create an entry mapping the certificate subject (e.g. `CN=P1234567890`) as *External ID* to the ABAP *User* → *Activate* → *Save*.

> Full detail (example DNs, kernel notes, SAP notes) is in REFERENCE.md → "Step 6 — Backend configuration (manual)".

---

## Scenario B — Cloud → Cloud (SAML/JWT Bearer)

| # | Step | Skill / where | Key operation(s) |
|---|---|---|---|
| 1 | **Establish the subaccount signing certificate** (the private key that signs the SAML assertion/JWT) | [[destination-trust]] | `destination-generate-trust-certificate` (`POST /saml2Metadata/certificate`) |
| 2 | **Export the subaccount SAML metadata** and register it with the target system's trust | [[destination-trust]] | `destination-get-saml-metadata` (`GET /saml2Metadata`) |
| 3 | **Manage trust on BTP** — configure the trust/IdP as needed | [[btp-security]] | trust operations |
| 4 | **Create the destination** with `Authentication:OAuth2SAMLBearerAssertion` (or `OAuth2JWTBearer`), `ProxyType:Internet`, plus `tokenServiceURL`, `audience`, `clientKey`, etc. | [[destination-subaccount-config]] | `destination-create-subaccount-destinations` |
| 5 | **App/consumption** — retrieve the destination; the Destination service performs the SAML bearer assertion flow and returns the destination + access token | developer code | — |

---

## Notes & gotchas
- **Re-sync trust after any IdP change.** Whenever a subaccount IdP configuration changes on the cloud side, re-run `cc-sync-trust`; otherwise SAML/JWT validation in the Cloud Connector fails (signature/PKCS#1 padding errors). Consider enabling *Automatic Trust Synchronization*.
- **CA cert `keyCertSign`.** The principal-propagation CA certificate must have `KeyUsage: keyCertSign`; the self-signed/CSR flows add it automatically. Many backends reject the short-lived cert otherwise.
- **Two levels of backend trust.** (1) the backend trusts the CC **system certificate** for the TLS handshake; (2) the backend accepts the **short-lived X.509** (in `SSL_CLIENT_CERT`) to actually log on the user. Both are required.
- **Auth mode.** `X509_GENERAL` = principal propagation for all users; `X509_RESTRICTED` = a restricted set. Plain `NONE` mappings cannot do principal propagation.
- **Destination `LocationId`.** Only needed when the subaccount has more than one Cloud Connector; otherwise omit it.
- **OnPremise URL scheme is normalized to `http://`** by the Destination service even if you send `https://` — the real backend protocol comes from the CC mapping (see [[destination-subaccount-config]]).
- **IAS proxy authorization**: principal propagation via user exchange token is **not** supported; use the `SAP-Connectivity-Authentication` header instead.
- **Destructive/write steps** (trust sync/enable, cert generation, mapping/resource create, destination create) — **confirm with the user first**.

## Source documentation
- Principal Propagation (overview): `principal-propagation-e2cbb48`
- Cloud to On-Premise: `cloud-to-on-premise-70b8ef3` · Configuring Principal Propagation: `configuring-principal-propagation-c84d4d0`
- Set Up Trust: `set-up-trust-a4ee70f` · Configure a CA Certificate: `configure-a-ca-certificate-d0c4d56`
- Configure Principal Propagation via User Exchange Token: `configure-principal-propagation-via-user-exchange-token-39f538a`
- Configuring Identity Propagation to an ABAP System: `configuring-identity-propagation-to-an-abap-system-6705cc3`
- Configure Identity Propagation for HTTPS (ABAP `STRUST`/`RZ10`/`SICF`/`EXTID_DN`): `configure-identity-propagation-for-https-a8bb87a`
- Rule-Based Mapping of Certificates (`CERTRULE`): `rule-based-mapping-of-certificates-4f8540f`
- Cloud to Cloud: `cloud-to-cloud-65b11d4` · Create HTTP Destinations: `create-http-destinations-783fa1c`

See `references/REFERENCE.md` for the concrete commands, token-exchange samples, and backend configuration detail.
