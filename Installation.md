# Installation

The operator is installed with its Helm chart (recommended) or with kustomize. Both install the CRDs, the controller and its RBAC.

## Helm

### From a release

Each release publishes the image and the chart to GHCR:

```sh
helm install harbor-operator oci://ghcr.io/graphzc/charts/harbor-operator --version 0.2.0 \
  --namespace harbor-operator-system --create-namespace

kubectl -n harbor-operator-system rollout status deploy/harbor-operator
```

The chart's default image is `ghcr.io/graphzc/harbor-operator` at the chart's version.

### From source

Build and push your own image, then install the chart from the checkout:

```sh
just IMG=<registry>/harbor-operator:<tag> docker-build docker-push

helm install harbor-operator ./charts/harbor-operator \
  --namespace harbor-operator-system --create-namespace \
  --set image.repository=<registry>/harbor-operator \
  --set image.tag=<tag>
```

### Chart values

The most commonly changed values are listed below. The [chart README](https://github.com/graphzc/harbor-operator/blob/main/charts/harbor-operator/README.md) lists all of them.

| Key | Default | Description |
|-----|---------|-------------|
| `image.repository` | `ghcr.io/graphzc/harbor-operator` | Operator image. |
| `image.tag` | chart `appVersion` | Image tag. |
| `imagePullSecrets` | `[]` | Secrets for pulling the image, if the package is private. |
| `watchNamespaces` | `[]` | Namespaces to manage. Empty means all namespaces. |
| `replicaCount` | `1` | Replicas. Only the elected leader reconciles. |
| `leaderElection.enabled` | `true` | Required when `replicaCount > 1`. |
| `crds.install` | `true` | Install and upgrade the CRDs with the chart. |
| `crds.keep` | `true` | Keep the CRDs when the chart is uninstalled. |
| `rbac.aggregateToDefaultRoles` | `true` | Let the built-in `admin`/`edit` roles manage Harbor resources and `view` read them. |
| `metrics.enabled` | `true` | Expose metrics through the `<release>-metrics` Service. |
| `metrics.secure` | `true` | Serve metrics over HTTPS with Kubernetes authn/authz. |
| `logging.level` | `info` | `debug`, `info` or `error`. |

### Watching specific namespaces

By default the operator watches and caches every Secret in the cluster, because resources refer to Secrets by name. In large clusters, limit it to the namespaces that hold Harbor resources:

```yaml
watchNamespaces:
  - platform
  - team-a
```

The ClusterRole stays cluster-wide. `watchNamespaces` only limits what the operator watches and acts on.

### CRDs

The chart ships the CRDs as templates rather than in a `crds/` directory, so `helm upgrade` updates them along with the operator.

- Set `crds.install: false` if you manage CRDs separately.
- `crds.keep: true` (the default) leaves the CRDs in place on `helm uninstall`. Deleting a CRD deletes every resource of that kind, and their finalizers would then delete the matching objects in Harbor.

## Kustomize

```sh
just install                                               # install the CRDs
just IMG=ghcr.io/graphzc/harbor-operator:0.2.0 deploy      # deploy the controller
```

## Upgrading

```sh
helm upgrade harbor-operator oci://ghcr.io/graphzc/charts/harbor-operator --version <version> \
  -n harbor-operator-system
```

Read the [release notes](Release-Notes) first. Upgrading from v0.1.0 to v0.2.0 adds the `Configuration` CRD and doesn't change existing resources.

## Uninstalling

Delete your Harbor resources first if you want their Harbor objects removed, because the finalizers need the operator running. Then:

```sh
helm uninstall harbor-operator -n harbor-operator-system
```

With kustomize, run `just undeploy` and `just uninstall`.

## Next

Connect the operator to Harbor: [Getting Started](Getting-Started).
