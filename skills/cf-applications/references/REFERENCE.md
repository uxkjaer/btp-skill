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
cf restart <appName>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |

## cf-restage
Restages an application (re-runs the staging process).
```bash
cf restage <appName> [--strategy rolling]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |
| `strategy` | `--strategy` | no | Deployment strategy (`rolling` or `null`). |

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
cf scale <appName> [-i <instances>] [-k <disk>] [-m <memory>] [-f]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |
| `instances` | `-i` | no | Number of instances. |
| `disk` | `-k` | no | Disk limit (e.g. `1G`, `512M`). |
| `memory` | `-m` | no | Memory limit (e.g. `1G`, `512M`). |
| `force` | `-f` | no | Force restart of app without prompt. |
