# Cloud Foundry Diagnostics — Reference

## cf-help
Shows help information for cf CLI commands.
```bash
cf help [<command>] [-a]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `command` | *(positional)* | no | Show help for a specific command. |
| `all` | `-a` | no | Show help for all commands. |

## cf-version
Shows the version of the cf CLI.
```bash
cf version
```

## cf-curl
Executes a request to the Cloud Controller API.
```bash
cf curl <path> [-i] [-v] [-X <method>] [-H <header>]... [-d <json>] [--output <file>] [--fail]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `path` | *(positional)* | yes | The API path to request (must start with `/`, e.g. `/v3/apps`). |
| `includeHeaders` | `-i` | no | Include response headers in the output. |
| `verbose` | `-v` | no | Enable verbose output. |
| `request` | `-X` | no | HTTP method: `GET`, `POST`, `PUT`, `DELETE`, `PATCH`. |
| `header` | `-H` | no | One or more headers in `Name: value` form (repeatable). |
| `data` | `-d` | no | Request body — must be valid JSON. |
| `output` | `--output` | no | Write output to a file instead of stdout. |
| `fail` | `--fail` | no | Exit with non-zero code on HTTP error status. |

Example:
```bash
cf curl /v3/apps -X GET
cf curl /v3/spaces -X POST -d '{"name":"dev","relationships":{"organization":{"data":{"guid":"..."}}}}'
```

## cf-logs
Shows recent logs or tails logs for an application.
```bash
cf logs <appName> [--recent]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |
| `recent` | `--recent` | no | Show recent logs instead of tailing. |

## cf-events
Shows recent events for an application.
```bash
cf events <appName>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |

## cf-env
Shows all environment variables for an application.
```bash
cf env <appName>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |

## cf-set-env
Sets an environment variable for an application.
```bash
cf set-env <appName> <envVarName> <envVarValue>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |
| `envVarName` | *(positional)* | yes | The name of the environment variable. |
| `envVarValue` | *(positional)* | yes | The value of the environment variable. |

## cf-unset-env
Removes an environment variable from an application.
```bash
cf unset-env <appName> <envVarName>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |
| `envVarName` | *(positional)* | yes | The name of the environment variable to remove. |

## cf-routes
Lists all routes in the targeted space.
```bash
cf routes [--org-level] [--labels <selector>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `orgLevel` | `--org-level` | no | List all routes in the organization. |
| `labels` | `--labels` | no | Selector to filter routes by labels. |

## cf-map-route
Maps a route to an application.
```bash
cf map-route <appName> <domain> [--hostname <host>] [--path <path>] [--port <port>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |
| `domain` | *(positional)* | yes | The domain name. |
| `hostname` | `--hostname` | no | The hostname. |
| `path` | `--path` | no | The path. |
| `port` | `--port` | no | The port (for TCP routes). |

## cf-unmap-route
Unmaps a route from an application.
```bash
cf unmap-route <appName> <domain> [--hostname <host>] [--path <path>] [--port <port>]
```
Parameters identical to `cf-map-route`.

## cf-buildpacks
Lists all available buildpacks.
```bash
cf buildpacks
```

## cf-stacks
Lists all available stacks.
```bash
cf stacks
```

## cf-quotas
Lists all organization quotas.
```bash
cf quotas
```

## cf-quota
Shows details of an organization quota.
```bash
cf quota <quota>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `quota` | *(positional)* | yes | The name of the quota. |

## cf-space-quotas
Lists all space quotas in the targeted organization.
```bash
cf space-quotas
```

## cf-space-quota
Shows details of a space quota.
```bash
cf space-quota <quota>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `quota` | *(positional)* | yes | The name of the space quota. |

## cf-create-route
Creates a route for a domain.
```bash
cf create-route <domain> [--hostname <host>] [--path <path>] [--port <port>]
```

## cf-delete-route
Deletes a route.
```bash
cf delete-route <domain> [--hostname <host>] [--path <path>] [-f]
```

## cf-check-route
Checks if a route exists.
```bash
cf check-route <domain> [--hostname <host>] [--path <path>]
```

## cf-delete-orphaned-routes
Deletes all routes that are not mapped to any app.
```bash
cf delete-orphaned-routes [-f]
```

## cf-domains
Lists all domains in the current org.
```bash
cf domains
```

## cf-create-private-domain
Creates a private domain for an org.
```bash
cf create-private-domain <org> <domain>
```

## cf-config
Sets CLI configuration values.
```bash
cf config [--async-timeout <minutes>] [--trace <true|false|path>] [--color <true|false>] [--locale <LOCALE|CLEAR>]
```

## cf-oauth-token
Prints the current OAuth access token (for use in scripts/curl).
```bash
cf oauth-token
```
