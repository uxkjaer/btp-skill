# BTP Skills

A collection of skills for operating **SAP Business Technology Platform (BTP)**. Each skill is a self-contained folder with a concise `SKILL.md` (overview, when to use, and an operation → command table) plus a `references/REFERENCE.md` holding full parameter, flag, and payload detail.

These skills let Claude drive the same operations **directly** by running `btp`, `cf`, `curl`, and `terraform` through the Bash tool.

> **Execution model:** Run all commands via the Bash tool. Read-only operations (list/get/monitor) are safe to run freely. **Always confirm with the user before any destructive operation** (delete, unassign, unbind, remove, create, update).

## Domains

| Domain | Underlying tool | Auth foundation |
|---|---|---|
| **BTP** | `btp` CLI | `btp login` → [[btp-cli-foundation]] |
| **Cloud Foundry** | `cf` CLI | `cf api` + `cf login` → [[cf-cli-foundation]] |
| **Destination service** | REST API via `curl` | OAuth token from service key → [[destination-lookup]] |
| **Cloud Connector** | REST API via `curl` | Basic auth against `https://{host}:{port}` |
| **Terraform (IaC)** | `terraform` + provider | Provider block credentials (env vars) → [[btp-terraform]] |

## Skills

### BTP CLI
| Skill | Covers |
|---|---|
| [btp-cli-foundation](./skills/btp-cli-foundation/SKILL.md) | Logging in/out, help, set config, target (global account, subaccount, directory), global OPTIONS. |
| [btp-global-account](./skills/btp-global-account/SKILL.md) | Global account details, available regions, subscriptions (subscribe/unsubscribe), resource providers. |
| [btp-directories](./skills/btp-directories/SKILL.md) | Create/list/get/update/delete directories; features, admins, labels; assign directory admins/members. |
| [btp-subaccounts](./skills/btp-subaccounts/SKILL.md) | Create/list/get/update/delete subaccounts; move between directories; assign admins/members. |
| [btp-entitlements](./skills/btp-entitlements/SKILL.md) | Assign and list service/application entitlements (quota) to subaccounts/directories. |
| [btp-environments](./skills/btp-environments/SKILL.md) | Create/list/get/update/delete environment instances; list available environments. |
| [btp-security](./skills/btp-security/SKILL.md) | Role collections, roles, trust configurations, users, and security settings. |
| [btp-services](./skills/btp-services/SKILL.md) | Service instances, bindings, brokers, platforms, offerings, and plans. |

### Cloud Foundry CLI
| Skill | Covers |
|---|---|
| [cf-cli-foundation](./skills/cf-cli-foundation/SKILL.md) | Set API endpoint, log in/out, `cf auth` (CI/CD), target org & space. |
| [cf-orgs](./skills/cf-orgs/SKILL.md) | List/get/create/delete/rename Cloud Foundry orgs. |
| [cf-spaces](./skills/cf-spaces/SKILL.md) | List/get/create/delete/rename spaces. |
| [cf-users-roles](./skills/cf-users-roles/SKILL.md) | List org/space users; set & unset org and space roles. |
| [cf-applications](./skills/cf-applications/SKILL.md) | List/inspect apps; start/stop/restart/restage; delete/rename/scale. |
| [cf-push-deploy](./skills/cf-push-deploy/SKILL.md) | `cf push` (all flags), manifests, rolling deploys, Docker, SSH, tasks, health checks, packages/droplets. |
| [cf-mta-deploy](./skills/cf-mta-deploy/SKILL.md) | MTA deployment via multiapps plugin: `cf deploy`, `cf bg-deploy`, `cf undeploy`, `cf mta`, `cf mtas`, `cf mta-ops`, `cf dmol`, `cf purge-mta-config`. |
| [cf-html5-repo](./skills/cf-html5-repo/SKILL.md) | HTML5 Application Repository CLI plugin: `html5-list`, `html5-info`, `html5-get`, `html5-push`, `html5-delete`. |
| [cf-services](./skills/cf-services/SKILL.md) | Marketplace, service instances, bindings, service keys, user-provided services, sharing, route services. |
| [cf-diagnostics](./skills/cf-diagnostics/SKILL.md) | Logs, events, env vars, routes, route creation/deletion, domains, buildpacks, stacks, quotas, `cf curl`, `cf config`. |

### Destination service (REST)
| Skill | Covers |
|---|---|
| [destination-lookup](./skills/destination-lookup/SKILL.md) | Find/consume destinations at runtime; obtain OAuth token. |
| [destination-subaccount-config](./skills/destination-subaccount-config/SKILL.md) | CRUD subaccount-level destinations, fragments, certificates; PATCH partial updates; labels management. |
| [destination-instance-config](./skills/destination-instance-config/SKILL.md) | CRUD instance-level destinations, fragments, certificates; PATCH partial updates; labels management. |
| [destination-trust](./skills/destination-trust/SKILL.md) | SAML metadata, trust/signing certificate management, IAS cache cleanup. |

### Cloud Connector (REST)
| Skill | Covers |
|---|---|
| [cloud-connector-monitoring](./skills/cloud-connector-monitoring/SKILL.md) | Health, subaccount/backend/channel monitoring, performance, resource & certificate status (read-only). |
| [cloud-connector-administration](./skills/cloud-connector-administration/SKILL.md) | Manage subaccounts, trust, system mappings, access control, connector properties, proxy, log/trace, HA, domain mappings, service channels. |

### Terraform (Infrastructure as Code)
| Skill | Covers |
|---|---|
| [btp-terraform](./skills/btp-terraform/SKILL.md) | `SAP/btp` provider: subaccounts, directories, entitlements, environment instances, services, destinations, roles/trust via HCL + `terraform` workflow. |
| [sci-terraform](./skills/sci-terraform/SKILL.md) | `SAP/sap-cloud-identity-services` provider: applications, application secrets, corporate IdPs, users, groups, custom SCIM schemas. |
| [scc-terraform](./skills/scc-terraform/SKILL.md) | `SAP/scc` provider: Cloud Connector subaccount onboarding, system/domain mappings, service channels, proxy, trust store, certificates. |
| [cf-terraform](./skills/cf-terraform/SKILL.md) | `cloudfoundry/cloudfoundry` provider: orgs, spaces, apps, service instances/brokers/bindings, routes, quotas, roles, security groups. |
| [btp-cicd-terraform](./skills/btp-cicd-terraform/SKILL.md) | `SAP/btp-services` provider: CI/CD repositories, jobs, timer triggers, allowed spaces, and credentials. |

## Installation

Skills live under `skills/<name>/SKILL.md` — the layout expected by [skills.sh](https://skills.sh), Claude Code plugins, and GitHub Copilot alike. See [AGENTS.md](./AGENTS.md) for full per-agent instructions.

### skills.sh (any agent — the "npx skills" installer)
```bash
npx skills add <owner>/btp-skills --skill btp-subaccounts   # single skill
npx skills add <owner>/btp-skills                            # browse/install interactively
```

### Claude Code (plugin / marketplace)
```bash
/plugin marketplace add <owner>/btp-skills
/plugin install btp-skills@btp-skills
```
Local test: `claude --plugin-dir ./` (validate with `claude plugin validate ./`).

### GitHub Copilot
```bash
copilot plugin marketplace add <owner>/btp-skills
copilot plugin install btp-skills@btp-skills
```

### Manual (OpenCode, Cursor, Joule, or any agent)
Copy a skill folder into the agent's skills directory (e.g. `cp -r skills/<name> ~/.claude/skills/`), or point the agent at `skills/<name>/SKILL.md`. The REST-based Destination / Cloud Connector skills need network access — grant the required domains in the agent's capability settings.
