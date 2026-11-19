# Group

Short name: `hg`

A `Group` manages a Harbor user group. Groups can be added to projects as members (see [Project](Project)).

## Fields

| Field | Required | Description |
|-------|----------|-------------|
| `harborConnectionRef.name` | yes | The [HarborConnection](HarborConnection) to use. |
| `groupName` | yes | Group name. |
| `groupType` | | `HTTP` (default), `LDAP` or `OIDC`. Immutable. |
| `ldapGroupDN` | for `LDAP` | Distinguished name of the LDAP group. |
| `deletionPolicy` | | `Delete` (default) or `Orphan`. |

## Status

`groupID` and the `Ready` condition.

## Example

```yaml
apiVersion: harbor.graphzc.io/v1alpha1
kind: Group
metadata:
  name: platform-team
spec:
  harborConnectionRef: { name: harbor }
  groupName: platform-team
  groupType: OIDC
```

## Notes

The group type must match Harbor's auth mode: `LDAP` groups with LDAP auth, `OIDC` groups with OIDC auth, `HTTP` groups with HTTP auth. You can set the auth mode with a [Configuration](Configuration).
