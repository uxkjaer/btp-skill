# Cloud Foundry Services — Reference

## cf-marketplace
Lists available services in the marketplace.
```bash
cf marketplace [-e <service>] [-b <broker>] [--no-plans]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `service` | `-e` | no | Show plan details for a particular service offering. |
| `broker` | `-b` | no | Only show details for a particular service broker. |
| `noPlans` | `--no-plans` | no | Hide plan information for service offerings. |

## cf-service-access
Shows service access settings.
```bash
cf service-access [-b <broker>] [-e <service>] [-o <org>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `broker` | `-b` | no | Access for plans of a particular broker. |
| `service` | `-e` | no | Access for plans of a particular service offering. |
| `org` | `-o` | no | Plans accessible by a particular organization. |

## cf-services
Lists all service instances in the targeted space.
```bash
cf services [--no-apps]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `noApps` | `--no-apps` | no | Do not retrieve bound apps information. |

## cf-service
Shows detailed information about a service instance.
```bash
cf service <serviceInstance> [--guid] [--params]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `serviceInstance` | *(positional)* | yes | The name of the service instance. |
| `guid` | `--guid` | no | Display the service instance GUID. |
| `params` | `--params` | no | Retrieve and display the service instance's parameters. |

## cf-create-service
Creates a service instance.
```bash
cf create-service <service> <plan> <serviceInstance> [-b <broker>] [-c <json>] [-t <tags>] [--wait]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `service` | *(positional)* | yes | The service offering name. |
| `plan` | *(positional)* | yes | The service plan name. |
| `serviceInstance` | *(positional)* | yes | The name for the new service instance. |
| `broker` | `-b` | no | The service broker name. |
| `parameters` | `-c` | no | Valid JSON object containing service-specific configuration parameters. |
| `tags` | `-t` | no | User provided tags. |
| `wait` | `--wait` | no | Wait for the operation to complete. |

## cf-update-service
Updates a service instance.
```bash
cf update-service <serviceInstance> [-c <json>] [-p <plan>] [-t <tags>] [--wait]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `serviceInstance` | *(positional)* | yes | The name of the service instance to update. |
| `parameters` | `-c` | no | Valid JSON object containing service-specific configuration parameters. |
| `plan` | `-p` | no | The new service plan. |
| `tags` | `-t` | no | User provided tags. |
| `wait` | `--wait` | no | Wait for the operation to complete. |

## cf-delete-service
Deletes a service instance.
```bash
cf delete-service <serviceInstance> [-f] [--wait]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `serviceInstance` | *(positional)* | yes | The name of the service instance to delete. |
| `force` | `-f` | no | Force deletion without confirmation. |
| `wait` | `--wait` | no | Wait for the operation to complete. |

## cf-rename-service
Renames a service instance.
```bash
cf rename-service <serviceInstance> <newServiceInstance>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `serviceInstance` | *(positional)* | yes | The current name of the service instance. |
| `newServiceInstance` | *(positional)* | yes | The new name for the service instance. |

## cf-bind-service
Binds a service instance to an application.
```bash
cf bind-service <appName> <serviceInstance> [-c <json>] [--binding-name <name>] [--wait]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |
| `serviceInstance` | *(positional)* | yes | The name of the service instance. |
| `parameters` | `-c` | no | Valid JSON object containing service-specific configuration parameters. |
| `bindingName` | `--binding-name` | no | Name to expose service instance to app process with. |
| `wait` | `--wait` | no | Wait for the operation to complete. |

## cf-unbind-service
Unbinds a service instance from an application.
```bash
cf unbind-service <appName> <serviceInstance> [--wait]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `appName` | *(positional)* | yes | The name of the application. |
| `serviceInstance` | *(positional)* | yes | The name of the service instance. |
| `wait` | `--wait` | no | Wait for the operation to complete. |

## cf-service-keys
Lists all service keys for a service instance.
```bash
cf service-keys <serviceInstance>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `serviceInstance` | *(positional)* | yes | The name of the service instance. |

## cf-service-key
Shows details of a service key (includes credentials).
```bash
cf service-key <serviceInstance> <serviceKey> [--guid]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `serviceInstance` | *(positional)* | yes | The name of the service instance. |
| `serviceKey` | *(positional)* | yes | The name of the service key. |
| `guid` | `--guid` | no | Display the service key GUID. |

## cf-create-service-key
Creates a service key for a service instance.
```bash
cf create-service-key <serviceInstance> <serviceKey> [-c <json>] [--wait]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `serviceInstance` | *(positional)* | yes | The name of the service instance. |
| `serviceKey` | *(positional)* | yes | The name of the service key. |
| `parameters` | `-c` | no | Valid JSON object containing service-specific configuration parameters. |
| `wait` | `--wait` | no | Wait for the operation to complete. |

## cf-delete-service-key
Deletes a service key.
```bash
cf delete-service-key <serviceInstance> <serviceKey> [-f] [--wait]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `serviceInstance` | *(positional)* | yes | The name of the service instance. |
| `serviceKey` | *(positional)* | yes | The name of the service key to delete. |
| `force` | `-f` | no | Force deletion without confirmation. |
| `wait` | `--wait` | no | Wait for the operation to complete. |

## cf-cups
Creates a user-provided service instance (for external services not in the marketplace).
```bash
cf create-user-provided-service <serviceInstance> [-p <credentials>] [-l <syslogDrainUrl>] [-r <routeServiceUrl>] [-t <tags>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `serviceInstance` | *(positional)* | yes | Name for the new user-provided service. |
| `credentials` | `-p` | no | Credentials as JSON object or comma-separated list of keys (prompts for values). |
| `syslogDrainUrl` | `-l` | no | URL to which logs are drained. |
| `routeServiceUrl` | `-r` | no | URL to which requests for bound routes are forwarded. |
| `tags` | `-t` | no | Comma-separated tags. |

Alias: `cups`

## cf-uups
Updates a user-provided service instance.
```bash
cf update-user-provided-service <serviceInstance> [-p <credentials>] [-l <syslogDrainUrl>] [-r <routeServiceUrl>] [-t <tags>]
```
Alias: `uups`

## cf-share-service
Shares a service instance to another space.
```bash
cf share-service <serviceInstance> -s <space> [-o <org>]
```

## cf-unshare-service
Unshares a service instance from another space.
```bash
cf unshare-service <serviceInstance> -s <space> [-o <org>] [-f]
```

## cf-bind-route-service
Binds a route service to a route.
```bash
cf bind-route-service <domain> [--hostname <host>] [--path <path>] <serviceInstance> [-c <json>] [--wait]
```

## cf-unbind-route-service
Unbinds a route service from a route.
```bash
cf unbind-route-service <domain> [--hostname <host>] [--path <path>] <serviceInstance> [-f] [--wait]
```

## cf-enable-service-access
Enables access to a service or plan for orgs.
```bash
cf enable-service-access <service> [-b <broker>] [-o <org>] [-p <plan>]
```

## cf-disable-service-access
Disables access to a service or plan for orgs.
```bash
cf disable-service-access <service> [-b <broker>] [-o <org>] [-p <plan>]
```
