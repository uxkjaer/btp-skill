---
name: cf-push-deploy
description: Use when deploying Cloud Foundry applications via cf push, writing manifests, performing rolling deployments, pushing Docker images, or managing deployment lifecycle (SSH, tasks, health checks) on SAP BTP. For MTA deployments see cf-mta-deploy.
---

# Cloud Foundry Push & Deploy

## Overview
Covers application deployment to Cloud Foundry: `cf push` with all its flags, manifest YAML authoring, zero-downtime rolling deployments, Docker image deployment, and related deployment commands (SSH, tasks, health checks, packages/droplets). For MTA/multiapps deployment commands, see [[cf-mta-deploy]].

## Prerequisites
- Connected and targeting an org + space — see [[cf-cli-foundation]].

## Operations
| Operation | Command | Purpose |
|---|---|---|
| `cf-push` | `cf push <app>` | Deploy an app |
| `cf-push-manifest` | `cf push -f manifest.yml` | Deploy using a manifest |
| `cf-push-rolling` | `cf push <app> --strategy rolling` | Zero-downtime rolling deploy |
| `cf-push-docker` | `cf push <app> --docker-image <image>` | Deploy a Docker image |
| `cf-push-no-start` | `cf push <app> --no-start` | Stage without starting |
| `cf-push-no-route` | `cf push <app> --no-route` | Deploy without a route (workers/tasks) |
| `cf-cancel-deployment` | `cf cancel-deployment <app>` | Cancel in-progress deployment |
| `cf-create-app-manifest` | `cf create-app-manifest <app>` | Generate manifest from running app |
| `cf-ssh` | `cf ssh <app>` | SSH into an app container |
| `cf-enable-ssh` | `cf enable-ssh <app>` | Enable SSH for an app |
| `cf-disable-ssh` | `cf disable-ssh <app>` | Disable SSH for an app |
| `cf-run-task` | `cf run-task <app> --command <cmd>` | Run a one-off task |
| `cf-tasks` | `cf tasks <app>` | List tasks for an app |
| `cf-terminate-task` | `cf terminate-task <app> <taskId>` | Cancel a running task |
| `cf-set-health-check` | `cf set-health-check <app> <type>` | Set health check type |
| `cf-get-health-check` | `cf get-health-check <app>` | Show health check config |
| `cf-packages` | `cf packages <app>` | List packages |
| `cf-droplets` | `cf droplets <app>` | List droplets |
| `cf-set-droplet` | `cf set-droplet <app> <guid>` | Set active droplet |
| `cf-revisions` | `cf revisions <app>` | List app revisions |


> **MTA deployment commands** (`cf deploy`, `cf undeploy`, `cf mtas`, `cf bg-deploy`, `cf dmol`, etc.) have moved to [[cf-mta-deploy]].

## Manifest YAML
The manifest (`manifest.yml`) declares app configuration. CF reads it automatically during `cf push`.

```yaml
---
applications:
- name: my-app
  memory: 512M
  disk_quota: 1G
  instances: 2
  buildpacks:
  - nodejs_buildpack
  command: node server.js
  health-check-type: http
  health-check-http-endpoint: /health
  timeout: 120
  stack: cflinuxfs4
  env:
    NODE_ENV: production
  routes:
  - route: my-app.example.com
  services:
  - my-database
  processes:
  - type: web
    instances: 2
    memory: 512M
  - type: worker
    instances: 1
    memory: 256M
    command: node worker.js
    health-check-type: process
    no-route: true
```

Variable substitution:
```yaml
applications:
- name: ((app-name))
  instances: ((instances))
```
```bash
cf push --var app-name=my-app --var instances=3
cf push --vars-file production.yml
```

## Common workflows
**Push from current directory:**
```bash
cf push my-app
cf push my-app -p ./build -b nodejs_buildpack
cf push my-app -i 3 -m 512M -k 1G
```

**Zero-downtime rolling deploy:**
```bash
cf push my-app --strategy rolling
cf cancel-deployment my-app   # if something goes wrong
```

**Docker image deploy:**
```bash
CF_DOCKER_PASSWORD=secret cf push my-app --docker-image registry/image:tag --docker-username user
```

**MTA deploy** — see [[cf-mta-deploy]] for full MTA deployment workflows.

**SSH and tasks:**
```bash
cf ssh my-app
cf ssh my-app -i 2 -c "cat /app/config.yml"
cf run-task my-app --command "rake db:migrate" -m 512M
cf tasks my-app
```

## Notes & gotchas
- `cf push --strategy rolling` performs zero-downtime deployment by keeping old instances until new ones are healthy. Use `--strategy canary` to route a small fraction of traffic to the new version first.
- `--no-route` is essential for worker processes and task-only apps.
- Docker push requires `CF_DOCKER_PASSWORD` env var.
- For MTA deployments (`cf deploy`, `cf bg-deploy`, `cf undeploy`), see [[cf-mta-deploy]].
- Health check types: `port` (default), `http` (specify `--endpoint`), `process`.
- `cf push` env vars: `CF_STAGING_TIMEOUT=15` (min), `CF_STARTUP_TIMEOUT=5` (min).
- After `set-droplet`, restart the app to use the new droplet.

See `references/REFERENCE.md` for complete parameters and examples.
