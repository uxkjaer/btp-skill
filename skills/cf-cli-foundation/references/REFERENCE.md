# Cloud Foundry CLI Foundation — Reference

## cf-login
Logs you in to a Cloud Foundry environment on SAP BTP.
```bash
cf login -a <apiEndpoint> [-u <username>] [-p <password>] [-o <org>] [-s <space>] [--sso] [--sso-passcode <code>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `apiEndpoint` | `-a` | yes | The API endpoint URL (e.g. `https://api.cf.eu10.hana.ondemand.com` for the EU10 region). |
| `username` | `-u` | no | Your SAP BTP username. |
| `password` | `-p` | no | Your password. Not recommended for security reasons. |
| `org` | `-o` | no | The organization to target. |
| `space` | `-s` | no | The space to target. |
| `sso` | `--sso` | no | Use single sign-on for authentication. |
| `ssoPasscode` | `--sso-passcode` | no | One-time passcode for SSO authentication. |

Example:
```bash
cf login -a https://api.cf.eu10.hana.ondemand.com --sso -o my-org -s dev
```

## cf-logout
Logs you out from the current Cloud Foundry session.
```bash
cf logout
```

## cf-target
Sets or displays the target API endpoint, organization, and space.
```bash
cf target [-o <org>] [-s <space>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `org` | `-o` | no | The organization to target. |
| `space` | `-s` | no | The space to target. |

Run with no flags to display the current target.

## cf-api
Sets or displays the target API endpoint.
```bash
cf api [<apiUrl>] [--unset] [--skip-ssl-validation]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `apiUrl` | *(positional)* | no | The API endpoint URL to target. |
| `unset` | `--unset` | no | Remove the API endpoint from the configuration. |
| `skipSslValidation` | `--skip-ssl-validation` | no | Skip SSL certificate validation (not recommended for production). |

## cf-auth
Authenticates non-interactively (for scripts and CI/CD pipelines).
```bash
cf auth <username> <password> [--origin <idp>] [--client-credentials]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `username` | *(positional)* | yes | Username or client ID. |
| `password` | *(positional)* | yes | Password or client secret. |
| `origin` | `--origin` | no | Identity provider origin (e.g., `ldap`). |
| `clientCredentials` | `--client-credentials` | no | Use CF_USERNAME and CF_PASSWORD env vars for client credentials grant. |

Example (CI/CD):
```bash
cf auth "$CF_USERNAME" "$CF_PASSWORD"
```
