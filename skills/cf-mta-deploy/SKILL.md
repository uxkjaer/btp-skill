---
name: cf-mta-deploy
description: Use when deploying, undeploying, or managing Multi-Target Applications (MTAs) in Cloud Foundry via the MultiApps CLI plugin — cf deploy, bg-deploy, undeploy, mta, mtas, mta-ops, dmol, purge-mta-config.
---

# Cloud Foundry MTA Deployment (MultiApps CLI Plugin)

## Overview
Covers the **MultiApps CF CLI plugin** commands for deploying, managing, and removing Multi-Target Applications (MTAs) on SAP BTP Cloud Foundry. Includes standard and blue-green deployments, operation management, log download, and configuration purge.

**Plugin installation:**
```bash
cf add-plugin-repo CF-Community https://plugins.cloudfoundry.org
cf install-plugin multiapps -f
```

**MTA Build Tool (prerequisite for building `.mtar` archives):**
```bash
npm install -g mbt
```

## Prerequisites
- Connected and targeting an org + space — see [[cf-cli-foundation]].
- The `multiapps` CF CLI plugin must be installed.
- For building MTAs: the `mbt` (Cloud MTA Build Tool) must be installed.

## Operations
| Operation | Command | Alias | Purpose |
|---|---|---|---|
| `cf-deploy` | `cf deploy <archive\|dir>` | | Deploy a new MTA or sync changes to an existing one |
| `cf-bg-deploy` | `cf bg-deploy <archive>` | | Blue-green (zero-downtime) MTA deployment |
| `cf-undeploy` | `cf undeploy <mtaId>` | | Undeploy (remove) an MTA |
| `cf-mta` | `cf mta <mtaId>` | | Display health and status of a deployed MTA |
| `cf-mtas` | `cf mtas` | | List all deployed MTAs |
| `cf-mta-ops` | `cf mta-ops` | | List active MTA operations |
| `cf-dmol` | `cf download-mta-op-logs` | `cf dmol` | Download logs of an MTA operation |
| `cf-purge-mta-config` | `cf purge-mta-config` | | Purge stale MTA configuration entries |
| `cf-deploy-action` | `cf deploy -i <opId> -a <action>` | | Interact with an active deploy operation (abort/retry/resume/monitor) |

## Common workflows

**Build and deploy an MTA:**
```bash
mbt build                                         # produces .mtar in mta_archives/
cf deploy mta_archives/my-app_1.0.0.mtar
# or deploy from project directory directly:
cf deploy ./
```

**Deploy with extension descriptor:**
```bash
cf deploy my-app_1.0.0.mtar -e production.mtaext
cf deploy my-app_1.0.0.mtar -e base.mtaext,prod.mtaext   # multiple extensions
```

**Blue-green (zero-downtime) deployment:**
```bash
cf deploy my-app_1.0.0.mtar --strategy blue-green
# During validation phase:
cf deploy -i <operationId> -a resume     # make idle version productive
cf deploy -i <operationId> -a abort      # rollback
```

**Legacy blue-green deployment:**
```bash
cf bg-deploy my-app_1.0.0.mtar
# During validation phase:
cf bg-deploy -i <operationId> -a resume
cf bg-deploy -i <operationId> -a abort
```

**Check deployed MTAs:**
```bash
cf mtas                                            # list all MTAs in space
cf mta my-mta-id                                   # status of specific MTA
```

**Monitor and manage operations:**
```bash
cf mta-ops                                         # list active operations
cf mta-ops --last 10                               # last 10 operations
cf deploy -i <operationId> -a monitor              # monitor an operation
cf deploy -i <operationId> -a retry                # retry a failed operation
cf deploy -i <operationId> -a abort                # abort an operation
```

**Download operation logs:**
```bash
cf dmol -i <operationId>                           # download logs for an operation
cf dmol -i <operationId> -d ./logs                 # download to directory
```

**Undeploy an MTA:**
```bash
cf undeploy my-mta-id -f --delete-services --delete-service-keys
```

**Purge stale config:**
```bash
cf purge-mta-config <mtaId>
```

## Notes & gotchas
- `cf deploy` can accept either an `.mtar` archive path or a directory path (deploys from `mtad.yaml` in that directory).
- Blue-green deployment has two approaches:
  - **Recommended:** `cf deploy --strategy blue-green` — uses the newer strategy flag on the `deploy` command.
  - **Legacy:** `cf bg-deploy` — the original blue-green command, still supported.
- During blue-green deployment, the process pauses for validation. Use `-a resume` to go live or `-a abort` to rollback.
- `--skip-testing-phase` skips the validation pause in blue-green deployments (auto-resume).
- `cf undeploy` requires the MTA ID (not filename). Find it with `cf mtas` or from `mtad.yaml`'s `ID` field.
- Always use `--delete-services --delete-service-keys` with `cf undeploy` for full cleanup.
- `--do-not-fail-on-missing-permissions` allows deployment to continue even without admin permissions for some operations.
- `--abort-on-error` auto-aborts on failure (cannot retry afterwards).
- `--retries` defaults to 3 for transient errors.
- The `-m <module>` and `-r <resource>` flags allow partial/selective deployment of specific modules or resources.
- Source: [SAP Help — Multitarget Application Commands](https://help.sap.com/docs/btp/sap-business-technology-platform/multitarget-application-commands-for-cloud-foundry-environment), [cloudfoundry/multiapps-cli-plugin](https://github.com/cloudfoundry/multiapps-cli-plugin)

See `references/REFERENCE.md` for complete parameters and examples.
