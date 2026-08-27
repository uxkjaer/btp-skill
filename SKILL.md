---
name: btp-skills
description: Use when operating SAP Business Technology Platform (BTP) — provisioning or managing global accounts, directories, subaccounts, entitlements, environments, security, and services (BTP CLI); Cloud Foundry orgs/spaces/apps/services/deployments (cf CLI); Destination service destinations, fragments, certificates, and trust (REST); Cloud Connector monitoring and administration (REST); or any of these declaratively via Terraform. Routes to the specific sub-skill under skills/.
---

# BTP Skills

A collection of skills for operating **SAP Business Technology Platform (BTP)** by running `btp`, `cf`, `curl`, and `terraform` directly. This is the entry point — pick the specific skill below for the task at hand.

> **Execution model:** Read-only operations (list/get/monitor) are safe to run freely. **Always confirm with the user before any destructive operation** (delete, unassign, unbind, remove, create, update).

## How to choose a skill

| If you need to… | Use skill | Tool |
|---|---|---|
| Log in / set target for the BTP CLI | `btp-cli-foundation` | `btp` |
| Manage global account details, regions, subscriptions | `btp-global-account` | `btp` |
| Create/list/update/delete directories | `btp-directories` | `btp` |
| Create/list/update/delete subaccounts, move them | `btp-subaccounts` | `btp` |
| Assign/list entitlements (quota) | `btp-entitlements` | `btp` |
| Create/list/delete environment instances (e.g. CF) | `btp-environments` | `btp` |
| Role collections, roles, trust, users | `btp-security` | `btp` |
| Service instances, bindings, brokers, offerings, plans | `btp-services` | `btp` |
| Set CF API endpoint, log in/out, target org & space | `cf-cli-foundation` | `cf` |
| Manage CF orgs | `cf-orgs` | `cf` |
| Manage CF spaces | `cf-spaces` | `cf` |
| Manage CF org/space users & roles | `cf-users-roles` | `cf` |
| Inspect/start/stop/scale CF apps | `cf-applications` | `cf` |
| `cf push` deployments (manifests, docker, rolling) | `cf-push-deploy` | `cf` |
| MTA deployments (`cf deploy`/`bg-deploy`) | `cf-mta-deploy` | `cf` |
| HTML5 Application Repository operations | `cf-html5-repo` | `cf` |
| CF marketplace, service instances, keys, bindings | `cf-services` | `cf` |
| Logs, events, env, routes, buildpacks, quotas, `cf curl` | `cf-diagnostics` | `cf` |
| Find/consume destinations, get OAuth token | `destination-lookup` | REST |
| CRUD subaccount-level destinations/fragments/certs | `destination-subaccount-config` | REST |
| CRUD instance-level destinations/fragments/certs | `destination-instance-config` | REST |
| SAML metadata & trust certificate management | `destination-trust` | REST |
| Monitor Cloud Connector (health, connections, resources) | `cloud-connector-monitoring` | REST |
| Administer Cloud Connector (subaccounts, mappings, trust) | `cloud-connector-administration` | REST |
| Provision BTP resources declaratively | `btp-terraform` | `terraform` |
| Provision SAP Cloud Identity Services declaratively | `sci-terraform` | `terraform` |
| Provision Cloud Connector config declaratively | `scc-terraform` | `terraform` |
| Provision Cloud Foundry resources declaratively | `cf-terraform` | `terraform` |
| Provision BTP CI/CD service declaratively | `btp-cicd-terraform` | `terraform` |

## Auth foundations

| Domain | Underlying tool | Auth |
|---|---|---|
| BTP | `btp` CLI | `btp login` → [[btp-cli-foundation]] |
| Cloud Foundry | `cf` CLI | `cf api` + `cf login` → [[cf-cli-foundation]] |
| Destination service | REST via `curl` | OAuth token from service key → [[destination-lookup]] |
| Cloud Connector | REST via `curl` | Basic auth against `https://{host}:{port}` |
| Terraform (IaC) | `terraform` + provider | Provider block credentials (env vars) → [[btp-terraform]] |

Each skill lives at `skills/<name>/SKILL.md` with full detail in its `references/REFERENCE.md`. See [README.md](./README.md) for the full catalog and [AGENTS.md](./AGENTS.md) for installation across agents.
