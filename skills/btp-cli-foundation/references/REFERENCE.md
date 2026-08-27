# BTP CLI Foundation — Reference

## btp-login
Logs you in to a global account of SAP BTP.

**Command:**
```bash
btp login --url https://cli.btp.cloud.sap/ [flags]
```

**Parameters:**
| Param | Flag | Required | Description |
|---|---|---|---|
| `sso` | `--sso` | no (default true) | Use SSO for login. |
| `user` | `--user <email>` | conditional | Your SAP BTP user name. Required when `sso` is false. |
| `password` | `--password <pw>` | no | Your password. |
| `idp` | `--idp <origin-key>` | no | The origin key of the custom identity provider. |
| `subdomain` | `--subdomain <name>` | no | The subdomain of the global account. |

Validation: either `sso` must be true **or** `user` must be provided.

**Examples:**
```bash
# SSO (recommended)
btp login --url https://cli.btp.cloud.sap/ --sso

# User/password
btp login --url https://cli.btp.cloud.sap/ --user jane@example.com --password '<pw>'

# Custom IdP + global-account subdomain
btp login --url https://cli.btp.cloud.sap/ --sso --idp my-idp --subdomain my-ga
```

## get-execution-mode
In the MCP server, this returned the configured run mode (`terminal` = suggest the command, `execute` = run it). As a skill there is no equivalent — Claude executes `btp` commands directly through the Bash tool. Confirm with the user before any destructive command.

## btp-logout
Logs out of the global account.
```bash
btp logout
```

## btp-help
Shows help.
```bash
btp help [<action>] [<group/object>]
btp help all   # overview of all commands
```

## btp-set-config
Changes persistent CLI configuration.
```bash
btp set config [--format <json|text>] [--target.hierarchy <true|false>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `format` | `--format` | no | Default output format (`json` or `text`). |
| `targetHierarchy` | `--target.hierarchy` | no | Show hierarchy by default with `btp target`. |

Example:
```bash
btp set config --format json
```
