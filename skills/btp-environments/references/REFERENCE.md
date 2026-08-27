# BTP Environments — Reference

## btp-create-accounts-environment-instance
Creates a new environment instance (e.g., a Cloud Foundry org).
```bash
btp create accounts/environment-instance \
  --environment-type <type> --plan-name <plan> --instance-name <name> [--parameters <path.json>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `environmentType` | `--environment-type` | yes | The type of environment to create (e.g. `cloudfoundry`, `kyma`). |
| `planName` | `--plan-name` | yes | The service plan for the environment. |
| `instanceName` | `--instance-name` | yes | The name for the new environment instance. |
| `parameters` | `--parameters` | no | A path to a JSON file with creation parameters. |

Example:
```bash
btp create accounts/environment-instance \
  --environment-type cloudfoundry --plan-name standard --instance-name my-cf-org \
  --parameters ./cf-params.json
```

## btp-list-accounts-environment-instance
Lists all environment instances in a subaccount.
```bash
btp list accounts/environment-instance
```

## btp-get-accounts-environment-instance
Gets the details of a specific environment instance.
```bash
btp get accounts/environment-instance --instance-id <id>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `instanceId` | `--instance-id` | yes | The ID of the environment instance. |

## btp-delete-accounts-environment-instance
Deletes an environment instance.
```bash
btp delete accounts/environment-instance --instance-id <id> [--confirm]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `instanceId` | `--instance-id` | yes | The ID of the environment instance to delete. |
| `confirm` | `--confirm` | no | Confirms the deletion without a prompt. |

## btp-list-available-environment
Lists all environments available for a subaccount.
```bash
btp list accounts/available-environment [--subaccount [ID]]
```

## btp-get-available-environment
Gets details about an available environment.
```bash
btp get accounts/available-environment [ID] [--subaccount [ID]]
```

## btp-update-environment-instance
Updates an environment instance.
```bash
btp update accounts/environment-instance --instance-id <id> [--subaccount [ID]] [--parameters <path.json>]
```
