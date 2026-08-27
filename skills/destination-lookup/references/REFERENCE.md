# Destination Lookup — Reference

All URLs use the base `https://destination-configuration.cfapps.{region}/destination-configuration/`. Replace `{region}` with e.g. `eu10.hana.ondemand.com`. Every call needs `Authorization: Bearer <token>`.

## destination-find
Find a destination by name on all levels, returning the first match. Search priority: service instance level, then subaccount level.
```bash
curl -X GET "https://destination-configuration.cfapps.{region}/destination-configuration/v1/destinations/{name}" \
  -H "Authorization: Bearer <token>"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `name` | path | yes | Destination name. |
| `skipCredentials` | `?$skipCredentials=true` | no | Credentials are skipped in the returned configuration. |
| `skipTokenRetrieval` | `?$skipTokenRetrieval=true` | no | Skip auth-token retrieval; return only the configuration. |

## destination-consume
Consume a destination on the default "instance" level (v2 API).
```bash
curl -X GET "https://destination-configuration.cfapps.{region}/destination-configuration/v2/destinations/{name}" \
  -H "Authorization: Bearer <token>"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `name` | path | yes | Destination name. |
| `includeMetadata` | `?$includeMetadata=<v>` | no | Include metadata in the response (e.g. `owner`). |
| `skipCredentials` / `skipTokenRetrieval` | query | no | As above. |

## destination-consume-with-level
Consume a destination at a specific level (v2 API).
```bash
curl -X GET "https://destination-configuration.cfapps.{region}/destination-configuration/v2/destinations/{name}@{level}" \
  -H "Authorization: Bearer <token>"
```
| Param | Where | Required | Description |
|---|---|---|---|
| `name` | path | yes | Destination name. |
| `level` | path (`@level`) | yes | `provider_subaccount`, `provider_instance`, `subaccount`, or `instance`. |
| `includeMetadata` | query | no | Include metadata (e.g. `owner`). |
| `skipCredentials` / `skipTokenRetrieval` | query | no | As above. |

## Authentication-flow headers (find & consume)
Supply as needed for the destination's auth type:
| Header | Description |
|---|---|
| `X-user-token` | User JWT for auth types that require user information. |
| `X-subject-token` / `X-subject-token-type` | Subject token (+type) for OAuth2TokenExchange. |
| `X-actor-token` / `X-actor-token-type` | Actor token (+type) for OAuth2TokenExchange. |
| `X-samlAssertion` | SAML assertion for OAuth2SAMLBearerAssertion. |
| `X-refresh-token` | Refresh token for OAuth2RefreshToken. |
| `X-code` / `X-redirect-uri` / `X-code-verifier` | For OAuth2AuthorizationCode. |
| `X-tenant` | Tenant subdomain for OAuth2ClientCredentials. |
| `X-client-assertion` / `X-client-assertion-type` / `X-client-assertion-destination-name` | For OAuth2 client-assertion authentication. |
| `X-fragment-name` / `X-fragment-optional` | Override/extend destination properties with a fragment. |
| `X-chain-name` / `X-chain-var-<key>` | Destination chain name and chain variables (find only). |
| `If-None-Match` / `If-Match` | ETag conditional requests. |

## destination-get-oauth-token
Gets an OAuth token for Destination service operations. Call this when destination API calls return forbidden errors. Creates a destination service instance and key if they don't exist, then retrieves a token from the UAA endpoint.

Manual equivalent:
```bash
cf services
cf create-service destination lite destination-service --wait      # only if none exists
cf create-service-key destination-service destination-key --wait    # only if no key exists
cf service-key destination-service destination-key                  # read uaa.{url,clientid,clientsecret}
curl -s -X POST "<uaa.url>/oauth/token" -u '<clientid>:<clientsecret>' -d 'grant_type=client_credentials'
```
The response contains `access_token`, `token_type`, and `expires_in`. Use `Authorization: Bearer <access_token>`.
