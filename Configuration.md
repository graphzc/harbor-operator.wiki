# Configuration

Short name: `hcfg` · New in v0.2.0

A `Configuration` manages Harbor's system settings, the ones under `/api/v2.0/configurations`: auth mode, OIDC and LDAP, project creation restriction, robot token duration and more.

## Fields

| Field | Required | Description |
|-------|----------|-------------|
| `harborConnectionRef.name` | yes | The [HarborConnection](HarborConnection) to use. |
| `settings` | | Map of camelCase configuration key to value, for example `authMode`, `projectCreationRestriction`, `robotTokenDuration`, `oidcEndpoint`, `ldapUrl`. At most 256 keys. |
| `secretSettings` | | Map of camelCase configuration key to a Secret key, for credentials such as `oidcClientSecret` or `ldapSearchPassword`. At most 32 keys. A key can't be in both maps. |

## Status

`secretSettingsHash` (bcrypt) and the `Ready` condition.

## Example: OIDC login

```sh
kubectl create secret generic harbor-oidc --from-literal=clientSecret='<client secret>'
```

```yaml
apiVersion: harbor.graphzc.io/v1alpha1
kind: Configuration
metadata:
  name: harbor
spec:
  harborConnectionRef: { name: harbor }
  settings:
    authMode: oidc_auth
    oidcName: keycloak
    oidcEndpoint: https://keycloak.example.com/realms/harbor
    oidcClientId: harbor
    oidcScope: openid,profile,email,offline_access
    projectCreationRestriction: adminonly
  secretSettings:
    oidcClientSecret: { name: harbor-oidc, key: clientSecret }
```

## Keys

Keys are the camelCase form of the snake_case keys returned by `GET /api/v2.0/configurations`. The operator converts them back before calling Harbor. Values are sent unchanged and use Harbor's types, so `authMode: oidc_auth` keeps its snake_case value.

| Harbor key | Key in `settings` / `secretSettings` |
|------------|--------------------------------------|
| `auth_mode` | `authMode` |
| `project_creation_restriction` | `projectCreationRestriction` |
| `self_registration` | `selfRegistration` |
| `read_only` | `readOnly` |
| `token_expiration` | `tokenExpiration` |
| `robot_token_duration` | `robotTokenDuration` |
| `robot_name_prefix` | `robotNamePrefix` |
| `oidc_endpoint` | `oidcEndpoint` |
| `oidc_client_id` | `oidcClientId` (or `oidcClientID`) |
| `oidc_client_secret` | `oidcClientSecret` |
| `ldap_url` | `ldapUrl` (or `ldapURL`) |
| `ldap_search_password` | `ldapSearchPassword` |

- Keys must match `^[a-z][a-zA-Z0-9]*$`. A snake_case key in `settings` makes the resource report `Ready=False` with the camelCase form to use. In `secretSettings`, it's rejected when you apply the resource.
- A run of capitals counts as one word, so `ldapURL` and `ldapUrl` both mean `ldap_url`. Setting both, or setting a key in both maps, is reported as an error.

## Behavior

- **Only listed keys are managed.** Every other setting is left as it is in Harbor. Listed keys that are changed in Harbor are set back on the next resync.
- **Only changes are sent.** The operator sends only keys whose value differs. Scalars are compared as strings, so `"90"` and `90` count as equal.
- **Credentials can't be compared.** Harbor never returns credentials, so `secretSettings` are applied when the referenced Secret values change, not when they're changed directly in Harbor. The operator detects changes through `status.secretSettingsHash`.
- **Errors are reported as `Ready=False`.** This covers unknown keys, keys Harbor reports as not editable (for example, ones set through environment variables), and values Harbor rejects. Harbor's messages name the snake_case key.
- **Auth mode.** Harbor only allows changing `authMode` while no users other than `admin` exist.
- **No `deletionPolicy`.** Harbor has a single configuration, so deleting a `Configuration` leaves the settings in place.
- **One per Harbor.** Use one `Configuration` per Harbor instance, or give each one distinct keys. Two resources that set the same key keep overwriting each other.
