# Troubleshooting

Start with the resource's `Ready` condition:

```sh
kubectl get hc,hu,hg,hp,hra,hcfg
kubectl describe project team-a
```

Then check the operator's logs:

```sh
kubectl -n harbor-operator-system logs deploy/harbor-operator
```

For more detail, set the chart value `logging.level: debug`.

## `HarborConnection` isn't Ready

| Symptom | Cause |
|---------|-------|
| 401 from Harbor | Wrong username or password in the Secret. |
| Connection refused or timeout | The URL is wrong or not reachable from the operator's pod. Check NetworkPolicies and DNS. |
| TLS or certificate error | Harbor uses a private CA. Set `caSecretRef` to a Secret with the PEM bundle. |
| Not a system administrator | The connection user must be a Harbor system administrator. |

## `ConnectionError`

A referenced object is missing: the `HarborConnection` named in `harborConnectionRef`, its password Secret, or a Secret the resource references. All of them must be in the same namespace as the resource. The operator retries every 30 seconds.

If you set `watchNamespaces` in the chart, make sure the resource's namespace is in the list.

## `HarborError`

Harbor rejected a request, and the condition message contains Harbor's error. Common cases:

- **Password or robot secret rejected:** it must be 8–128 characters with at least one upper-case letter, one lower-case letter and one digit.
- **Project member not found:** members must already exist in Harbor. Create them with [User](User) or [Group](Group) resources.
- **`User` fails to create:** Harbor must use database auth (`db_auth`).
- **Group type mismatch:** the group type must match Harbor's auth mode.
- **`Configuration` key rejected:** check the key is the camelCase form of a Harbor key, that it isn't set through Harbor's environment variables, and that the value is valid. See [Configuration](Configuration#keys).
- **`authMode` change rejected:** Harbor only allows it while `admin` is the only user.

## Project stuck deleting (`DeleteError`)

Harbor won't delete a project that still contains repositories. Delete the repositories in Harbor, or set `deletionPolicy: Orphan` on the `Project` to remove it from Kubernetes without deleting the Harbor project.

## Resource stuck deleting with no error

Finalizers need the operator running. If you uninstalled the operator first, reinstall it and delete the resources again. If the `HarborConnection` or its Secret is already gone, the operator releases the resource without cleaning up Harbor.

## Changes in Harbor keep getting reverted

That's drift correction: the operator reconciles every resource every 10 minutes. Make the change in the Kubernetes resource instead. For `Project` policies and `Configuration`, only the fields and keys you set are managed, so you can leave a setting out of the spec to manage it in Harbor.

## Image or chart pull fails with 401 or 403

New GHCR packages are private. Make the `harbor-operator` image and `charts/harbor-operator` packages public in GitHub's package settings, or set `imagePullSecrets` in the chart.
