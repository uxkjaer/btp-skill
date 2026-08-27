# Cloud Foundry MTA Deployment (MultiApps CLI Plugin) — Reference

## cf-deploy
Deploys a new MTA or synchronizes changes to an existing one. Accepts an `.mtar` archive or a directory containing `mtad.yaml`.
```bash
cf deploy <MTA_ARCHIVE|DIRECTORY_PATH> [-e EXT_DESCRIPTOR[,...]]
  [-t TIMEOUT] [--version-rule VERSION_RULE] [-u URL] [-f] [--retries RETRIES]
  [--no-start] [--namespace NAMESPACE]
  [--apply-namespace-app-names true/false] [--apply-namespace-service-names true/false]
  [--apply-namespace-app-routes true/false] [--apply-namespace-as-suffix true/false]
  [--delete-services] [--delete-service-keys] [--delete-service-brokers]
  [--keep-files] [--no-restart-subscribed-apps]
  [--do-not-fail-on-missing-permissions] [--abort-on-error]
  [--strategy STRATEGY] [--skip-testing-phase] [--skip-idle-start]
  [--apps-start-timeout TIMEOUT] [--apps-stage-timeout TIMEOUT]
  [--apps-upload-timeout TIMEOUT] [--apps-task-execution-timeout TIMEOUT]
  [-m MODULE]... [-r RESOURCE]...
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `MTA_ARCHIVE` | *(positional)* | yes¹ | Path to the `.mtar` archive file. |
| `DIRECTORY_PATH` | *(positional)* | yes¹ | Path to a directory containing `mtad.yaml`. |
| `extDescriptor` | `-e` | no | Extension descriptor YAML file(s). Comma-separated for multiple. |
| `timeout` | `-t` | no | Maximum time (seconds) the service waits before starting the deployed app. |
| `versionRule` | `--version-rule` | no | Version rule: `HIGHER`, `SAME_HIGHER`, or `ALL` (default: `HIGHER`). |
| `url` | `-u` | no | Deployment service endpoint URL (auto-detected by default). |
| `force` | `-f` | no | Force deployment without confirmation. |
| `retries` | `--retries` | no | Number of retries for transient errors (default: 3). |
| `noStart` | `--no-start` | no | Deploy modules without starting them. |
| `namespace` | `--namespace` | no | Namespace for the MTA deployment. |
| `applyNamespaceAppNames` | `--apply-namespace-app-names` | no | Apply namespace to application names (`true`/`false`). |
| `applyNamespaceServiceNames` | `--apply-namespace-service-names` | no | Apply namespace to service names (`true`/`false`). |
| `applyNamespaceAppRoutes` | `--apply-namespace-app-routes` | no | Apply namespace to application routes (`true`/`false`). |
| `applyNamespaceAsSuffix` | `--apply-namespace-as-suffix` | no | Use namespace as suffix instead of prefix (`true`/`false`). |
| `deleteServices` | `--delete-services` | no | Delete services not defined in the new MTA descriptor. |
| `deleteServiceKeys` | `--delete-service-keys` | no | Delete service keys not defined in the new MTA descriptor. |
| `deleteServiceBrokers` | `--delete-service-brokers` | no | Delete service brokers registered by the MTA. |
| `keepFiles` | `--keep-files` | no | Keep uploaded files after deployment. |
| `noRestartSubscribedApps` | `--no-restart-subscribed-apps` | no | Do not restart apps subscribed to the MTA's services. |
| `doNotFailOnMissingPermissions` | `--do-not-fail-on-missing-permissions` | no | Continue deployment even without admin permissions for some operations. |
| `abortOnError` | `--abort-on-error` | no | Auto-abort on failure (process cannot be retried). |
| `strategy` | `--strategy` | no | Deployment strategy: `blue-green` for zero-downtime deployment. |
| `skipTestingPhase` | `--skip-testing-phase` | no | Skip the validation phase in blue-green deployment (auto-resume). |
| `skipIdleStart` | `--skip-idle-start` | no | Do not start idle (blue) instances during blue-green deployment. |
| `appsStartTimeout` | `--apps-start-timeout` | no | Timeout (seconds) for starting applications. |
| `appsStageTimeout` | `--apps-stage-timeout` | no | Timeout (seconds) for staging applications. |
| `appsUploadTimeout` | `--apps-upload-timeout` | no | Timeout (seconds) for uploading application bits. |
| `appsTaskExecutionTimeout` | `--apps-task-execution-timeout` | no | Timeout (seconds) for executing deploy tasks. |
| `module` | `-m` | no | Deploy only the named module. Repeatable for multiple modules. |
| `resource` | `-r` | no | Deploy only the named resource. Repeatable for multiple resources. |

¹ One of `MTA_ARCHIVE` or `DIRECTORY_PATH` is required. If omitted, the current directory is used.

## cf-deploy-action
Interacts with an active MTA deploy operation (monitor, retry, abort, resume).
```bash
cf deploy -i <OPERATION_ID> -a <ACTION>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `operationId` | `-i` | yes | ID of the MTA operation (from `cf mta-ops`). |
| `action` | `-a` | yes | Action: `abort`, `retry`, `resume`, or `monitor`. |

**Examples:**
```bash
cf deploy -i abc123-def456 -a monitor    # watch operation progress
cf deploy -i abc123-def456 -a retry      # retry a failed operation
cf deploy -i abc123-def456 -a abort      # abort an operation
cf deploy -i abc123-def456 -a resume     # resume (go live in blue-green)
```

## cf-bg-deploy
Deploys an MTA using the legacy blue-green (zero-downtime) deployment approach. Same flags as `cf deploy`.
```bash
cf bg-deploy <MTA_ARCHIVE> [-e EXT_DESCRIPTOR[,...]]
  [-t TIMEOUT] [--version-rule VERSION_RULE] [-u URL] [-f] [--retries RETRIES]
  [--no-start] [--namespace NAMESPACE]
  [--delete-services] [--delete-service-keys] [--delete-service-brokers]
  [--keep-files] [--no-restart-subscribed-apps] [--no-confirm]
  [--do-not-fail-on-missing-permissions] [--skip-idle-start]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `MTA_ARCHIVE` | *(positional)* | yes | Path to the `.mtar` archive file. |
| `noConfirm` | `--no-confirm` | no | Skip the validation phase pause (auto-resume to production). |

All other flags are identical to `cf deploy` — see above.

**Interaction with a bg-deploy operation:**
```bash
cf bg-deploy -i <OPERATION_ID> -a resume   # go live
cf bg-deploy -i <OPERATION_ID> -a abort    # rollback
```

> **Note:** SAP recommends using `cf deploy --strategy blue-green` over the legacy `cf bg-deploy` command.

## cf-undeploy
Removes a deployed MTA and optionally deletes its associated services, keys, and brokers.
```bash
cf undeploy <MTA_ID> [-u URL] [-f]
  [--delete-services] [--delete-service-keys] [--delete-service-brokers]
  [--no-restart-subscribed-apps] [--do-not-fail-on-missing-permissions]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `MTA_ID` | *(positional)* | yes | ID of the MTA to undeploy (from `cf mtas` or `mtad.yaml` ID field). |
| `url` | `-u` | no | Deployment service endpoint URL. |
| `force` | `-f` | no | Force undeployment without confirmation prompt. |
| `deleteServices` | `--delete-services` | no | Delete services created by the MTA. |
| `deleteServiceKeys` | `--delete-service-keys` | no | Delete service keys created by the MTA. |
| `deleteServiceBrokers` | `--delete-service-brokers` | no | Delete service brokers registered by the MTA. |
| `noRestartSubscribedApps` | `--no-restart-subscribed-apps` | no | Do not restart apps subscribed to the MTA's services. |
| `doNotFailOnMissingPermissions` | `--do-not-fail-on-missing-permissions` | no | Continue even without admin permissions for some operations. |

**Interaction with an undeploy operation:**
```bash
cf undeploy -i <OPERATION_ID> -a <ACTION>
```
Actions: `abort`, `retry`, `monitor`.

**Examples:**
```bash
cf undeploy my-mta                                                    # basic undeploy
cf undeploy my-mta -f --delete-services --delete-service-keys         # full cleanup
cf undeploy my-mta --delete-services --delete-service-keys --delete-service-brokers  # everything
```

## cf-mta
Displays health and status information for a specific deployed MTA.
```bash
cf mta <MTA_ID> [-u URL]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `MTA_ID` | *(positional)* | yes | ID of the MTA to inspect. |
| `url` | `-u` | no | Deployment service endpoint URL. |

**Example:**
```bash
cf mta my-mta-id
```
Returns: MTA ID, version, namespace, provided modules, services, and their status.

## cf-mtas
Lists all deployed MTAs in the targeted space.
```bash
cf mtas [-u URL]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `url` | `-u` | no | Deployment service endpoint URL. |

**Example:**
```bash
cf mtas
```
Returns: MTA IDs, versions, and namespaces for all deployed MTAs.

## cf-mta-ops
Lists MTA operations (active and recent) in the targeted space.
```bash
cf mta-ops [--mta MTA_ID] [-u URL] [--last NUM] [--all]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `mta` | `--mta` | no | Filter operations for a specific MTA ID. |
| `url` | `-u` | no | Deployment service endpoint URL. |
| `last` | `--last` | no | Show only the last N operations. |
| `all` | `--all` | no | Show all operations (including finished). |

**Examples:**
```bash
cf mta-ops                          # active operations
cf mta-ops --last 10                # last 10 operations
cf mta-ops --mta my-mta-id         # operations for specific MTA
cf mta-ops --all                    # all operations including finished
```

## cf-dmol (download-mta-op-logs)
Downloads the logs of an MTA operation.
```bash
cf download-mta-op-logs -i OPERATION_ID [-d DIRECTORY] [-u URL]
cf download-mta-op-logs --mta MTA_ID [--last NUM] [-d DIRECTORY] [-u URL]
```
Alias: `cf dmol`
| Param | Flag | Required | Description |
|---|---|---|---|
| `operationId` | `-i` | yes¹ | ID of the MTA operation (from `cf mta-ops`). |
| `mta` | `--mta` | yes¹ | MTA ID; downloads logs for all operations of that MTA. |
| `last` | `--last` | no | When using `--mta`, limit to the last N operations. |
| `directory` | `-d` | no | Directory to save logs to (default: current directory). |
| `url` | `-u` | no | Deployment service endpoint URL. |

¹ Either `-i OPERATION_ID` or `--mta MTA_ID` is required.

**Examples:**
```bash
cf dmol -i abc123-def456                # download logs for a specific operation
cf dmol -i abc123-def456 -d ./logs      # download to specific directory
cf dmol --mta my-mta-id                 # download logs for all operations of an MTA
cf dmol --mta my-mta-id --last 3        # last 3 operations for an MTA
```

## cf-purge-mta-config
Purges no longer valid configuration entries and subscriptions.
```bash
cf purge-mta-config [-u URL]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `url` | `-u` | no | Deployment service endpoint URL. |
| `force` | `-f` | no | Force purge without confirmation. |

**Example:**
```bash
cf purge-mta-config
cf purge-mta-config -f
```

> **Caution:** Use `purge-mta-config` only when configuration entries are orphaned/stale. This cannot be undone.
