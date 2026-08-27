# BTP Security — Reference

## btp-create-security-role-collection
Creates a new role collection.
```bash
btp create security/role-collection <name> [--description <text>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | (positional) | yes | The name of the new role collection. |
| `description` | `--description` | no | A description for the role collection. |

## btp-list-security-role-collection
Lists all role collections in a subaccount.
```bash
btp list security/role-collection
```

## btp-get-security-role-collection
Gets the details of a specific role collection.
```bash
btp get security/role-collection <name> [--show-user-assignments] [--show-attribute-mappings]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | (positional) | yes | The name of the role collection. |
| `showUserAssignments` | `--show-user-assignments` | no | Shows users directly assigned to this collection (max 500). |
| `showAttributeMappings` | `--show-attribute-mappings` | no | Shows IdP attribute/group mappings granting this collection. |

## btp-update-security-role-collection
Updates a role collection's description.
```bash
btp update security/role-collection <name> --description <text>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | (positional) | yes | The name of the role collection to update. |
| `description` | `--description` | yes | The new description for the role collection. |

## btp-delete-security-role-collection
Deletes a role collection. Prompts for confirmation; there is no `--confirm` flag — the CLI prompts interactively.
```bash
btp delete security/role-collection <name>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | (positional) | yes | The name of the role collection to delete. |

## btp-assign-security-role-collection
Assigns a role collection to a user, user group, or attribute.
```bash
btp assign security/role-collection <name> \
  [--to-user <email>] [--to-group <group>] [--of-idp <origin>] \
  [--create-user-if-missing [BOOL]] \
  [--to-attribute <attr>] [--attribute-value <val>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | (positional) | yes | The name of the role collection. |
| `toUser` | `--to-user` | one of | The email address of the user. |
| `toGroup` | `--to-group` | one of | The name of the user group. |
| `toAttribute` | `--to-attribute` | one of | The name of the attribute. |
| `attributeValue` | `--attribute-value` | with attribute | The value of the attribute. |
| `ofIdp` | `--of-idp` | for group/attribute | The identity provider origin. Default: `sap.default`. |
| `createUserIfMissing` | `--create-user-if-missing` | no | Auto-create shadow user if missing. Default: true. |

Validation: one of `--to-user`, `--to-group`, or `--to-attribute` must be provided.

## btp-unassign-security-role-collection
Unassigns a role collection from a user, user group, or attribute.
```bash
btp unassign security/role-collection <name> \
  [--from-user <email>] [--from-group <group>] [--of-idp <origin>] \
  [--from-attribute <attr>] [--attribute-value <val>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | (positional) | yes | The name of the role collection. |
| `fromUser` | `--from-user` | one of | The email address of the user. |
| `fromGroup` | `--from-group` | one of | The name of the user group. |
| `fromAttribute` | `--from-attribute` | one of | The name of the attribute. |
| `attributeValue` | `--attribute-value` | with attribute | The value of the attribute. |
| `ofIdp` | `--of-idp` | for group/attribute | The identity provider origin. Default: `sap.default`. |

Validation: one of `--from-user`, `--from-group`, or `--from-attribute` must be provided.

## btp-add-security-role
Adds a role to a role collection.
```bash
btp add security/role <name> --to-role-collection <collection> \
  --of-app <app-id> --of-role-template <template>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `name` | (positional) | yes | The name of the role. |
| `toRoleCollection` | `--to-role-collection` | yes | The name of the role collection. |
| `ofApp` | `--of-app` | yes | The ID of the xsuaa application that provides the role template. |
| `ofRoleTemplate` | `--of-role-template` | yes | The name of the role template. |

## btp-list-security-role
Lists all roles in a subaccount.
```bash
btp list security/role
```

## btp-remove-security-role
Removes a role from a role collection. Same parameters as `btp-add-security-role` but uses `--from-role-collection`.
```bash
btp remove security/role <name> --from-role-collection <collection> \
  --of-app <app-id> --of-role-template <template>
```

## btp-create-security-trust
Establishes trust to an SAP Cloud Identity Services tenant.
```bash
btp create security/trust --idp <tenant> [--domain <domain>] [--name <display>] [--origin <key>] [--description <text>]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `idp` | `--idp` | yes | The subdomain of the SAP Cloud Identity Services tenant. |
| `domain` | `--domain` | no | Custom domain for the IdP (if not using the default IAS domain). |
| `name` | `--name` | no | Display name for the trust configuration. |
| `origin` | `--origin` | no | Custom origin key (if not auto-generated). |
| `description` | `--description` | no | A description. |

## btp-list-security-trust
Lists all trust configurations in a subaccount.
```bash
btp list security/trust
```

## btp-get-security-trust
Gets the details of a trust configuration.
```bash
btp get security/trust <origin>
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `origin` | (positional) | yes | The origin key of the trust configuration (from `btp list security/trust`). |

## btp-delete-security-trust
Deletes a trust configuration.
```bash
btp delete security/trust <origin> [--confirm [BOOL]]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `origin` | (positional) | yes | The origin key of the trust configuration to delete. |
| `confirm` | `--confirm [BOOL]` | no | Confirms the deletion without a prompt. |

## btp-update-security-trust
Updates a trust configuration.
```bash
btp update security/trust <origin> [--global-account [SUBDOMAIN]] [--subaccount [ID]] \
  [--domain DOMAIN] [--idp TENANT] [--name NAME] [--status STATUS] [--link-text TEXT] \
  [--description DESCRIPTION] [--available-for-user-logon [BOOL]] \
  [--auto-create-shadow-users [BOOL]] [--refresh [BOOL]]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `origin` | *(positional)* | yes | The origin key of the identity provider. |
| `globalAccount` | `--global-account` | no | The subdomain of the global account. |
| `subaccount` | `--subaccount` | no | The ID of the subaccount. |
| `domain` | `--domain` | no | The domain of the identity provider. |
| `idp` | `--idp` | no | The tenant ID of the identity provider. |
| `name` | `--name` | no | The display name for the trust configuration. |
| `status` | `--status` | no | The status (`active` or `inactive`). |
| `linkText` | `--link-text` | no | The link text shown on the login page. |
| `description` | `--description` | no | A description. |
| `availableForUserLogon` | `--available-for-user-logon` | no | Whether users can log on using this IdP. |
| `autoCreateShadowUsers` | `--auto-create-shadow-users` | no | Whether to auto-create shadow users. |
| `refresh` | `--refresh` | no | Whether to refresh the trust metadata. |

## btp-list-security-user
Lists all users in a global account, directory, or subaccount.
```bash
btp list security/user [--of-idp ORIGIN] [--global-account [SUBDOMAIN]] \
  [--directory [ID]] [--subaccount [ID]]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `ofIdp` | `--of-idp` | no | The identity provider that hosts the user. Default: `sap.default`. |
| `globalAccount` | `--global-account` | no | Scope to global account. |
| `directory` | `--directory` | no | Scope to directory. |
| `subaccount` | `--subaccount` | no | Scope to subaccount. |

## btp-get-security-user
Gets details about a specific user, including assigned role collections.
```bash
btp get security/user <email> [--of-idp ORIGIN] [--global-account [SUBDOMAIN]] \
  [--directory [ID]] [--subaccount [ID]]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `email` | *(positional)* | yes | The username (email address). |
| `ofIdp` | `--of-idp` | no | The identity provider. |
| `globalAccount` | `--global-account` | no | Scope to global account. |
| `directory` | `--directory` | no | Scope to directory. |
| `subaccount` | `--subaccount` | no | Scope to subaccount. |

## btp-delete-security-user
Deletes a user. No confirmation prompt — the deletion is immediate.
```bash
btp delete security/user <email> [--of-idp ORIGIN] [--global-account [SUBDOMAIN]] \
  [--directory [ID]] [--subaccount [ID]]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `email` | *(positional)* | yes | The username (email address). |
| `ofIdp` | `--of-idp` | no | The identity provider. |

## btp-list-security-settings
Shows the security settings of a subaccount.
```bash
btp list security/settings [--global-account [SUBDOMAIN]] [--subaccount [ID]]
```

## btp-update-security-settings
Updates security settings of a global account or subaccount.
```bash
btp update security/settings [--global-account [SUBDOMAIN]] [--subaccount [ID]] \
  [--iframe DOMAIN] [--custom-email JSON] \
  [--default-idp-for-noninteractive-logon ORIGIN] \
  [--treat-users-with-same-email-as-same-user BOOL] \
  [--use-idp-user-name-in-tokens BOOL] \
  [--home-redirect URL] \
  [--access-token-validity DURATION] \
  [--refresh-token-validity DURATION] \
  [--rotate-signing-key-automatically BOOL]
```
| Param | Flag | Required | Description |
|---|---|---|---|
| `globalAccount` | `--global-account` | no | The subdomain of the global account. |
| `subaccount` | `--subaccount` | no | The ID of the subaccount. |
| `iframe` | `--iframe` | no | Allowed iframe domains (space-separated for multiple). |
| `customEmail` | `--custom-email` | no | Custom email domain configuration (JSON array). |
| `defaultIdp` | `--default-idp-for-noninteractive-logon` | no | Default IdP for API logon. |
| `treatSameEmail` | `--treat-users-with-same-email-as-same-user` | no | Merge users with same email. |
| `useIdpUserName` | `--use-idp-user-name-in-tokens` | no | Use IdP username in tokens. |
| `homeRedirect` | `--home-redirect` | no | Redirect URL after logout. |
| `accessTokenValidity` | `--access-token-validity` | no | Access token validity in seconds (1800–86400). |
| `refreshTokenValidity` | `--refresh-token-validity` | no | Refresh token validity in seconds (1800–31536000). |
| `rotateSigningKey` | `--rotate-signing-key-automatically` | no | Auto-rotate signing key. |
