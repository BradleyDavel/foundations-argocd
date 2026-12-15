<p align="center">
  <img src="docs/assets/foundations-brick.webp" width="148" alt="Foundations">
</p>

<h1 align="center">FOUNDATIONS · Argo CD</h1>

<p align="center">Deploy Argo CD on Kubernetes and manage applications across environments with Helmfile.</p>

<p align="center">
  <a href="#deploy-and-sync"><img src="https://img.shields.io/badge/GitOps-Argo_CD-EF7B4D?style=flat-square" alt="GitOps · Argo CD"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License MIT"></a>
</p>

<p align="center">
  <strong>English</strong> &nbsp;·&nbsp; <a href="docs/README.es.md">Español</a> &nbsp;·&nbsp; <a href="docs/README.fr.md">Français</a> &nbsp;·&nbsp; <a href="docs/README.pt-BR.md">Português (Brasil)</a> &nbsp;·&nbsp; <a href="docs/README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#before-you-deploy">Before you deploy</a> &nbsp;·&nbsp; <a href="#sync-policies">Sync policies</a> &nbsp;·&nbsp; <a href="#contributing">Contributing</a>
</p>

[Helmfile](helmfile.yaml) installs Argo CD and five parent Applications in the `argocd` namespace. Each parent manages one stack.

**Sync is automatic by default.** Each parent creates or updates child Applications. Each child deploys its Helm chart.

```mermaid
flowchart TD
    User -->|HTTPS 443| ALB[Internal ALB]
    ALB -->|HTTPS 443| Server[Argo CD server]
    User -->|Run| Helmfile
    Helmfile -->|Install first| Server
    Helmfile -->|Create parent| Parent[dev-stack]
    Parent -->|Read from Git| Inventory[apps/environments/dev.yaml]
    Parent -->|Stack sync| Child[dev-microservice-one]
    Child -->|Read from Git| Chart[microservice-one/deploy/chart]
    Child -->|Application sync| Workload[Workload in dev namespace]
```

## Before you deploy

Use Helm, Helmfile and the Helm Diff plugin. Select the target Kubernetes context and run commands from the repository root.

1. **Configure ingress** in [server/values.yaml](server/values.yaml). Set `global.domain` and replace the ACM certificate ARN placeholder. Check the ALB group `internal-albs` and rule order `1`.
2. **Choose your stacks** in [stack/values.yaml](stack/values.yaml). Set `repoURL` to this project's Git URL. Edit the `stacks` list at the bottom.
3. **Configure workloads** in [apps/environments/](apps/environments/). Replace the mock applications and `github-org-name` URLs. Check chart paths, revisions and destination namespaces.
4. **Publish the application lists to Git.** Helmfile reads [stack/](stack/) locally. Argo CD reads [apps/](apps/) from `main` by default.

[Restrict write access](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/) to the repository that defines the Applications. For [private repositories](#private-github-repositories), configure credentials before the first sync.

### Ingress and TLS

The default ingress uses the AWS Load Balancer Controller and ExternalDNS. The ingress, DNS record, Argo CD URL and notification links all use `global.domain`.

| Connection | TLS settings |
| --- | --- |
| User to ALB | ACM supplies the certificate. `server.ingress.tls: false` omits the Kubernetes TLS Secret reference. |
| ALB to Argo CD | The ALB uses `backend-protocol: HTTPS`. Keep `configs.params.server.insecure: false` to enable TLS on the server. |

## Deploy and sync

> **Keep `selectedEnvironment: all` when upgrading a multi-stack release.** Changing the environment or region filter can remove parents. The [deletion finalizer](https://argo-cd.readthedocs.io/en/stable/user-guide/app_deletion/) can then delete their child Applications.

| Scope | Command |
| --- | --- |
| Install or update Argo CD, then the stacks | `helmfile apply` |
| Install or update Argo CD only | `helmfile -l name=argocd apply` |
| Update the stacks after Argo CD is installed | `helmfile -l name=argocd-stack apply` |

Open `https://<global.domain>` and check the child Applications under `dev-stack`. Confirm that each reaches `Synced` and `Healthy`.

## Manage applications

**If you only change an application list, skip `helmfile apply`.** By default, Argo CD syncs the changes after the merge.

| Parent | Application list | Workload revision | Destination namespace |
| --- | --- | --- | --- |
| `platform-stack` | [platform.yaml](apps/environments/platform.yaml) | `main` | `monitoring` |
| `dev-stack` | [dev.yaml](apps/environments/dev.yaml) | `develop` | `dev` |
| `qa-stack` | [qa.yaml](apps/environments/qa.yaml) | `qa` | `qa` |
| `uat-stack` | [uat.yaml](apps/environments/uat.yaml) | `uat` | `uat` |
| `prod-stack` | [prod.yaml](apps/environments/prod.yaml) | `main` | `prod` |

All examples target the local cluster. The platform stack runs Foundations Monitoring in central mode with `region/uk.yaml`. The other stacks each list `microservice-one`, `microservice-two`, `worker-one` and `worker-two`.

### Add a workload

1. Add an entry under `applications` in each target environment. Set `name`, `repoURL`, `path` and `targetRevision`.
2. Check the release name. In dev, `microservice-one` creates the Application `dev-microservice-one`. The Helm release name stays `microservice-one` unless you set `releaseName`.
3. Check any `valueFiles` paths. Parent paths start at `apps/`. Child paths start at the workload chart.

Preview the dev Applications before merging.

```sh
helm template dev-stack ./apps --namespace argocd -f apps/environments/dev.yaml
```

## Sync policies

Set both policies in [stack/values.yaml](stack/values.yaml). Automatic sync, pruning and self-healing are enabled by default for all stacks, including production.

| Policy | `rootSyncPolicy` (AKA Stack sync) | `workloadSyncPolicy` (AKA Application sync) |
| --- | --- | --- |
| Controls | How a parent manages child Applications | How a child deploys Kubernetes resources |
| Example change | Add `microservice-three` to [dev.yaml](apps/environments/dev.yaml) on `main`. | Update the image in the `microservice-one` chart on `develop`. |
| `automated: false` | Sync `dev-stack` to create the Application. | Sync `dev-microservice-one` to deploy the image. |
| `automated: true` | Argo CD creates `dev-microservice-three`. | Argo CD deploys the new image. |

The parent passes `workloadSyncPolicy` as Helm parameters. These override `syncPolicy` in the environment file.

## Optional integrations

These integrations use External Secrets Operator and the `aws-secrets` ClusterSecretStore by default. Use secret names or parameter paths for `remoteKey`. Keep secret values out of Git.

### Private GitHub repositories

Enable `repositoryCredentials` in [stack/values.yaml](stack/values.yaml). Set `url` to the organisation URL with a trailing slash. Set `remoteKey` and check the `properties` mapping for the GitHub App ID, installation ID and private key. Grant the app read-only Contents access to the required repositories.

### OIDC and Slack

Add each adapted file after `server/values.yaml` in the `argocd` release's `values` list in [helmfile.yaml](helmfile.yaml).

- **[OIDC](examples/oidc.yaml)** — Set the issuer, client ID, group mapping and secret reference. This example disables Dex.
- **[Slack](examples/notifications.yaml)** — Set the region. Enable `argocdNotifications` in the stack and set its `remoteKey`. The ExternalSecret merges the webhook into the existing `argocd-notifications-secret`. Alerts and recovery messages apply to Applications labelled `env=prod`.

## License

This project uses the [MIT License](LICENSE).

## Contributing

Pull requests are welcome. Describe the change, the stacks it affects and how you verified it. [Browse pull requests or open a new one](https://github.com/BradleyDavel/foundations-argocd/pulls).
