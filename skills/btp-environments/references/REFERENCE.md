# BTP Environments — Reference

## btp-create-accounts-environment-instance
Creates a new environment instance (e.g., a Cloud Foundry org).
```bash
btp create accounts/environment-instance \
  --environment <type> --service <name> --plan <plan> \
  [--display-name <name>] [--parameters '<json>'] [--landscape <id>] [--wait [DURATION]]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `environment` | `--environment` | yes | The environment type (e.g. `cloudfoundry`, `kyma`). |
| `service` | `--service` | yes | The service name (e.g. `cloudfoundry`, `kymaruntime`). Use `btp list accounts/available-environment` to find values. |
| `plan` | `--plan` | yes | The plan name (e.g. `standard`, `trial`, `free`). |
| `displayName` | `--display-name` | no | A display name for the environment instance. |
| `parameters` | `--parameters` | no | Inline JSON object with environment-specific config, e.g. `'{"instance_name":"my-org"}'` for CF. |
| `landscape` | `--landscape` | no | Landscape ID — required only when the region has multiple landscapes. |
| `wait` | `--wait` | no | Wait for the async operation to complete (default timeout 10m). |

Example:
```bash
btp create accounts/environment-instance \
  --environment cloudfoundry --service cloudfoundry --plan standard \
  --display-name my-cf-org \
  --parameters '{"instance_name":"my-org"}'
```

## btp-list-accounts-environment-instance
Lists all environment instances in a subaccount.
```bash
btp list accounts/environment-instance [--subaccount <id>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `subaccount` | `--subaccount` | no | Subaccount ID. Uses the currently targeted subaccount if omitted. |

## btp-get-accounts-environment-instance
Gets the details of a specific environment instance.
```bash
btp get accounts/environment-instance <id> [--subaccount <id>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `id` | (positional) | yes | The ID of the environment instance. |
| `subaccount` | `--subaccount` | no | Subaccount ID. Uses the currently targeted subaccount if omitted. |

## btp-delete-accounts-environment-instance
Deletes an environment instance.
```bash
btp delete accounts/environment-instance <id> [--subaccount <id>] [--confirm] [--wait [DURATION]]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `id` | (positional) | yes | The ID of the environment instance to delete. |
| `confirm` | `--confirm` | no | Confirms the deletion without a prompt. **Confirm with the user first.** |

## btp-list-available-environment
Lists all environments available for a subaccount.
```bash
btp list accounts/available-environment [--subaccount <id>]
```
Returns: `environment`, `service`, `service display name`, `plan`, `landscape`, `description` columns.

## btp-get-available-environment
Gets details about a specific available environment, including documentation and support URLs.
```bash
btp get accounts/available-environment --environment <type> --service <name> --plan <plan> [--subaccount <id>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `environment` | `--environment` | yes | The environment type (e.g. `cloudfoundry`). |
| `service` | `--service` | yes | The service name (e.g. `cloudfoundry`). |
| `plan` | `--plan` | yes | The plan name (e.g. `trial`). |

Example:
```bash
btp get accounts/available-environment --environment cloudfoundry --service cloudfoundry --plan trial
```

## btp-update-environment-instance
Updates an environment instance.
```bash
btp update accounts/environment-instance <id> [--subaccount <id>] --plan <plan> [--parameters '<json>'] [--wait [DURATION]]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `id` | (positional) | yes | The ID of the environment instance to update. |
| `plan` | `--plan` | yes | The new plan name. |
| `parameters` | `--parameters` | no | Inline JSON object with updated configuration. |
