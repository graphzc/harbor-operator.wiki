# Release Notes

The same notes are on the [GitHub releases page](https://github.com/graphzc/harbor-operator/releases).

## v0.2.0

You can now manage Harbor's system-wide settings from Kubernetes with the new `Configuration` resource. For contributors, the Makefile has been replaced by a justfile.

### New: `Configuration` resource (`hcfg`)

`Configuration` manages Harbor's system settings (`/api/v2.0/configurations`): auth mode, OIDC and LDAP, project creation restriction, robot token duration and more.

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

- **`settings`** maps Harbor configuration keys, written in camelCase, to their values. For example, `project_creation_restriction` becomes `projectCreationRestriction`. Values are sent to Harbor unchanged, so `authMode: oidc_auth` keeps its snake_case value. A run of capitals counts as one word, so `ldapURL` and `ldapUrl` both mean `ldap_url`.
- **`secretSettings`** maps credential keys such as `oidcClientSecret` or `ldapSearchPassword` to a key in a Secret. Harbor never returns credentials, so the operator stores a bcrypt hash in `status.secretSettingsHash`. It applies a credential again when the Secret value changes, not when the value is changed directly in Harbor.
- **Only the keys you list are managed.** Every other setting is left as it is. If a listed key is changed in Harbor, the next resync sets it back. Only keys whose value differs are sent, and scalars are compared as strings, so `"90"` and `90` count as equal.
- **Errors are reported as `Ready=False`** with a message. This covers snake_case keys (the message suggests the camelCase form to use), duplicate keys, unknown keys, keys Harbor won't let you edit (for example, ones set through environment variables) and values Harbor rejects. Snake_case keys in `secretSettings` are rejected when you apply the resource.
- **There's no `deletionPolicy`.** Harbor has only one configuration, so deleting a `Configuration` leaves the settings in place.
- Use one `Configuration` per Harbor instance. If two resources set the same key, they keep overwriting each other.
- Harbor only lets you change `authMode` while `admin` is the only user.

Field reference and the full key table: [Configuration](Configuration). Sample: [config/samples/harbor_v1alpha1_configuration.yaml](https://github.com/graphzc/harbor-operator/blob/v0.2.0/config/samples/harbor_v1alpha1_configuration.yaml).

### Helm chart

- Adds the `Configuration` CRD and its RBAC rules.
- With `rbac.aggregateToDefaultRoles`, the built-in `admin`/`edit`/`view` roles also get access to `configurations`.

### Upgrading from v0.1.0

Nothing changes for existing resources.

- **Helm:** `helm upgrade` installs the new CRD, because the chart ships CRDs as templates.

  ```sh
  helm upgrade harbor-operator oci://ghcr.io/graphzc/charts/harbor-operator --version 0.2.0 \
    -n harbor-operator-system
  ```

- **Kustomize:** run `just install`, then `just IMG=ghcr.io/graphzc/harbor-operator:0.2.0 deploy`.

### For contributors

- **Breaking:** the `Makefile` is gone. Install [just](https://just.systems) and use the recipes with the same names (`just test`, `just lint`, `just kind-e2e`, `just helm-verify`, …). Run `just` to list them all.
- Variables now go before the recipe: `just IMG=<registry>/harbor-operator:<tag> docker-build docker-push`.
- CI workflows install just with `extractions/setup-just@v3`.
- `k8s.io/apiextensions-apiserver` is now a direct dependency.

**Full changelog:** https://github.com/graphzc/harbor-operator/compare/v0.1.0...v0.2.0


## v0.1.0

First release. harbor-operator manages Harbor users, groups, projects and robot accounts as Kubernetes resources.

### Highlights

- Five namespaced resources in `harbor.graphzc.io/v1alpha1`: [HarborConnection](HarborConnection) (`hc`), [User](User) (`hu`), [Group](Group) (`hg`), [Project](Project) (`hp`) and [RobotAccount](RobotAccount) (`hra`).
- **Credentials.** `User` and `RobotAccount` read their password or secret from a Secret you provide and update Harbor when that Secret changes. If you don't provide one, the operator writes the credential to `<name>-harbor-credentials` and recreates that Secret if it's deleted. Status keeps only a bcrypt hash.
- **Project policies.** Scan on push, SBOM generation on push, blocking vulnerable images by severity, Notary or cosign content trust, and a project or system CVE allowlist. Unset policy fields aren't changed in Harbor.
- **Project members.** A non-empty `members` list is authoritative, with the roles `ProjectAdmin`, `Maintainer`, `Developer`, `Guest` and `LimitedGuest`.

### Behavior

- Adoption of existing Harbor objects with the same name.
- Drift correction every 10 minutes and when the connection or a referenced Secret changes.
- `deletionPolicy: Delete` (default) or `Orphan`.
- A `Ready` condition with the reasons `ConnectionError`, `HarborError` and `DeleteError`.
- CEL validation of immutable fields.

### Installation

- Image `ghcr.io/graphzc/harbor-operator:0.1.0` for linux/amd64 and linux/arm64 (distroless, non-root).
- Helm chart `oci://ghcr.io/graphzc/charts/harbor-operator` version `0.1.0`, which installs and upgrades the CRDs. Kustomize manifests are also available.

### Compatibility

Kubernetes 1.25 or later, and Harbor 2.x (tested against 2.15).
