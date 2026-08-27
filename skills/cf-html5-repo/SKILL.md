---
name: cf-html5-repo
description: Use when inspecting, uploading, downloading, or deleting HTML5 applications in the SAP HTML5 Application Repository via the CF HTML5 CLI plugin (html5-list, html5-info, html5-get, html5-push, html5-delete).
---

# Cloud Foundry HTML5 Application Repository CLI Plugin

## Overview
Covers the CF HTML5 Applications Repository CLI plugin commands: listing HTML5 applications, inspecting app-host service instances, downloading application files, uploading applications to the repository, and deleting app-host instances. The plugin operates against the `html5-apps-repo` service.

**Plugin installation:**
```bash
cf install-plugin -r CF-Community "html5-plugin"
# or install from GitHub releases:
cf install-plugin -f https://github.com/SAP/cf-html5-apps-repo-cli-plugin/releases/latest/download/cf-html5-apps-repo-cli-plugin.darwin.amd64
```

## Prerequisites
- Connected and targeting an org + space — see [[cf-cli-foundation]].
- The `html5-plugin` CF CLI plugin must be installed.
- An `html5-apps-repo` service instance (plan `app-host` or `app-runtime`) must exist in the space.

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `html5-list` | `cf html5-list` | List HTML5 applications in the current space |
| `html5-list-files` | `cf html5-list <appName> [<appVersion>]` | List files of a specific HTML5 application |
| `html5-list-dest` | `cf html5-list -d -u` | List HTML5 apps exposed via subaccount-level destinations (with URLs) |
| `html5-list-dest-inst` | `cf html5-list -di <destSvcInst> -u` | List HTML5 apps exposed via instance-level destinations (with URLs) |
| `html5-list-app` | `cf html5-list -a <cfAppName> -u` | List HTML5 apps bound to a CF app (with URLs) |
| `html5-info` | `cf html5-info` | Show size limit and status of app-host service instances |
| `html5-get` | `cf html5-get <appName>[/<filePath>]` | Download a single file from an HTML5 application |
| `html5-get-app` | `cf html5-get <appName> [<APP_HOST_ID>|-n <appHostName>]` | Download all files of an HTML5 application |
| `html5-push` | `cf html5-push [<path>...]` | Push HTML5 application(s) to the repository |
| `html5-delete` | `cf html5-delete <appHostGuid>` | Delete an app-host service instance and its content |

## Common workflows

**List all HTML5 apps in the space:**
```bash
cf html5-list
```

**List files of a specific app (and version):**
```bash
cf html5-list myapp 1.0.0
```

**List HTML5 apps with clickable URLs (via destinations):**
```bash
cf html5-list -d -u                          # subaccount-level destinations
cf html5-list -di my-dest-service -u         # instance-level destinations
cf html5-list -a my-approuter -u             # apps bound to an approuter
cf html5-list -a my-approuter -u -rt launchpad  # use launchpad runtime for URLs
```

**Inspect app-host service instances:**
```bash
cf html5-info                       # all app-hosts in the space
cf html5-info <appHostGuid>         # specific app-host
```

**Download HTML5 application files:**
```bash
cf html5-get myapp/index.html                # single file
cf html5-get myapp                           # whole application
cf html5-get myapp <appHostGuid>             # specific app-host (positional GUID)
cf html5-get myapp -n my-app-host            # specific app-host by name
cf html5-get myapp -o ./output               # download to directory
```

**Push HTML5 applications:**
```bash
cf html5-push                                # push all subdirs of cwd
cf html5-push ./dist/myapp                   # push specific directory
cf html5-push -n my-app-host                 # push to named app-host
cf html5-push -s my-app-host-instance        # push to specific service instance
cf html5-push -r                             # redeploy (reuse existing app-host)
```

**Delete app-host service instance:**
```bash
cf html5-delete <appHostGuid>
cf html5-delete -n "my-prefix*"              # delete by name prefix (wildcard)
```

## Notes & gotchas
- `html5-list` without flags lists apps from all app-host service instances in the current space.
- The `-d` flag looks through **subaccount-level** destinations; `-di` looks through **service-instance-level** destinations.
- The `-u` flag shows conventional URLs for applications; requires `-d`, `-di`, or `-a`.
- The `-rt` flag sets the runtime for URL generation; default is `cpp`, use `launchpad` for Launchpad URLs.
- `html5-push` without arguments pushes all direct subdirectories of the current working directory.
- Each subdirectory pushed must contain a `manifest.json` with `sap.app.id` and `sap.app.applicationVersion.version`.
- `html5-push -s` generates the `html5-apps-repo` custom property in the service instance for destination consumption.
- For MTA-based deployments of HTML5 apps, see [[cf-mta-deploy]].
- Source: [SAP/cf-html5-apps-repo-cli-plugin](https://github.com/SAP/cf-html5-apps-repo-cli-plugin)

See `references/REFERENCE.md` for complete parameters and examples.
