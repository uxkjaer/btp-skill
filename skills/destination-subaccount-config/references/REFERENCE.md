# Destination Subaccount Configuration — Reference

All URLs use the base `https://destination-configuration.cfapps.{region}/destination-configuration/v1/`. Replace `{region}` with e.g. `eu10.hana.ondemand.com`. Every call requires `Authorization: Bearer <token>` (obtain via `destination-get-oauth-token` in [[destination-lookup]]).

Common pagination query params (list operations): `$page` (int ≥1), `$pageSize` (int 1–1000), `$pageCount` (bool, return total page count), `$entityCount` (bool, return total entity count).

## destination-list-subaccount-destinations
List destinations on the subaccount level.
```bash
curl -X GET "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountDestinations" \
  -H "Authorization: Bearer <token>" -H "Accept: application/json"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `filter` | `$filter=` | no | Filter expression (in-list, starts-with, ends-with, or modified-within condition). |
| `includeMetadata` | `$includeMetadata=` | no | Include metadata (e.g. `modification_time;etag`). |
| `select` | `$select=Name` | no | Select mode — retrieve only destination names. |
| `page`/`pageSize`/`pageCount`/`entityCount` | query | no | Pagination (see above). |

## destination-create-subaccount-destinations
Create one or many destinations.
```bash
curl -X POST "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountDestinations" \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"Name":"my-api","Type":"HTTP","URL":"https://example.com","Authentication":"NoAuthentication","ProxyType":"Internet"}'
```
| Param | Required | Description |
|---|---|---|
| `destination` | one of these | Single destination config to create. |
| `destinations` | one of these | Array of destination configs for BULK CREATE in a single call. |

Each config: `Name` (string, required), `Type` (`HTTP`/`RFC`/`MAIL`/`LDAP`, required), plus any additional destination properties (`URL`, `Authentication`, `ProxyType`, …). Either `destination` or `destinations` must be provided.

## destination-update-subaccount-destinations
Update one or many destinations (same body shape as create).
```bash
curl -X PUT "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountDestinations" \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"Name":"my-api","Type":"HTTP","URL":"https://new.example.com"}'
```
| Param | Required | Description |
|---|---|---|
| `destination` | one of these | Single destination config to update. |
| `destinations` | one of these | Array for BULK UPDATE in a single call. |

## destination-delete-subaccount-destinations
Bulk-delete destinations matching a filter.
```bash
curl -X DELETE "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountDestinations?\$filter=<expr>" \
  -H "Authorization: Bearer <token>"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `filter` | `$filter=` | yes | Filter expression specifying which destinations to delete (in-list condition required). |

## destination-get-subaccount-destination
Get a single destination by name.
```bash
curl -X GET "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountDestinations/{destinationName}" \
  -H "Authorization: Bearer <token>" -H "Accept: application/json"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `destinationName` | path | yes | Destination name. |
| `ifNoneMatch` | `If-None-Match` header | no | ETag for conditional requests. |
| `ifMatch` | `If-Match` header | no | ETag for conditional requests. |

## destination-delete-subaccount-destination
Delete a single destination by name.
```bash
curl -X DELETE "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountDestinations/{destinationName}" \
  -H "Authorization: Bearer <token>"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `destinationName` | path | yes | Destination name. |

## destination-list-subaccount-fragments
List destination fragments.
```bash
curl -X GET "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountDestinationFragments" \
  -H "Authorization: Bearer <token>"
```
No parameters.

## destination-create-subaccount-fragment
Create a fragment.
```bash
curl -X POST "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountDestinationFragments" \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"FragmentName":"my-fragment", ...}'
```
| Param | Required | Description |
|---|---|---|
| `FragmentName` | yes | Name of the fragment configuration. |
| *(additional)* | no | Any extra fragment properties (passthrough). |

## destination-update-subaccount-fragment
Update a fragment (same body shape as create).
```bash
curl -X PUT "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountDestinationFragments" \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"FragmentName":"my-fragment", ...}'
```
| Param | Required | Description |
|---|---|---|
| `FragmentName` | yes | Name of the fragment configuration. |
| *(additional)* | no | Any extra fragment properties (passthrough). |

## destination-get-subaccount-fragment
Get a single fragment by name.
```bash
curl -X GET "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountDestinationFragments/{fragmentName}" \
  -H "Authorization: Bearer <token>"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `fragmentName` | path | yes | Fragment name. |

## destination-delete-subaccount-fragment
Delete a fragment by name.
```bash
curl -X DELETE "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountDestinationFragments/{fragmentName}" \
  -H "Authorization: Bearer <token>"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `fragmentName` | path | yes | Fragment name. |

## destination-list-subaccount-certificates
List certificates.
```bash
curl -X GET "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountCertificates" \
  -H "Authorization: Bearer <token>"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `filter` | `$filter=` | no | Filter expression (in-list condition). |
| `select` | `$select=Name` | no | Select mode — retrieve only certificate names. |
| `page`/`pageSize`/`pageCount`/`entityCount` | query | no | Pagination (see top). |

## destination-create-subaccount-certificates
Upload or generate certificates.
```bash
# Upload existing keystore/certificate
curl -X POST "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountCertificates" \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"Name":"my-cert.pem","Content":"<base64>"}'

# Generate a new certificate
curl -X POST "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountCertificates" \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"Name":"gen-cert","Attributes":{"CN":"my.cn","Validity":{"TimeUnit":"YEARS","Value":1},"AutomaticRenew":true}}'
```
Provide exactly one of:
| Param | Description |
|---|---|
| `certificate` | Single certificate to upload: `Name` (req), `Type` (opt), `Content` (base64 keystore/cert binary, req). |
| `certificates` | Array of certificates to upload (same shape). |
| `attributes` | Certificate generation object (see schema below). |

**Certificate generation (`attributes`) schema:**
- `Name` (req) — name of the certificate.
- `Type` (opt) — `PEM` or null.
- `Attributes` (req):
  - `CN` (req) — certificate common name.
  - `CSR` (opt) — certificate signing request (base64 encoded PEM).
  - `Validity` (req) — `{ TimeUnit: DAYS|MONTHS|YEARS, Value: <int> }`.
  - `AutomaticRenew` (opt, bool) — auto-renew when close to expiring.
  - `Password` (opt) — password protecting the generated private key/keystore.

## destination-update-subaccount-certificates
Update or (re)generate certificates (same body shape as create).
```bash
curl -X PUT "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountCertificates" \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"Name":"my-cert.pem","Content":"<base64>"}'
```
Provide exactly one of `certificate`, `certificates`, or `attributes` (see create above).

## destination-delete-subaccount-certificates
Bulk-delete certificates matching a filter.
```bash
curl -X DELETE "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountCertificates?\$filter=<expr>" \
  -H "Authorization: Bearer <token>"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `filter` | `$filter=` | yes | Filter expression specifying which certificates to delete (in-list condition required). |

## destination-get-subaccount-certificate
Get a single certificate by name.
```bash
curl -X GET "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountCertificates/{certificateName}" \
  -H "Authorization: Bearer <token>"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `certificateName` | path | yes | Certificate name. |
| `ifNoneMatch` | `If-None-Match` header | no | ETag for conditional requests. |
| `ifMatch` | `If-Match` header | no | ETag for conditional requests. |

## destination-delete-subaccount-certificate
Delete a single certificate by name.
```bash
curl -X DELETE "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountCertificates/{certificateName}" \
  -H "Authorization: Bearer <token>"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `certificateName` | path | yes | Certificate name. |

## destination-get-subaccount-certificate-public-keys
Get a certificate's public keys.
```bash
curl -X GET "https://destination-configuration.cfapps.{region}/destination-configuration/v1/subaccountCertificates/{certificateName}/publicKeys" \
  -H "Authorization: Bearer <token>"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `certificateName` | path | yes | Certificate name on subaccount level. |
| `ifNoneMatch` | `If-None-Match` header | no | ETag for conditional requests. |
| `ifMatch` | `If-Match` header | no | ETag for conditional requests. |

## destination-patch-subaccount-destination
Partially update a destination (only the supplied fields are changed).
```bash
curl -X PATCH "$BASE/subaccountDestinations" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"Name":"my-api","URL":"https://new.example.com"}'
```
| Param | Required | Description |
|---|---|---|
| `destination` | one of these | Single destination patch object. `Name` (req) plus any fields to update. |
| `destinations` | one of these | Array of destination patch objects for BULK PATCH. |

## destination-patch-subaccount-fragment
Partially update a fragment (only the supplied fields are changed).
```bash
curl -X PATCH "$BASE/subaccountDestinationFragments" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"FragmentName":"my-fragment","URL":"https://new.example.com"}'
```
| Param | Required | Description |
|---|---|---|
| `FragmentName` | yes | Name of the fragment configuration. |
| *(additional)* | no | Any fragment properties to partially update (passthrough). |

## destination-get-subaccount-destination-labels
Get labels for a destination.
```bash
curl -X GET "$BASE/subaccountDestinations/my-api/labels" \
  -H "Authorization: Bearer $TOKEN"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `name` | path | yes | Destination name. |

## destination-put-subaccount-destination-labels
Replace all labels on a destination. Body is a JSON **array** of `{"key","values"}` objects.
```bash
curl -X PUT "$BASE/subaccountDestinations/my-api/labels" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '[{"key":"env","values":["prod"]},{"key":"team","values":["api"]}]'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `name` | path | yes | Destination name. |
| body | request body | yes | JSON array of `{"key": "<labelKey>", "values": ["<v1>", ...]}` objects. Replaces all existing labels. |

## destination-patch-subaccount-destination-labels
Add or remove individual labels on a destination. Body is `{"action": "ADD"|"DELETE", "labels": [...]}`.
```bash
# Add a label
curl -X PATCH "$BASE/subaccountDestinations/my-api/labels" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"action":"ADD","labels":[{"key":"env","values":["staging"]}]}'

# Remove a label
curl -X PATCH "$BASE/subaccountDestinations/my-api/labels" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"action":"DELETE","labels":[{"key":"team","values":["api"]}]}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `name` | path | yes | Destination name. |
| `action` | body | yes | `ADD` or `DELETE`. |
| `labels` | body | yes | Array of `{"key": "<labelKey>", "values": [...]}` objects to add or remove. |

## destination-get-subaccount-fragment-labels
Get labels for a destination fragment.
```bash
curl -X GET "$BASE/subaccountDestinationFragments/my-fragment/labels" \
  -H "Authorization: Bearer $TOKEN"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `name` | path | yes | Fragment name. |

## destination-put-subaccount-fragment-labels
Replace all labels on a destination fragment. Body is a JSON **array** of `{"key","values"}` objects.
```bash
curl -X PUT "$BASE/subaccountDestinationFragments/my-fragment/labels" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '[{"key":"env","values":["prod"]},{"key":"team","values":["api"]}]'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `name` | path | yes | Fragment name. |
| body | request body | yes | JSON array of `{"key": "<labelKey>", "values": ["<v1>", ...]}` objects. Replaces all existing labels. |

## destination-patch-subaccount-fragment-labels
Add or remove individual labels on a destination fragment. Body is `{"action": "ADD"|"DELETE", "labels": [...]}`.
```bash
# Add a label
curl -X PATCH "$BASE/subaccountDestinationFragments/my-fragment/labels" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"action":"ADD","labels":[{"key":"env","values":["staging"]}]}'

# Remove a label
curl -X PATCH "$BASE/subaccountDestinationFragments/my-fragment/labels" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"action":"DELETE","labels":[{"key":"team","values":["api"]}]}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `name` | path | yes | Fragment name. |
| `action` | body | yes | `ADD` or `DELETE`. |
| `labels` | body | yes | Array of `{"key": "<labelKey>", "values": [...]}` objects to add or remove. |

## destination-get-subaccount-certificate-labels
Get labels for a certificate.
```bash
curl -X GET "$BASE/subaccountCertificates/my-cert/labels" \
  -H "Authorization: Bearer $TOKEN"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `name` | path | yes | Certificate name. |

## destination-put-subaccount-certificate-labels
Replace all labels on a certificate. Body is a JSON **array** of `{"key","values"}` objects.
```bash
curl -X PUT "$BASE/subaccountCertificates/my-cert/labels" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '[{"key":"env","values":["prod"]},{"key":"team","values":["api"]}]'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `name` | path | yes | Certificate name. |
| body | request body | yes | JSON array of `{"key": "<labelKey>", "values": ["<v1>", ...]}` objects. Replaces all existing labels. |

## destination-patch-subaccount-certificate-labels
Add or remove individual labels on a certificate. Body is `{"action": "ADD"|"DELETE", "labels": [...]}`.
```bash
# Add a label
curl -X PATCH "$BASE/subaccountCertificates/my-cert/labels" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"action":"ADD","labels":[{"key":"env","values":["staging"]}]}'

# Remove a label
curl -X PATCH "$BASE/subaccountCertificates/my-cert/labels" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"action":"DELETE","labels":[{"key":"team","values":["api"]}]}'
```
| Param | Where | Required | Description |
|---|---|---|---|
| `name` | path | yes | Certificate name. |
| `action` | body | yes | `ADD` or `DELETE`. |
| `labels` | body | yes | Array of `{"key": "<labelKey>", "values": [...]}` objects to add or remove. |
