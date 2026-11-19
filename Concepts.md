# Concepts

This page covers the behavior that all resources share. Each resource's own page covers its fields and any exceptions.

## Connections

Every resource except `HarborConnection` names a [HarborConnection](HarborConnection) in the same namespace:

```yaml
spec:
  harborConnectionRef:
    name: harbor
```

Secret references always point to Secrets in the same namespace as the resource.

## Status

Each resource reports a `Ready` condition, and `kubectl get` shows it along with the Harbor IDs. When `Ready` is `False`, the reason says why:

| Reason | Meaning |
|--------|---------|
| `ConnectionError` | A referenced object (the connection or a Secret) is missing. Retried every 30 seconds. |
| `HarborError` | Harbor rejected a request. The message contains Harbor's error. |
| `DeleteError` | Harbor refused a deletion. Only projects report this. |

See [Troubleshooting](Troubleshooting) for common causes.

## Adoption

If an object with the same name already exists in Harbor, the operator takes it over and updates it to match the spec. You can bring existing Harbor objects under management by creating matching resources.

## Drift correction

Every resource is reconciled every 10 minutes, so changes made directly in Harbor are reverted. Resources are also reconciled when their spec, their `HarborConnection`, or a Secret they reference changes.

## Deletion

`spec.deletionPolicy` decides what happens in Harbor when you delete a resource:

- `Delete` (the default) removes the Harbor object.
- `Orphan` leaves it in Harbor.

If the `HarborConnection` or its Secret no longer exists, the resource is released without cleaning up Harbor.

`Configuration` has no `deletionPolicy`. Harbor has only one configuration, so deleting a `Configuration` always leaves the settings in place.

## Credentials

`User` and `RobotAccount` get their credential in one of two ways.

**Referenced.** Set `passwordSecretRef` (User) or `secretRef` (RobotAccount) to a key in an existing Secret. When the Secret value changes, the operator applies the new value in Harbor. Use this to rotate credentials.

**Generated.** Leave the reference out. The operator writes the credential to a Secret named by `generatedSecret.name` (default `<metadata.name>-harbor-credentials`), with the keys `username` and `password`.

- For users, the operator generates the password.
- For robots, the Secret holds the secret Harbor generated.
- The Secret is owned by the resource and deleted with it. If you delete the Secret, the operator recreates it.
- The operator won't overwrite a Secret it doesn't own.

Harbor requires passwords and robot secrets to be 8–128 characters, with at least one upper-case letter, one lower-case letter and one digit.

Status keeps only a bcrypt hash of the applied credential, never the credential itself.

## Immutable fields

Some fields can't change after creation. CEL validation rejects changes to:

- User `username`
- Project `name`
- RobotAccount `name` and `level`
- Group `groupType`

To change one of these, delete the resource and create a new one.

## The connection user

The `HarborConnection` user can't be managed as a `User`, so the operator can never change the password it connects with. The connection user is also never removed from project members.
