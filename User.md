# User

Short name: `hu`

A `User` manages a Harbor user account. Harbor must use database authentication (`db_auth`).

## Fields

| Field | Required | Description |
|-------|----------|-------------|
| `harborConnectionRef.name` | yes | The [HarborConnection](HarborConnection) to use. |
| `username` | yes | Harbor username. Immutable. |
| `email` | yes | Email address. |
| `realName` | | Display name. Defaults to `username`. |
| `comment` | | Comment. |
| `sysAdmin` | | Grant system administrator. |
| `passwordSecretRef` | | Secret key holding the password. Leave it out to have one generated. |
| `generatedSecret.name` | | Name of the generated Secret. Default `<metadata.name>-harbor-credentials`. |
| `deletionPolicy` | | `Delete` (default) or `Orphan`. |

## Status

`userID`, `secretName`, `passwordHash` (bcrypt) and the `Ready` condition.

## Examples

Generated password:

```yaml
apiVersion: harbor.graphzc.io/v1alpha1
kind: User
metadata:
  name: alice
spec:
  harborConnectionRef: { name: harbor }
  username: alice
  email: alice@example.com
```

The password is in the Secret `alice-harbor-credentials`.

Password from your own Secret:

```yaml
apiVersion: harbor.graphzc.io/v1alpha1
kind: User
metadata:
  name: bob
spec:
  harborConnectionRef: { name: harbor }
  username: bob
  email: bob@example.com
  realName: Bob
  passwordSecretRef:
    name: bob-password
    key: password
```

## Notes

- Changing the referenced Secret changes the password in Harbor.
- Passwords must be 8–128 characters with at least one upper-case letter, one lower-case letter and one digit.
- The `HarborConnection` user can't be managed as a `User`.
- See [Concepts](Concepts#credentials) for how generated Secrets behave.
