# Cloud Foundry Applications — Reference

## cf-apps
Lists all applications in the targeted space.
```bash
cf apps [--labels <selector>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `labels` | `--labels` | no | Selector to filter apps by labels. |

## cf-app
Shows detailed information about an application.
```bash
cf app <appName> [--guid]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |
| `guid` | `--guid` | no | Display the application GUID. |

## cf-start
Starts an application.
```bash
cf start <appName>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |

## cf-stop
Stops an application.
```bash
cf stop <appName>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |

## cf-restart
Restarts an application.
```bash
cf restart <appName> [--strategy <rolling|canary>] [--max-in-flight <n>] [--no-wait]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |
| `strategy` | `--strategy` | no | Deployment strategy: `rolling`, `canary`, or `null`. |
| `maxInFlight` | `--max-in-flight` | no | Max instances restarted at once (requires `--strategy`). |
| `noWait` | `--no-wait` | no | Exit when the first instance is healthy. |

## cf-restage
Restages an application (re-runs the staging process).
```bash
cf restage <appName> [--strategy <rolling|canary>] [--max-in-flight <n>] [--no-wait]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |
| `strategy` | `--strategy` | no | Deployment strategy: `rolling`, `canary`, or `null`. |
| `maxInFlight` | `--max-in-flight` | no | Max instances restaged at once (requires `--strategy`). |
| `noWait` | `--no-wait` | no | Exit when the first instance is healthy. |

## cf-delete
Deletes an application.
```bash
cf delete <appName> [-f] [-r]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application to delete. |
| `force` | `-f` | no | Force deletion without confirmation. |
| `deleteRoutes` | `-r` | no | Delete any mapped routes. |

## cf-rename
Renames an application.
```bash
cf rename <appName> <newAppName>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The current name of the application. |
| `newAppName` | *(positional)* | yes | The new name for the application. |

## cf-scale
Scales an application.
```bash
cf scale <appName> [--process <process>] [-i <instances>] [-k <disk>] [-m <memory>] [-l <log-rate>] [-f]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |
| `process` | `--process` | no | App process to scale (default: `web`). |
| `instances` | `-i` | no | Number of instances. |
| `disk` | `-k` | no | Disk limit (e.g. `1G`, `512M`). |
| `memory` | `-m` | no | Memory limit (e.g. `1G`, `512M`). |
| `logRateLimit` | `-l` | no | Log rate limit per second (e.g. `128B`, `4K`, `1M`; `-l=-1` for unlimited). |
| `force` | `-f` | no | Force restart of app without prompt. |
