# Cloud Foundry Push & Deploy — Reference

## cf-push
Deploys an application to Cloud Foundry. Reads `manifest.yml` from the current directory by default.
```bash
cf push <appName> [-b <buildpack>] [-c <command>] [-f <manifest>] [-i <instances>] [-k <disk>] [-l <logRateLimit>] [-m <memory>] [-p <path>] [-s <stack>] [-t <timeout>] [-u <health-check-type>] [--docker-image <image>] [--docker-username <user>] [--droplet <path>] [--endpoint <endpoint>] [--max-in-flight <num>] [--no-manifest] [--no-route] [--no-start] [--no-wait] [--random-route] [--strategy <canary|rolling|null>] [--task] [--var KEY=VALUE]... [--vars-file PATH]...
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | no | Name of the application. Overrides `name` in manifest. |
| `buildpack` | `-b` | no | Custom buildpack URL or name. Use `default` to reset. |
| `command` | `-c` | no | Startup command. Use `null` to reset to buildpack default. |
| `manifest` | `-f` | no | Path to manifest file (default: `manifest.yml`). |
| `instances` | `-i` | no | Number of instances to run. |
| `disk` | `-k` | no | Disk limit (e.g. `512M`, `1G`). |
| `logRateLimit` | `-l` | no | Log rate limit per second in bytes (e.g. `128B`, `4K`, `1M`). Use `-1` for unlimited. |
| `memory` | `-m` | no | Memory limit (e.g. `256M`, `1G`). |
| `path` | `-p` | no | Path to app directory or archive to upload. |
| `stack` | `-s` | no | Stack (OS image) to use for the app (e.g. `cflinuxfs4`). |
| `timeout` | `-t` | no | Seconds to wait for the app to start. |
| `healthCheckType` | `-u` | no | Health check type: `port`, `http`, or `process`. |
| `dockerImage` | `--docker-image` | no | Docker image to deploy (e.g. `registry/image:tag`). |
| `dockerUsername` | `--docker-username` | no | Docker registry username. Set password via `CF_DOCKER_PASSWORD`. |
| `droplet` | `--droplet` | no | Path to a droplet file to deploy. |
| `endpoint` | `--endpoint` | no | HTTP health check endpoint path (requires `-u http`). |
| `noManifest` | `--no-manifest` | no | Ignore any manifest file found in the current directory. |
| `noRoute` | `--no-route` | no | Do not map any routes to the app (use for workers/tasks). |
| `noStart` | `--no-start` | no | Stage the app but do not start it. |
| `noWait` | `--no-wait` | no | Do not wait for the push to complete; exit immediately. |
| `randomRoute` | `--random-route` | no | Generate a random route for the app. |
| `strategy` | `--strategy` | no | Deployment strategy: `canary`, `rolling`, or `null` to reset. |
| `maxInFlight` | `--max-in-flight` | no | Maximum number of instances actively starting at once (only with `--strategy`). |
| `task` | `--task` | no | Push the app as a task app (no web process started). |
| `var` | `--var` | no | Variable substitution (`KEY=VALUE`). Repeatable. |
| `varsFile` | `--vars-file` | no | Path to a YAML file of variable substitutions. Repeatable. |

## cf-cancel-deployment
Cancels an in-progress rolling deployment and rolls back to the previous version.
```bash
cf cancel-deployment <appName>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | Name of the application with the in-progress deployment. |

## cf-create-app-manifest
Generates a manifest YAML file from the current state of a running application.
```bash
cf create-app-manifest <appName> [-p <filePath>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | Name of the application. |
| `filePath` | `-p` | no | Path to write the manifest file (default: `<appName>_manifest.yml`). |

## cf-ssh
Opens an interactive SSH session to an application container, or runs a command inside it.
```bash
cf ssh <appName> [-i <instance>] [-c <command>] [-L [BIND_ADDRESS:]<localPort:remoteHost:remotePort>] [--disable-pseudo-tty | --force-pseudo-tty | --request-pseudo-tty] [-N] [--skip-host-validation]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | Name of the application. |
| `instance` | `-i` | no | Instance index to connect to (default: `0`). |
| `command` | `-c` | no | Command to run inside the container instead of an interactive shell. |
| `localForward` | `-L` | no | Local port forwarding spec: `localPort:remoteHost:remotePort`. |
| `disablePseudoTty` | `--disable-pseudo-tty`, `-T` | no | Disable pseudo-TTY allocation. |
| `forcePseudoTty` | `--force-pseudo-tty` | no | Force pseudo-TTY allocation even if stdin is not a TTY. |
| `requestPseudoTty` | `--request-pseudo-tty`, `-t` | no | Request a pseudo-TTY (default when stdin is a TTY). |
| `skipRemoteExecution` | `--skip-remote-execution`, `-N` | no | Do not execute a remote command (open tunnel only). |
| `skipHostValidation` | `--skip-host-validation`, `-k` | no | Skip host key validation. Not recommended. |

## cf-enable-ssh
Enables SSH access for an application.
```bash
cf enable-ssh <appName>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | Name of the application. |

## cf-disable-ssh
Disables SSH access for an application.
```bash
cf disable-ssh <appName>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | Name of the application. |

## cf-run-task
Runs a one-off task in the context of an application.
```bash
cf run-task <appName> [--command <command>] [-m <memory>] [-k <disk>] [--name <taskName>] [--process <processType>] [-w]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | Name of the application. |
| `command` | `--command`, `-c` | no | Shell command to execute as the task. Omit to use the `--process` template. |
| `memory` | `-m` | no | Memory limit for the task (e.g. `256M`, `1G`). |
| `disk` | `-k` | no | Disk limit for the task (e.g. `512M`, `1G`). |
| `taskName` | `--name` | no | Name to assign to the task. |
| `processType` | `--process` | no | Process type whose resource limits and command the task inherits. |
| `wait` | `--wait`, `-w` | no | Wait for the task to complete before exiting. |

## cf-tasks
Lists all tasks for an application.
```bash
cf tasks <appName>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | Name of the application. |

## cf-terminate-task
Cancels a running task.
```bash
cf terminate-task <appName> <taskId>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | Name of the application. |
| `taskId` | *(positional)* | yes | Sequence ID of the task to terminate (from `cf tasks`). |

## cf-set-health-check
Sets the health check type and configuration for an application.
```bash
cf set-health-check <appName> <http|port|process> [--endpoint <path>] [--invocation-timeout <seconds>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | Name of the application. |
| `healthCheckType` | *(positional)* | yes | Health check type: `http`, `port`, or `process`. |
| `endpoint` | `--endpoint` | no | HTTP endpoint path for health checks (requires type `http`, e.g. `/health`). |
| `invocationTimeout` | `--invocation-timeout` | no | Seconds the health check may take before timing out. |

## cf-get-health-check
Shows the health check configuration for an application.
```bash
cf get-health-check <appName>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | Name of the application. |

## cf-packages
Lists all packages (uploaded source/zip blobs) for an application.
```bash
cf packages <appName>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | Name of the application. |

## cf-droplets
Lists all droplets (staged build artefacts) for an application.
```bash
cf droplets <appName>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | Name of the application. |

## cf-set-droplet
Sets the active droplet for an application. Restart the app after to apply.
```bash
cf set-droplet <appName> <dropletGuid>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | Name of the application. |
| `dropletGuid` | *(positional)* | yes | GUID of the droplet to activate (from `cf droplets`). |

## cf-revisions
Lists all revisions of an application, including the active revision.
```bash
cf revisions <appName>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | Name of the application. |

---

> **MTA commands** (`cf deploy`, `cf bg-deploy`, `cf undeploy`, `cf mta`, `cf mtas`, `cf mta-ops`, `cf dmol`, `cf purge-mta-config`) have moved to [cf-mta-deploy/reference.md](../cf-mta-deploy/references/REFERENCE.md).
