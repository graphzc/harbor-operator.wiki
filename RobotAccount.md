# RobotAccount

Short name: `hra`

A `RobotAccount` manages a Harbor robot account, either system-level (across projects) or project-level.

## Fields

| Field | Required | Description |
|-------|----------|-------------|
| `harborConnectionRef.name` | yes | The [HarborConnection](HarborConnection) to use. |
| `name` | yes | Robot name without the `robot$` prefix. Immutable. |
| `level` | | `system` (default) or `project`. Immutable. |
| `project` | for `project` level | The project the robot belongs to. |
| `description` | | Description. |
| `duration` | | Lifetime in days. `-1` (default) never expires. |
| `disabled` | | Disable the robot. |
| `permissions[].kind` | | `project` (default) or `system`. |
| `permissions[].namespace` | | Project name, `*` for all projects, or `/` for system permissions. Ignored for project robots, which always use their own project. |
| `permissions[].access[]` | yes | `resource`/`action` pairs, for example `repository`/`pull`, with an optional `effect` (`allow` or `deny`). |
| `secretRef` | | Secret key holding the robot secret. Leave it out to use the secret Harbor generates. |
| `generatedSecret.name` | | Name of the generated Secret. Default `<metadata.name>-harbor-credentials`. |
| `deletionPolicy` | | `Delete` (default) or `Orphan`. |

## Status

`robotID`, `fullName` (the login name, for example `robot$team-a+ci`), `expiresAt`, `secretName`, `secretHash` and the `Ready` condition.

## Common access pairs

| Resource | Actions |
|----------|---------|
| `repository` | `pull`, `push`, `delete`, `list` |
| `artifact` | `read`, `list`, `delete` |
| `tag` | `create`, `delete`, `list` |
| `scan` | `create`, `read` |
| `helm-chart` | `read` |

## Examples

Project robot for CI:

```yaml
apiVersion: harbor.graphzc.io/v1alpha1
kind: RobotAccount
metadata:
  name: team-a-ci
spec:
  harborConnectionRef: { name: harbor }
  name: ci
  level: project
  project: team-a
  permissions:
    - access:
        - { resource: repository, action: pull }
        - { resource: repository, action: push }
```

System robot that can pull from every project:

```yaml
apiVersion: harbor.graphzc.io/v1alpha1
kind: RobotAccount
metadata:
  name: puller
spec:
  harborConnectionRef: { name: harbor }
  name: puller
  permissions:
    - namespace: "*"
      access:
        - { resource: repository, action: pull }
```

## Credentials

- The login name is in `status.fullName` and in the `username` key of the generated Secret.
- Changing the referenced Secret sets the new secret in Harbor, which is how you rotate it.
- If the generated Secret is deleted, the operator recreates it with either the current secret or a new one from Harbor.
- Robot secrets must be 8–128 characters with at least one upper-case letter, one lower-case letter and one digit.
