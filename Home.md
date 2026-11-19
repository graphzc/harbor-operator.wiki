# harbor-operator

harbor-operator is a Kubernetes operator that manages [Harbor](https://github.com/goharbor/harbor) users, groups, projects, robot accounts and system configuration as Kubernetes resources. You describe what you want in YAML, and the operator creates it in Harbor, keeps it in sync and cleans it up when you delete the resource.

Current release: **v0.2.0** ([release notes](Release-Notes)).

## Resources

All resources are namespaced and belong to the `harbor.graphzc.io/v1alpha1` API group.

| Kind | Short name | Manages |
|------|------------|---------|
| [HarborConnection](HarborConnection) | `hc` | The connection to a Harbor instance. Every other resource refers to one. |
| [User](User) | `hu` | Harbor user accounts (database auth mode only). |
| [Group](Group) | `hg` | User groups: `HTTP`, `LDAP` or `OIDC`. |
| [Project](Project) | `hp` | Projects, with visibility, storage quota, security policies, CVE allowlist and members. |
| [RobotAccount](RobotAccount) | `hra` | System-level or project-level robot accounts and their permissions. |
| [Configuration](Configuration) | `hcfg` | Harbor system settings such as auth mode, OIDC/LDAP and project creation restriction. New in v0.2.0. |

## Where to start

- **Trying it out:** [Installation](Installation), then [Getting Started](Getting-Started).
- **Writing resources:** [Concepts](Concepts) covers the behavior all resources share (credentials, adoption, drift correction, deletion), and each resource has its own reference page.
- **Something isn't `Ready`:** see [Troubleshooting](Troubleshooting).
- **Contributing:** [Development](Development), [Testing](Testing) and [Releasing](Releasing).

## Requirements

- Kubernetes 1.25 or later
- Harbor 2.x (tested against Harbor 2.15)
- A Harbor system administrator account for the operator to connect with
