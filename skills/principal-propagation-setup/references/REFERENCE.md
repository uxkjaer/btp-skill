# Principal Propagation Setup — Reference

Concrete, runnable steps for the two scenarios. Each step delegates to an existing skill; this file gathers the exact commands and payloads in one place. Replace placeholders (`{host}`, `{rh}`, `{sa}`, `{region}`, `<token>`) with your values.

Common handles used below:
```bash
# Cloud Connector (operator)
CC="https://{host}:8443/api/v1/configuration"
CCU='-u Administrator:<password> -k'
CCTOKEN=$(curl -sk $CCU -X HEAD -H "x-csrf-token: Fetch" \
  "https://{host}:8443/api/v1/connector/version" -D - | grep -i x-csrf-token | awk '{print $2}' | tr -d '\r')
RH="cf.{region}.hana.ondemand.com"   # e.g. cf.ap21.hana.ondemand.com
SA="<subaccount-guid>"

# Destination service (developer) — token via a destination service key, see [[destination-lookup]]
DBASE="https://destination-configuration.cfapps.{region}/destination-configuration/v1"
DTOKEN="<bearer token>"
```

---

## Scenario A — Cloud → On-Premise (HTTP/HTTPS)

### Step 1 — Establish trust to the IdP in the Cloud Connector
Full detail + parameters in [[cloud-connector-administration]] (`cc-sync-trust`, `cc-get-trust-idps`, `cc-enable-trust`).
```bash
# Synchronize the subaccount's trusted IdPs/apps into the Cloud Connector
curl -k $CCU -X POST -H "x-csrf-token: $CCTOKEN" "$CC/subaccounts/$RH/$SA/trust"
# List the synchronized IdPs
curl -k $CCU -X GET -H "Accept: application/json" "$CC/subaccounts/$RH/$SA/trust/idps"
# Mark a specific IdP trusted for principal propagation
curl -k $CCU -X PUT -H "Content-Type: application/json" -H "x-csrf-token: $CCTOKEN" \
  "$CC/subaccounts/$RH/$SA/trust/idps/<idp-id>" -d '{"enabled":true}'
```
> Re-run the sync whenever the subaccount IdP configuration changes, or enable *Automatic Trust Synchronization*.

### Step 2 — Configure a CA certificate (`ppCaCertificate`)
Full detail in [[cloud-connector-certificates]] (`cc-create-pp-ca-cert`). This CA signs the short-lived user X.509 certificates.
```bash
# Local self-signed CA (demo / dedicated CA). KeyUsage keyCertSign is added automatically.
curl -k $CCU -X POST -H "Content-Type: application/json" -H "x-csrf-token: $CCTOKEN" \
  "$CC/connector/onPremises/ppCaCertificate" -d '{"type":"selfsigned","subjectDN":"CN=SCC-PP-CA"}'
```
Alternatives: `type:"csr"` then `PATCH .../ppCaCertificate` to upload the externally-signed chain; or `PUT` a PKCS#12; or delegate to a **Secure Login Server**.

### Step 3 — Install a system certificate (`systemCertificate`)
The Cloud Connector's own identity toward the backend (TLS handshake). See [[cloud-connector-certificates]] (`cc-create-system-cert`).
```bash
curl -k $CCU -X POST -H "Content-Type: application/json" -H "x-csrf-token: $CCTOKEN" \
  "$CC/connector/onPremises/systemCertificate" -d '{"type":"selfsigned","subjectDN":"CN=SCC-System"}'
```

### Step 4 — Create the system mapping (X.509 auth mode)
See [[cloud-connector-administration]] (`cc-create-system-mapping`). For principal propagation set `authenticationMode` to `X509_GENERAL` (all users) or `X509_RESTRICTED`.
```bash
curl -k $CCU -X POST -H "Content-Type: application/json" -H "x-csrf-token: $CCTOKEN" \
  "$CC/subaccounts/$RH/$SA/systemMappings" \
  -d '{"virtualHost":"vhcals4hcs","virtualPort":"44300","localHost":"vhcals4hcs","localPort":"44300","protocol":"HTTPS","backendType":"abapSys","authenticationMode":"X509_GENERAL","hostInHeader":"virtual"}'
```

### Step 5 — Expose accessible resources
See [[cloud-connector-administration]] (`cc-create-resource`). `exactMatchOnly:false` = path **and all sub-paths**.
```bash
curl -k $CCU -X POST -H "Content-Type: application/json" -H "x-csrf-token: $CCTOKEN" \
  "$CC/subaccounts/$RH/$SA/systemMappings/vhcals4hcs:44300/resources" \
  -d '{"id":"/","enabled":true,"exactMatchOnly":false,"description":"root and all sub-paths"}'
```

### Step 6 — Backend configuration (manual)
**No commands — these are performed by the backend/ABAP administrator in SAPGUI (and partly in the Cloud Connector UI).** Present them to the user as manual tasks. Example data used below (from the SAP doc): system certificate subject `CN=SCC, OU=BTP Scenarios, O=Trust Community, C=DE`, issuer `CN=MyCompany CA, O=Trust Community, C=DE`; short-lived cert subject `CN=P1234567890` (the platform user).

Prerequisite: mutual authentication (mTLS) is mandatory — the system certificate (Step 3) enables it; the CA certificate (Step 2) issues the short-lived user certs.

**M1 — Trust the Cloud Connector's system certificate (transaction `STRUST`):**
1. Open *Trust Manager* (`STRUST`).
2. Double-click the *SSL-Server Standard* folder.
3. Choose **Import certificate** and select the public key of the **issuer** of the system certificate (DER format); if the system certificate is self-signed, import the system certificate itself.
4. Choose **Add to Certificate List** so the CA (e.g. `CN=MyCompany CA, O=Trust Community, C=DE`) becomes part of the certificate list.

**M2 — Trust the Cloud Connector as a reverse proxy (transaction `RZ10`):**
1. Open the *Profile Editor* (`RZ10`), select the profile (e.g. DEFAULT), choose *Extended maintenance* → *Change*.
2. Add a parameter with a free index `<x>`:
   `icm/trusted_reverse_proxy_<x> = SUBJECT="<system-cert-subject>", ISSUER="<system-cert-issuer>"`
   Example: `icm/trusted_reverse_proxy_2 = SUBJECT="CN=SCC, OU=BTP Scenarios, O=Trust Community, C=DE", ISSUER="CN=MyCompany CA, O=Trust Community, C=DE"`.
   - Kernel **< 7.53**: you **must** put a blank after each comma in SUBJECT/ISSUER, even though the CC UI shows them without blanks.
   - Kernel **≤ 7.42**: instead use `icm/HTTPS/trust_client_with_issuer` and `icm/HTTPS/trust_client_with_subject` (SAP note 2052899).
3. Ensure the `icm/server_port` in use has attribute `VCLIENT`=1 (request cert) or `2` (require cert); `0` prevents trust.
4. Save the profile, then restart ICM in `SMICM` (*Administration → ICM → Exit Hard → Global*). Verify via `SMICM` *Goto → Parameters → Display*.
> Do **not** use strict CRL mode (`CRCONFIG`) for profile `SSL_SERVER` with X.509 identity propagation. If an SAP Web Dispatcher fronts the ABAP system, apply the same trust parameters there and add the CC system cert to the Web Dispatcher server PSE trust list.

**M3 — ICF service logon method (transaction `SICF`):**
- To log on **via the short-lived certificate**: in the CC mapping (CC ≥ 2.15) select *Allow Principal Propagation*, principal type `X.509 Certificate`, and **System Certificate for Logon**; ensure the target ICF services allow *Logon Through SSL Certificate*.
- To keep **Basic Authentication** for some services: do **not** select *System Certificate for Logon*; in `SICF` → *Maintain Services*, open the service → *Logon Data* → *Alternative Logon Procedure* and list `Basic Authentication` before `Logon Through SSL Certificate`.
- (CC < 2.15: choose principal type `X.509 Certificate (general usage)` or `(strict usage)` accordingly.)

**M4 — Map the short-lived certificate subject to an ABAP user** (choose one):
- **Rule-based mapping (recommended, `CERTRULE`)** — for SAP NetWeaver ≥ 7.31:
  1. In `RZ10` set `login/certificate_mapping_rulebased = 1` (Change Value → `1` → Save; restart the system if dynamic parameters are disabled).
  2. In the Cloud Connector UI: *Configuration → On Premise → Principal Propagation → Subject Patterns* → **Add** a pattern → *Save* → select it → **Generate a sample certificate** (downloads to your machine).
  3. In SAPGUI open `CERTRULE` → **Import certificate** (the sample) → choose **Rule** to create explicit rule mappings → **Save**. (Requires CERTRULE authorizations; the imported sample cert itself is not persisted — it's just for the editor view.)
- **Manual mapping (older releases, `EXTID_DN`):**
  1. Open *Assignment of External ID to Users* (`EXTID_DN`) → edit mode.
  2. New entry: *External ID* = the certificate subject (e.g. `CN=P1234567890`), *User* = the ABAP user (e.g. `JOHNSMITH`).
  3. **Activate** → **Save**. Repeat per user.

For **RFC SNC** use an SNC PSE for the Cloud Connector instead of the system certificate. SAP docs: `configure-identity-propagation-for-https-a8bb87a`, `rule-based-mapping-of-certificates-4f8540f`, `configuring-identity-propagation-to-an-abap-system-6705cc3`, `set-up-trust-a4ee70f`.

### Step 7 — Create the destination (`PrincipalPropagation`, `OnPremise`)
See [[destination-subaccount-config]] (`destination-create-subaccount-destinations`).
```bash
curl -X POST "$DBASE/subaccountDestinations" \
  -H "Authorization: Bearer $DTOKEN" -H "Content-Type: application/json" \
  -d '{"Name":"s4-onprem","Type":"HTTP","URL":"https://vhcals4hcs:44300","ProxyType":"OnPremise","Authentication":"PrincipalPropagation","sap-client":"100"}'
```
- Add `"CloudConnectorLocationId":"<locId>"` **only if** the subaccount has more than one Cloud Connector.
- The service stores the `URL` scheme as `http://` for OnPremise — expected; the backend protocol is governed by the CC mapping (`HTTPS` here).

### Step 8 — Token exchange (developer/consumption)
To propagate the user, obtain a **user exchange token** (OAuth2 JWT Bearer grant) from the **Connectivity service** UAA, then call the Connectivity proxy with it.

Request (using Connectivity service `url` from `VCAP_SERVICES`):
```
POST https://<connectivity url>/oauth/token
Content-Type: application/x-www-form-urlencoded

client_id=<connectivity_client_id>
client_secret=<connectivity_client_secret>
grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer
token_format=jwt
response_type=token
assertion=<logged-in-user-JWT>
```
Response → `access_token` is the **user exchange token**. Recommended: send **one** header to the proxy:
```
Proxy-Authorization: Bearer <userExchangeAccessToken>
```
Backward-compatible alternative (two headers):
```
SAP-Connectivity-Authentication: Bearer <userToken>
Proxy-Authorization: Bearer <accessToken>
```
> **IAS proxy authorization**: user-exchange-token propagation is not supported; use the `SAP-Connectivity-Authentication` header instead.

Java: use the XSUAA `token-client` library's `userTokenFlow()` to obtain the `userExchangeAccessToken`.

---

## Scenario B — Cloud → Cloud (SAML / JWT Bearer)

### Step 1 — Establish the subaccount signing certificate
See [[destination-trust]] (`destination-generate-trust-certificate`). On a subaccount that never had a keypair, `GET /saml2Metadata/certificate` returns **404** until the first `POST` establishes it.
```bash
curl -X POST "$DBASE/saml2Metadata/certificate" -H "Authorization: Bearer $DTOKEN"
```

### Step 2 — Export subaccount SAML metadata (register with target)
```bash
curl -X GET "$DBASE/saml2Metadata" -H "Authorization: Bearer $DTOKEN"
```
Register the returned metadata / certificate with the target system's trust (e.g. SAP S/4HANA Cloud, SuccessFactors, another CF app).

### Step 3 — Manage trust on BTP
Configure the subaccount trust/IdP as needed — see [[btp-security]].

### Step 4 — Create the destination (`OAuth2SAMLBearerAssertion` / `OAuth2JWTBearer`)
See [[destination-subaccount-config]]. Typical SAML bearer destination fields:
```bash
curl -X POST "$DBASE/subaccountDestinations" \
  -H "Authorization: Bearer $DTOKEN" -H "Content-Type: application/json" \
  -d '{"Name":"s4hana-cloud","Type":"HTTP","URL":"https://my-s4.example.com","ProxyType":"Internet","Authentication":"OAuth2SAMLBearerAssertion","audience":"<target audience>","authnContextClassRef":"urn:oasis:names:tc:SAML:2.0:ac:classes:PreviousSession","clientKey":"<oauth client id>","tokenServiceURL":"<target oauth token url>","tokenServiceUser":"<user>","tokenServicePassword":"<secret>","nameIdFormat":"urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress"}'
```
Exact required properties depend on the target system — see the SAP docs use-case pages (`saml-bearer-assertion-flow-from-the-cloud-foundry-environment-to-sap-s-4hana-cloud-9af03a0`, `...-successfactors-67a3b83`, `...-between-cloud-foundry-applications-8ebf60c`).

### Step 5 — Consumption
The application retrieves the destination; the Destination service signs the SAML assertion with the subaccount private key, exchanges it at the target's OAuth token service, and returns the destination + access token to the app.

---

## Verification checklist
- CC trust: `cc-get-trust-idps` shows the IdP with `trusted:true`.
- CC certs: `cc-get-pp-ca-cert` and `cc-get-system-cert` return the configured certificates.
- CC mapping: `cc-get-system-mapping` shows `authenticationMode:X509_GENERAL` (or restricted); resources list shows `/` with `exactMatchOnly:false`.
- Destination: `destination-get-subaccount-destination` shows `ProxyType:OnPremise`, `Authentication:PrincipalPropagation` (Scenario A) or the SAML bearer fields (Scenario B).
- Cloud-to-cloud trust: `destination-get-trust-certificate` returns 200 (keypair exists).
- End-to-end: consume the destination as a real user and confirm the backend logs the propagated identity (not a technical/service user).
