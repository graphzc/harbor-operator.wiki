# Getting Started

This guide connects an installed operator to Harbor, creates a project, and creates a robot account that CI can push images with. It assumes you've already followed [Installation](Installation).

## Before you start

- You need a Harbor system administrator account for the operator.
- `User` resources need Harbor's database auth mode (`db_auth`).
- Groups must match the auth mode in use: `LDAP` groups with LDAP auth, `OIDC` groups with OIDC auth, `HTTP` groups with HTTP auth.

## 1. Connect to Harbor

Create the admin password Secret and a `HarborConnection` in the namespace where you'll create Harbor resources:

```sh
kubectl create namespace platform
kubectl -n platform create secret generic harbor-admin \
  --from-literal=password='<admin password>'
```

```yaml
apiVersion: harbor.graphzc.io/v1alpha1
kind: HarborConnection
metadata:
  name: harbor
  namespace: platform
spec:
  url: https://harbor.example.com
  passwordSecretRef:
    name: harbor-admin
```

```sh
kubectl -n platform get harborconnection harbor
# NAME     URL                          VERSION   READY
# harbor   https://harbor.example.com   v2.15.4   True
```

If `READY` is `False`, run `kubectl describe` to see why. Common causes are a wrong password (401), an unreachable URL, or a user that isn't a system administrator. If Harbor uses a private CA, put the PEM bundle in a Secret and set `spec.caSecretRef: {name: harbor-ca, key: ca.crt}`.

## 2. Create a project

```yaml
apiVersion: harbor.graphzc.io/v1alpha1
kind: Project
metadata:
  name: team-a
  namespace: platform
spec:
  harborConnectionRef:
    name: harbor
  name: team-a
  storageQuota: 50Gi
  policies:
    autoScan: true
    preventVulnerable: true
    severity: high
```

## 3. Create a robot account for CI

```yaml
apiVersion: harbor.graphzc.io/v1alpha1
kind: RobotAccount
metadata:
  name: team-a-ci
  namespace: platform
spec:
  harborConnectionRef:
    name: harbor
  name: ci
  level: project
  project: team-a
  permissions:
    - access:
        - { resource: repository, action: pull }
        - { resource: repository, action: push }
```

Harbor generates the robot's secret, and the operator stores it in the Secret `team-a-ci-harbor-credentials`:

```sh
kubectl -n platform get robotaccount team-a-ci
# NAME        ROBOT             LEVEL     PROJECT   READY
# team-a-ci   robot$team-a+ci   project   team-a    True

user=$(kubectl -n platform get secret team-a-ci-harbor-credentials -o jsonpath='{.data.username}' | base64 -d)
kubectl -n platform get secret team-a-ci-harbor-credentials -o jsonpath='{.data.password}' | base64 -d |
  docker login harbor.example.com -u "$user" --password-stdin
```

## Next steps

- [Concepts](Concepts): how credentials, adoption, drift correction and deletion work.
- [Configuration](Configuration): manage Harbor's system settings, such as OIDC login.
- [config/samples](https://github.com/graphzc/harbor-operator/tree/main/config/samples): one example of each resource.
