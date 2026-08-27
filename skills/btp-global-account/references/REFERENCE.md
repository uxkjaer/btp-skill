# BTP Global Account — Reference

## btp-get-global-account
Gets the details of the current global account.
```bash
btp get accounts/global-account [--global-account <subdomain>] [--show-hierarchy]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `globalAccount` | `--global-account` | no | The subdomain of the global account to retrieve. Defaults to the currently targeted global account. |
| `showHierarchy` | `--show-hierarchy` | no | Shows the full hierarchy of directories and subaccounts below the global account. |

Example:
```bash
btp get accounts/global-account --show-hierarchy
```

---

## btp-list-available-region
Lists all regions available to the global account for creating subaccounts.
```bash
btp list accounts/available-region [--global-account <subdomain>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `globalAccount` | `--global-account` | no | The subdomain of the global account. Defaults to the currently targeted global account. |

Example:
```bash
btp list accounts/available-region
```

---

## btp-list-subscription
Lists all multitenant application subscriptions available in (or subscribed by) a subaccount.
```bash
btp list accounts/subscription [--subaccount <id>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `subaccount` | `--subaccount` | no | The ID of the subaccount. Uses the currently targeted subaccount if omitted. |

Example:
```bash
btp list accounts/subscription --subaccount a1b2c3d4-1234-5678-abcd-ef0123456789
```

---

## btp-get-subscription
Gets the details of a specific multitenant application subscription in a subaccount.
```bash
btp get accounts/subscription --subaccount <id> --of-app <appName> [--plan <planName>] [--show-parameters <bool>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `subaccount` | `--subaccount` | no | The ID of the subaccount. Uses the currently targeted subaccount if omitted. |
| `ofApp` | `--of-app` | yes | The unique registration name of the application (appName). |
| `plan` | `--plan` | yes* | The plan name. Required in practice — the CLI fails with "plan null" if omitted even for same-GA apps. |
| `showParameters` | `--show-parameters` | no | Whether to display the subscription parameters. Accepts `true` or `false`. |

Example:
```bash
btp get accounts/subscription --subaccount a1b2c3d4-1234-5678-abcd-ef0123456789 \
  --of-app feature-flags --show-parameters true
```

---

## btp-subscribe
Subscribes a subaccount to a multitenant application.
```bash
btp subscribe accounts/subaccount --subaccount <id> --to-app <appName> [--plan <planName>] [--parameters <json>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `subaccount` | `--subaccount` | no | The ID of the subaccount to subscribe. Uses the currently targeted subaccount if omitted. |
| `toApp` | `--to-app` | yes | The unique registration name of the application to subscribe to. |
| `plan` | `--plan` | no | The plan name to subscribe to, if the application offers multiple plans. |
| `parameters` | `--parameters` | no | Inline JSON string of subscription configuration parameters. |

Example:
```bash
btp subscribe accounts/subaccount \
  --subaccount a1b2c3d4-1234-5678-abcd-ef0123456789 \
  --to-app feature-flags \
  --plan standard
```

---

## btp-unsubscribe
Unsubscribes a subaccount from a multitenant application.
```bash
btp unsubscribe accounts/subaccount --subaccount <id> --from-app <appName> [--confirm [<bool>]]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `subaccount` | `--subaccount` | no | The ID of the subaccount to unsubscribe. Uses the currently targeted subaccount if omitted. |
| `fromApp` | `--from-app` | yes | The unique registration name of the application to unsubscribe from. |
| `confirm` | `--confirm` | no | Skips the confirmation prompt when set to `true` or passed without a value. **Confirm with the user before using.** |

Example:
```bash
btp unsubscribe accounts/subaccount \
  --subaccount a1b2c3d4-1234-5678-abcd-ef0123456789 \
  --from-app feature-flags \
  --confirm
```

---

## btp-list-resource-provider
Lists all resource providers registered to the global account.
```bash
btp list accounts/resource-provider
```
No additional parameters. Operates at global account level.

---

## btp-register-resource-provider
Registers an external resource provider with the global account (e.g. an Azure subscription for HANA Cloud).
```bash
btp register accounts/resource-provider --provider <providerType> --technical-name <name> \
  [--display-name <displayName>] [--description <desc>] [--parameters <json>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `provider` | `--provider` | yes | The provider type (e.g. `AZURE`). |
| `technicalName` | `--technical-name` | yes | A unique technical identifier for the resource provider. |
| `displayName` | `--display-name` | no | A human-readable display name for the resource provider. |
| `description` | `--description` | no | A description of the resource provider. |
| `parameters` | `--parameters` | no | JSON string with provider-specific configuration parameters. |

---

## btp-get-resource-provider
Gets the details of a specific resource provider registered to the global account.
```bash
btp get accounts/resource-provider --provider <providerType> --technical-name <name>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `provider` | `--provider` | yes | The provider type (e.g. `AZURE`). |
| `technicalName` | `--technical-name` | yes | The technical name of the resource provider. |

---

## btp-update-resource-provider
Updates an existing resource provider registered to the global account.
```bash
btp update accounts/resource-provider --provider <providerType> --technical-name <name> \
  [--display-name <displayName>] [--description <desc>] [--parameters <json>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `provider` | `--provider` | yes | The provider type (e.g. `AZURE`). |
| `technicalName` | `--technical-name` | yes | The technical name of the resource provider to update. |
| `displayName` | `--display-name` | no | Updated display name. |
| `description` | `--description` | no | Updated description. |
| `parameters` | `--parameters` | no | JSON string with updated provider-specific configuration parameters. |

---

## btp-unregister-resource-provider
Unregisters a resource provider from the global account.
```bash
btp unregister accounts/resource-provider --provider <providerType> --technical-name <name> [--confirm]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `provider` | `--provider` | yes | The provider type (e.g. `AZURE`). |
| `technicalName` | `--technical-name` | yes | The technical name of the resource provider to unregister. |
| `confirm` | `--confirm` | no | Skips the confirmation prompt. **Confirm with the user before using.** |

---

## Sources
- https://help.sap.com/docs/btp/btp-cli-command-reference/btp-list-accounts-subscription
- https://help.sap.com/docs/btp/btp-cli-command-reference/btp-subscribe-accounts-subaccount
- https://help.sap.com/docs/btp/btp-cli-command-reference/btp-unsubscribe-accounts-subaccount
