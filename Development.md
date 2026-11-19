# Development

harbor-operator is built with Operator SDK and controller-runtime.

## Prerequisites

- Go 1.27
- [just](https://just.systems)
- Operator SDK 1.42
- Docker, kubectl, Helm
- kind, for the end-to-end tests

Go tools (controller-gen, golangci-lint, envtest and others) are installed into `bin/` at pinned versions when a recipe first needs them.

## Common recipes

Run `just` to list every recipe.

```sh
just test        # unit + envtest controller tests (uses an in-memory fake Harbor)
just lint        # golangci-lint
just kind-e2e    # Helm chart + operator against a real Harbor in kind
just run         # run the controller locally against the current kubeconfig
```

Variables go before the recipe name, or in the environment:

```sh
just IMG=<registry>/harbor-operator:<tag> docker-build docker-push
IMG=<registry>/harbor-operator:<tag> just deploy
```

Releases up to v0.1.0 used a Makefile. It was replaced by the justfile in v0.2.0, and the recipes kept the same names.

## Repository layout

| Path | Contents |
|------|----------|
| `api/v1alpha1` | CRD types |
| `internal/controller` | Reconcilers, one per resource |
| `internal/harbor` | Minimal Harbor v2.0 REST client |
| `internal/harbor/harbortest` | In-memory fake Harbor used by the tests |
| `charts/harbor-operator` | Helm chart |
| `config/` | Kustomize manifests, RBAC and samples |
| `hack/kind-e2e.sh` | End-to-end test script |

## Changing the API or RBAC

After changing the API types or RBAC markers, regenerate the manifests, the deepcopy code and the chart:

```sh
just manifests generate helm-sync
```

The CRD templates and the manager's ClusterRole rules in the chart are generated, so don't edit them by hand. `just helm-verify` fails when the chart is out of date, and CI runs it.

## Adding a resource

Use the existing resources as the pattern. The v0.2.0 `Configuration` resource touched these places:

1. The type in `api/v1alpha1`, with kubebuilder markers for the short name, print columns and CEL validation.
2. The reconciler in `internal/controller`, registered in `cmd/main.go`.
3. Any new Harbor API calls in `internal/harbor`, plus support in the fake server in `internal/harbor/harbortest`.
4. Controller tests in `internal/controller`, and a sample in `config/samples`.
5. `just manifests generate helm-sync`, then the admin/editor/viewer roles and the chart's aggregate roles.
6. The resource's documentation in `README.md` and `docs/resources.md`.

See [Testing](Testing) for how to test the change.
