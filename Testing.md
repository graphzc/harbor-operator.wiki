# Testing

There are three levels of tests.

| Command | What it runs | Needs |
|---------|--------------|-------|
| `just test` | Unit tests, and controller tests in envtest against an in-memory fake Harbor | Go |
| `just lint` | golangci-lint | Go |
| `just kind-e2e` | The Helm chart and operator against a real Harbor in kind | Docker, kind, kubectl, helm, curl, python3 |

## Controller tests

`just test` downloads the envtest binaries (kube-apiserver and etcd), starts the controllers, and runs them against [harbortest](https://github.com/graphzc/harbor-operator/blob/main/internal/harbor/harbortest/server.go), an in-memory Harbor API. The tests also dry-run every manifest in `config/samples` against the CRD schemas.

The fake copies the Harbor behavior that the controllers depend on. For example, single `GET /usergroups/{id}` responses have no ID, `GET /robots` lists only system robots unless a project is selected, and setting a password to its current value is rejected. When the real Harbor behaves differently from the fake, update the fake and add a test.

## End-to-end tests in kind

```sh
just kind-e2e                    # creates and deletes the cluster
KEEP_CLUSTER=true just kind-e2e  # keeps the cluster for inspection; reruns reuse it
```

[hack/kind-e2e.sh](https://github.com/graphzc/harbor-operator/blob/main/hack/kind-e2e.sh) does the following:

1. Creates the kind cluster `harbor-operator-e2e`.
2. Installs Harbor with the official `harbor/harbor` chart, without persistence or Trivy.
3. Builds the operator image, loads it into kind, and installs `charts/harbor-operator` with `watchNamespaces` set to the test namespace.
4. Applies every sample in `config/samples` and waits for `Ready`.
5. Verifies the results through the Harbor API, including logging in with the generated credentials and checking the robot tokens' permissions.
6. Rotates the system robot's Secret and checks that the new secret works and the old one is rejected.
7. Updates the project: makes it public, removes the group member and changes a role.
8. Deletes everything and checks the objects are gone from Harbor and the generated Secrets are garbage collected.

The script always passes `--context kind-<cluster>`, so it never touches your current kubectl context.

### Environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `KIND_CLUSTER` | `harbor-operator-e2e` | kind cluster name. |
| `KEEP_CLUSTER` | `false` | `true` keeps the cluster afterwards. |
| `HARBOR_CHART_VERSION` | `1.19.4` | goharbor/harbor chart version. |
| `HARBOR_VERSION` | `v2.15.4` | Harbor image tag matching the chart. |
| `LOCAL_PORT` | `18080` | Local port forwarded to Harbor. |

### Apple silicon

Harbor publishes `linux/amd64` images only, so on Apple silicon they run under Docker Desktop's emulation. It's slower but works. Give Docker at least 6 GB of memory. The first run downloads about 1 GB of images and takes around 10 minutes. Reruns with `KEEP_CLUSTER=true` take about 2 minutes.

### Inspecting a kept cluster

```sh
kubectl --context kind-harbor-operator-e2e -n harbor-operator-system logs deploy/harbor-operator
kubectl --context kind-harbor-operator-e2e -n harbor port-forward svc/harbor 18080:80
# Harbor UI and API: http://localhost:18080 (admin / Harbor12345)
kind delete cluster --name harbor-operator-e2e
```

## CI

Every push and pull request runs the `Tests`, `Lint` and `E2E Tests` workflows. See [Releasing](Releasing) for the `Build` workflow.
