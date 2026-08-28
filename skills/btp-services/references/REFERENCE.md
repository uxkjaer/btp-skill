# BTP Services — Reference

## btp-create-services-instance
Creates a new service instance.
```bash
btp create services/instance --name <name> --offering-name <offering> --plan-name <plan> \
  [--subaccount <id>] [--data-center <dc>] [--parameters <path.json>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `instanceName` | `--name` | yes | The name for the new service instance. |
| `offeringName` | `--offering-name` | yes | The name of the service offering. |
| `planName` | `--plan-name` | yes | The name of the service plan. |
| `subAccount` | `--subaccount` | no | The subaccount for the new service instance. |
| `dataCenter` | `--data-center` | no | Data center in which to create the service instance. |
| `parameters` | `--parameters` | no | A path to a JSON file containing configuration parameters for the service instance. |

Example:
```bash
btp create services/instance --name xsuaa-inst --offering-name xsuaa --plan-name application \
  --parameters ./xs-security.json
```

## btp-list-services-instance
Lists all service instances in a subaccount.
```bash
btp list services/instance [--labels-filter <query>] [--fields-filter <query>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `labelsFilter` | `--labels-filter` | no | Filter by label query, e.g. `"landscape eq 'production'"`. |
| `fieldsFilter` | `--fields-filter` | no | Filter by field query, e.g. `"usable eq 'true'"`. |

## btp-get-services-instance
Gets the details of a specific service instance.
```bash
btp get services/instance --name <name>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | `--name,-n` | one of | The name of the service instance. |
| `id` | `--id` | one of | The ID of the service instance. |

## btp-update-services-instance
Updates a service instance.
```bash
btp update services/instance --name <name> [--plan-name <plan>] [--parameters <json-or-path>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | `--name,-n` | one of | The name of the service instance to update. |
| `planName` | `--plan-name` | no | The name of the new service plan. |
| `parameters` | `--parameters` | no | JSON object (inline or file path) with updated configuration. |

## btp-delete-services-instance
Deletes a service instance.
```bash
btp delete services/instance --name <name> [--confirm]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | `--name,-n` | one of | The name of the service instance to delete. |
| `confirm` | `--confirm` | no | Confirms the deletion without a prompt. |

## btp-create-services-binding
Creates a service binding for a service instance.
```bash
btp create services/binding --binding <binding> --instance-name <instance> [--parameters <json-or-path>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `binding` | `--binding,-b,--name,-n` | yes | The name for the new service binding. |
| `instanceName` | `--instance-name,-in` | one of | The name of the service instance to bind to. |
| `serviceInstance` | `--service-instance,-si` | one of | The ID of the service instance to bind to. |
| `parameters` | `--parameters` | no | JSON object (inline or file path) with binding configuration. |

## btp-list-services-binding
Lists all service bindings in a subaccount.
```bash
btp list services/binding
```

## btp-get-services-binding
Gets the details of a specific service binding (includes credentials).
```bash
btp get services/binding --name <name>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | `--name,-n` | one of | The name of the service binding. |
| `id` | `--id` | one of | The ID of the service binding. |

## btp-delete-services-binding
Deletes a service binding.
```bash
btp delete services/binding --name <name> [--confirm]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | `--name,-n` | one of | The name of the service binding to delete. |
| `confirm` | `--confirm` | no | Confirms the deletion without a prompt. |

## btp-list-services-offering
Lists all service offerings available to a subaccount.
```bash
btp list services/offering [--environment <env>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `environment` | `--environment` | no | Filter offerings by environment type. |

## btp-get-services-offering
Gets the details of a specific service offering.
```bash
btp get services/offering --name <name>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | `--name,-n` | one of | The name of the service offering. |
| `id` | `--id` | one of | The ID of the service offering. |

## btp-list-services-plan
Lists all service plans available to a subaccount.
```bash
btp list services/plan [--fields-filter "service_offering_name eq '<offering>'"] [--environment <env>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `fieldsFilter` | `--fields-filter` | no | Filter by field query, e.g. `"service_offering_name eq 'destination'"`. |
| `environment` | `--environment` | no | Filter plans by environment type (`cloudfoundry`, `kubernetes`). |

## btp-get-services-plan
Gets the details of a specific service plan.
```bash
btp get services/plan --name <plan> [--offering-name <offering>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | `--name,-n` | one of | The name of the service plan. |
| `id` | `--id` | one of | The ID of the service plan. |
| `offeringName` | `--offering-name` | no | Filter by offering name (narrows results when plan name is not unique). |

## btp-share-services-instance
Shares a service instance across subaccounts.
```bash
btp share services/instance [ID] [--id ID] [--name NAME] --subaccount [ID]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `ID` | *(positional)* | no | The ID of the service instance to share. |
| `id` | `--id` | no | The ID of the service instance to share. |
| `subaccount` | `--subaccount` | yes | The ID of the subaccount. |
| `name` | `--name` | no | The name of the service instance to share. |

## btp-unshare-services-instance
Unshares a previously shared service instance.
```bash
btp unshare services/instance [ID] [--id ID] [--name NAME] --subaccount [ID]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `ID` | *(positional)* | no | The ID of the service instance to unshare. |
| `id` | `--id` | no | The ID of the service instance to unshare. |
| `subaccount` | `--subaccount` | yes | The ID of the subaccount. |
| `name` | `--name` | no | The name of the service instance to unshare. |

## btp-list-services-platform
Lists all registered platforms in the current subaccount.
```bash
btp list services/platform [--labels-filter <query>] [--fields-filter <query>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `labelsFilter` | `--labels-filter` | no | Filter by label query. |
| `fieldsFilter` | `--fields-filter` | no | Filter by field query. |

## btp-get-services-platform
Gets details about a specific registered platform.
```bash
btp get services/platform [ID] [--id ID] [--name NAME] --subaccount [ID]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `ID` | *(positional)* | no | The ID of the platform. |
| `name` | `--name` | no | The name of the platform. |
| `subaccount` | `--subaccount` | yes | The ID of the subaccount. |

## btp-register-services-platform
Registers a new platform in the current subaccount.
```bash
btp register services/platform --name <name> [--type <type>] --subaccount [ID] [--description <text>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | `--name` | yes | The name for the new platform. |
| `type` | `--type` | no | The type of platform (default and only supported value: `kubernetes`). |
| `subaccount` | `--subaccount` | yes | The ID of the subaccount. |
| `description` | `--description` | no | A description. |

## btp-update-services-platform
Updates a registered platform.
```bash
btp update services/platform <id> --subaccount [ID] [--name <new-name>] [--description <text>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `id` | *(positional)* | yes | The ID of the platform to update. |
| `name` | `--name,-n` | no | The new name for the platform. |
| `subaccount` | `--subaccount` | yes | The ID of the subaccount. |

## btp-unregister-services-platform
Unregisters a platform from the current subaccount.
```bash
btp unregister services/platform [ID] [--id ID] [--name NAME] --subaccount [ID] [--confirm]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `ID` | *(positional)* | no | The ID of the platform. |
| `name` | `--name` | no | The name of the platform. |
| `subaccount` | `--subaccount` | yes | The ID of the subaccount. |
| `confirm` | `--confirm` | no | Confirms without prompt. |

## btp-list-services-broker
Lists all registered service brokers in the current subaccount.
```bash
btp list services/broker [--labels-filter <query>] [--fields-filter <query>]
```

## btp-get-services-broker
Gets details about a specific service broker.
```bash
btp get services/broker [ID] [--id ID] [--name NAME] --subaccount [ID]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `ID` | *(positional)* | no | The ID of the service broker. |
| `name` | `--name` | no | The name of the broker. |
| `subaccount` | `--subaccount` | yes | The ID of the subaccount. |

## btp-register-services-broker
Registers a new service broker in the current subaccount.
```bash
btp register services/broker --name <name> --url <brokerUrl> [--user <user> --password <password>] --subaccount [ID]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | `--name` | yes | The name for the broker. |
| `url` | `--url` | yes | The URL of the service broker. |
| `user` | `--user,-u` | no | The username for basic authentication. Must be provided together with `--password`. |
| `password` | `--password,-p` | no | The password for basic authentication. Must be provided together with `--user`. |
| `subaccount` | `--subaccount` | yes | The ID of the subaccount. |

## btp-update-services-broker
Updates a registered service broker.
```bash
btp update services/broker [ID] [--id ID] [--name NAME] --subaccount [ID] [--new-name <name>] [--url <url>] [--user <user>] [--password <password>]
```

## btp-unregister-services-broker
Unregisters a service broker from the current subaccount.
```bash
btp unregister services/broker [ID] [--id ID] [--name NAME] --subaccount [ID] [--confirm]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `ID` | *(positional)* | no | The ID of the broker. |
| `name` | `--name` | no | The name of the broker. |
| `subaccount` | `--subaccount` | yes | The ID of the subaccount. |
| `confirm` | `--confirm` | no | Confirms without prompt. |
