# Cloud Foundry HTML5 Application Repository CLI Plugin — Reference

## html5-list
Lists HTML5 applications in the current space, or file paths for a specific application.
```bash
cf html5-list [APP_NAME] [APP_VERSION] [APP_HOST_ID|-n APP_HOST_NAME] [-d|-di DEST_SVC_INST|-a CF_APP_NAME [-rt RUNTIME] [-u]]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `APP_NAME` | *(positional)* | no | Name of the HTML5 application to list files for. |
| `APP_VERSION` | *(positional)* | no | Version of the HTML5 application (requires `APP_NAME`). |
| `APP_HOST_ID` | *(positional)* | no | GUID of the app-host service instance. |
| `appHostName` | `-n` | no | Name of the app-host service instance (alternative to GUID). |
| `destinations` | `-d` | no | List HTML5 apps exposed via **subaccount-level** destinations with `sap.cloud.service` and `html5-apps-repo.app_host_id`. |
| `destSvcInst` | `-di` | no | List HTML5 apps exposed via **instance-level** destinations of the named destination service instance. Use `-di '*'` for all destination service instances. |
| `cfAppName` | `-a` | no | List HTML5 apps available via services bound to the named CF application. |
| `runtime` | `-rt` | no | Runtime for URL generation. Values: `cpp` (default), `launchpad`. |
| `urls` | `-u` | no | Show conventional URLs for applications. Requires `-d`, `-di`, or `-a`. |

**Examples:**
```bash
cf html5-list                                      # all apps in space
cf html5-list myapp                                # files of myapp (latest version)
cf html5-list myapp 2.0.0                          # files of myapp version 2.0.0
cf html5-list -n my-app-host                       # apps in named app-host
cf html5-list -d -u                                # apps via subaccount destinations + URLs
cf html5-list -di my-dest-srv -u                   # apps via instance destination + URLs
cf html5-list -di '*' -u                           # apps via all dest instances + URLs
cf html5-list -a my-approuter -u                   # apps bound to approuter + URLs
cf html5-list -a my-approuter -u -rt launchpad     # use launchpad runtime for URLs
```

## html5-info
Shows the size limit and status of app-host service instances in the current space.
```bash
cf html5-info [APP_HOST_ID|-n APP_HOST_NAME]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `APP_HOST_ID` | *(positional)* | no | GUID of a specific app-host service instance to inspect. |
| `appHostName` | `-n` | no | Name of the app-host service instance (alternative to GUID). |

**Examples:**
```bash
cf html5-info                                      # all app-hosts in space
cf html5-info 1234abcd-5678-efgh-ijkl-9012mnop     # specific app-host by GUID
cf html5-info -n my-app-host                       # specific app-host by name
```

## html5-get
Downloads content of HTML5 applications — a single file by path, or an entire application.
```bash
cf html5-get <APP_NAME>[/<FILE_PATH>] [APP_VERSION] [APP_HOST_ID|-n APP_HOST_NAME] [--out OUTPUT]
cf html5-get --all [APP_HOST_ID|-n APP_HOST_NAME] [--out OUTPUT_DIR]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `APP_NAME` | *(positional)* | yes¹ | Name of the HTML5 application. Append `/<filePath>` to download a single file. |
| `APP_VERSION` | *(positional)* | no | Version of the application (default: latest). |
| `APP_HOST_ID` | *(positional)* | no | GUID of the app-host service instance. |
| `appHostName` | `-n` | no | Name of the app-host service instance (alternative to GUID). |
| `out` | `--out`, `-o` | no | Output file (for single file) or output directory (for application). Default: stdout / cwd. |
| `all` | `--all` | no | Fetch all applications from the specified app-host. |

¹ `APP_NAME` or `--all` is required.

**Examples:**
```bash
cf html5-get myapp/index.html                      # single file
cf html5-get myapp                                 # all files of myapp (latest version)
cf html5-get myapp 2.0.0                           # all files of version 2.0.0
cf html5-get myapp <appHostGuid>                   # from specific app-host (positional GUID)
cf html5-get myapp -n my-app-host                  # from specific app-host by name
cf html5-get myapp -o ./downloads                  # download to directory
cf html5-get --all <appHostGuid>                   # all apps from a specific app-host
```

## html5-push
Pushes HTML5 applications to the HTML5 Application Repository service.
```bash
cf html5-push [-d|-di DEST_SVC_INST|-s SERVICE_INSTANCE] [-rt RUNTIME] [-r|-n APP_HOST_NAME] [PATH_TO_APP_FOLDER ...] [APP_HOST_ID]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `PATH_TO_APP_FOLDER` | *(positional)* | no | One or more paths to app directories to push. Default: all subdirs of cwd. |
| `APP_HOST_ID` | *(positional)* | no | GUID of existing app-host to push into. |
| `destinations` | `-d` | no | Create/update subaccount-level destinations for the pushed apps. |
| `destSvcInst` | `-di` | no | Create/update instance-level destinations in the named destination service instance. |
| `serviceInstance` | `-s` | no | Name of the `html5-apps-repo` app-host service instance to push to. |
| `runtime` | `-rt` | no | Runtime for the app. Values: `cpp` (default), `launchpad`. |
| `redeploy` | `-r` | no | Redeploy into the existing app-host (reuse the service instance). |
| `appHostName` | `-n` | no | Name of the app-host service instance to push to. |

**Each application directory must contain a `manifest.json`:**
```json
{
  "sap.app": {
    "id": "com.example.myapp",
    "applicationVersion": {
      "version": "1.0.0"
    }
  }
}
```

**Examples:**
```bash
cf html5-push                                      # push all subdirs of cwd
cf html5-push ./dist/app1 ./dist/app2              # push specific directories
cf html5-push -n my-app-host                       # push to named app-host
cf html5-push -s my-app-host-instance              # push to named service instance
cf html5-push -r                                   # redeploy into existing app-host
cf html5-push -s my-svc -rt launchpad              # push with launchpad runtime
```

## html5-delete
Deletes an app-host service instance and its HTML5 application content from the repository.
```bash
cf html5-delete <APP_HOST_ID|-n APP_HOST_NAME>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `APP_HOST_ID` | *(positional)* | no | GUID of the app-host service instance to delete. |
| `appHostName` | `-n` | no | Name (or name prefix with `*` wildcard) of the app-host to delete. |

**Examples:**
```bash
cf html5-delete 1234abcd-5678-efgh-ijkl-9012mnop   # delete by GUID
cf html5-delete -n my-app-host                      # delete by name
cf html5-delete -n "my-prefix*"                     # delete all matching prefix (wildcard)
```

> **Caution:** This permanently removes the app-host service instance and all HTML5 content stored in it. Always confirm with the user before running.
