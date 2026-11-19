# Project

Short name: `hp`

A `Project` manages a Harbor project: its visibility, storage quota, security policies, CVE allowlist and members.

## Fields

| Field | Required | Description |
|-------|----------|-------------|
| `harborConnectionRef.name` | yes | The [HarborConnection](HarborConnection) to use. |
| `name` | yes | Project name: lower case, digits, `.`, `_`, `-`. Immutable. |
| `public` | | Public project. Default `false`. |
| `storageQuota` | | Storage limit, for example `50Gi`. Unlimited when left out. |
| `policies.autoScan` | | Scan images on push. |
| `policies.autoSBOMGeneration` | | Generate SBOMs on push. |
| `policies.preventVulnerable` | | Block pulls of images at or above `severity`. |
| `policies.severity` | | `none`, `low`, `medium`, `high` or `critical`. |
| `policies.contentTrust` | | Allow only Notary-signed images. |
| `policies.contentTrustCosign` | | Allow only cosign-signed images. |
| `policies.reuseSysCVEAllowlist` | | Use the system CVE allowlist. |
| `policies.cveAllowlist.items` | | CVE IDs allowed in this project. |
| `policies.cveAllowlist.expiresAt` | | When the allowlist expires. |
| `members[].kind` | | `User` (default) or `Group`. |
| `members[].name` | yes | Username or group name. |
| `members[].role` | yes | `ProjectAdmin`, `Maintainer`, `Developer`, `Guest` or `LimitedGuest`. |
| `deletionPolicy` | | `Delete` (default) or `Orphan`. |

## Status

`projectID`, `storageUsed` and the `Ready` condition.

## Example

```yaml
apiVersion: harbor.graphzc.io/v1alpha1
kind: Project
metadata:
  name: team-a
spec:
  harborConnectionRef: { name: harbor }
  name: team-a
  storageQuota: 50Gi
  policies:
    autoScan: true
    preventVulnerable: true
    severity: high
    cveAllowlist:
      items: [CVE-2024-12345]
  members:
    - name: alice
      role: ProjectAdmin
    - kind: Group
      name: platform-team
      role: Developer
```

## Policies

A policy field you don't set is left as it is in Harbor. Setting a field makes the operator manage it.

## Members

- A non-empty `members` list is authoritative. Members not in the list are removed, except the `HarborConnection` user, whom Harbor adds as the project creator.
- An empty or missing list leaves membership unmanaged.
- Members must already exist in Harbor. You can create them with [User](User) and [Group](Group) resources. Until they exist, the project reports `HarborError`.

## Deleting projects

Harbor won't delete a project that still contains repositories. The `Project` keeps its finalizer and reports `DeleteError` until you delete the repositories. To delete the resource without deleting the project in Harbor, set `deletionPolicy: Orphan` first.
