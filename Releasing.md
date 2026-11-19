# Releasing

Releases are built by GitHub Actions when a semver tag is pushed.

## CI workflows

| Workflow | Runs on | Does |
|----------|---------|------|
| `Tests` | every push and PR | `just test` |
| `Lint` | every push and PR | golangci-lint, and checks that the Helm chart is in sync and lints |
| `E2E Tests` | every push and PR | The scaffolded kustomize deployment test in kind |
| `Build` | PRs, `main`, `v*.*.*` tags | Builds the linux/amd64 and linux/arm64 image and smoke-tests it. Pushes to GHCR except on PRs. On tags, also publishes the chart. |

## Published artifacts

Images go to `ghcr.io/graphzc/harbor-operator`:

- Every push to `main`: `main` and `sha-<short sha>`.
- A tag such as `v0.2.0`: `0.2.0` and `0.2`.

On a tag, the chart is published to `oci://ghcr.io/graphzc/charts/harbor-operator` with the same version (`0.2.0`). Its `appVersion`, and so its default image tag, is set to match.

## Cutting a release

1. Merge the release PR into `main` and wait for CI to pass.
2. Write the release notes and add them to [Release Notes](Release-Notes).
3. Tag `main` and push the tag:

   ```sh
   git switch main && git pull
   git tag v0.3.0 && git push origin v0.3.0
   ```

4. Wait for the `Build` workflow to finish for the tag.
5. Create the GitHub release:

   ```sh
   gh release create v0.3.0 --title "v0.3.0" --notes-file RELEASE_NOTES_v0.3.0.md
   ```

6. Check that the chart installs:

   ```sh
   helm install harbor-operator oci://ghcr.io/graphzc/charts/harbor-operator --version 0.3.0 \
     --namespace harbor-operator-system --create-namespace
   ```

## Package visibility

New GHCR packages are private. To let people pull without credentials, make the `harbor-operator` image and `charts/harbor-operator` chart packages public in the package settings on GitHub. Otherwise, users need `imagePullSecrets` in the chart.

## Don't rewrite tagged history

Avoid force-pushing `main` after a release is tagged. A rewrite leaves the tag pointing at a commit outside `main`'s history, and GitHub auto-closes open pull requests whose base no longer shares history with their branch. Those pull requests can't be reopened.
