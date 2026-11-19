# HarborConnection

Short name: `hc`

A `HarborConnection` tells the operator how to reach a Harbor instance. Every other resource names one in the same namespace through `spec.harborConnectionRef`.

## Fields

| Field | Required | Description |
|-------|----------|-------------|
| `url` | yes | Harbor URL, `http://` or `https://`. |
| `username` | | Admin username. Default `admin`. |
| `passwordSecretRef.name` / `.key` | yes | Secret holding the admin password. The key defaults to `password`. |
| `insecureSkipVerify` | | Skip TLS verification. |
| `caSecretRef.name` / `.key` | | Secret holding a PEM CA bundle, for Harbor behind a private CA. |

## Status

`harborVersion`, `authMode`, `lastCheckedTime` and the `Ready` condition.

`Ready` is `True` only when the credentials belong to a Harbor system administrator.

## Example

```sh
kubectl create secret generic harbor-admin --from-literal=password='<admin password>'
kubectl create secret generic harbor-ca --from-file=ca.crt=./ca.crt
```

```yaml
apiVersion: harbor.graphzc.io/v1alpha1
kind: HarborConnection
metadata:
  name: harbor
spec:
  url: https://harbor.example.com
  passwordSecretRef:
    name: harbor-admin
  caSecretRef:
    name: harbor-ca
    key: ca.crt
```

## Notes

- Changing the connection or its Secret reconciles every resource that uses it.
- If the connection or its Secret is deleted, resources that use it report `ConnectionError`. Deleting those resources then releases them without cleaning up Harbor.
- The connection user can't be managed as a [User](User).
