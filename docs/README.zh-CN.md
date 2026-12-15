<p align="center">
  <img src="assets/foundations-brick.webp" width="148" alt="Foundations">
</p>

<h1 align="center">FOUNDATIONS · Argo CD</h1>

<p align="center">使用 Helmfile 在 Kubernetes 上部署 Argo CD，并管理多个环境中的应用。</p>

<p align="center">
  <a href="#部署与同步"><img src="https://img.shields.io/badge/GitOps-Argo_CD-EF7B4D?style=flat-square" alt="GitOps · Argo CD"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="许可证 MIT"></a>
</p>

<p align="center">
  <a href="../README.md">English</a> &nbsp;·&nbsp; <a href="README.es.md">Español</a> &nbsp;·&nbsp; <a href="README.fr.md">Français</a> &nbsp;·&nbsp; <a href="README.pt-BR.md">Português (Brasil)</a> &nbsp;·&nbsp; <strong>简体中文</strong>
</p>

<p align="center">
  <a href="#部署前的准备">部署前的准备</a> &nbsp;·&nbsp; <a href="#同步策略">同步策略</a> &nbsp;·&nbsp; <a href="#参与贡献">参与贡献</a>
</p>

[Helmfile](../helmfile.yaml) 在 `argocd` 命名空间中安装 Argo CD 并创建五个父应用。每个父应用管理一个应用栈。

**默认启用自动同步。** 父应用负责创建或更新子应用。每个子应用部署自己的 Helm Chart。

```mermaid
flowchart TD
    User[用户] -->|HTTPS 443| ALB[内部 ALB]
    ALB -->|HTTPS 443| Server[Argo CD 服务器]
    User -->|运行| Helmfile
    Helmfile -->|先安装| Server
    Helmfile -->|创建父应用| Parent[dev-stack]
    Parent -->|从 Git 读取| Inventory[apps/environments/dev.yaml]
    Parent -->|同步应用栈| Child[dev-microservice-one]
    Child -->|从 Git 读取| Chart[microservice-one/deploy/chart]
    Child -->|同步应用| Workload[dev 命名空间中的工作负载]
```

## 部署前的准备

准备好 Helm、Helmfile 和 Helm Diff 插件。选择目标 Kubernetes 上下文，在仓库根目录下执行命令。

1. 在 [server/values.yaml](../server/values.yaml) 中**配置 Ingress**。设置 `global.domain`，并将占位符替换为 ACM 证书的 ARN。检查 ALB 组名 `internal-albs` 和规则顺序 `1`。
2. 在 [stack/values.yaml](../stack/values.yaml) 中**选择应用栈**。将 `repoURL` 设为本项目的 Git 地址。编辑文件末尾的 `stacks` 列表。
3. 在 [apps/environments/](../apps/environments/) 中**配置工作负载**。替换示例应用和包含 `github-org-name` 的地址。检查 Chart 路径、目标版本和目标命名空间。
4. **将应用列表提交并推送到 Git 仓库。** Helmfile 从本地读取 [stack/](../stack/)。Argo CD 默认从 `main` 分支读取 [apps/](../apps/)。

请[限制对应用配置仓库的写入权限](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/)。如果使用[私有仓库](#github-私有仓库)，请在首次同步前配置凭据。

### Ingress 和 TLS

默认的 Ingress 配置使用 AWS Load Balancer Controller 和 ExternalDNS。Ingress、DNS 记录、Argo CD 地址和通知链接都使用 `global.domain`。

| 连接 | TLS 配置 |
| --- | --- |
| 用户到 ALB | ACM 提供证书。设置 `server.ingress.tls: false` 后，Ingress 不再引用 Kubernetes TLS Secret。 |
| ALB 到 Argo CD | ALB 使用 `backend-protocol: HTTPS`。保留 `configs.params.server.insecure: false` 以启用服务器端 TLS。 |

## 部署与同步

> **升级包含多个应用栈的 Helm 发布时，请保留 `selectedEnvironment: all`。** 更改环境或区域筛选条件可能导致父应用被移除。Argo CD 的[删除终结器](https://argo-cd.readthedocs.io/en/stable/user-guide/app_deletion/) 随后可能一并删除子应用。

| 操作 | 命令 |
| --- | --- |
| 先安装或更新 Argo CD，再安装或更新应用栈 | `helmfile apply` |
| 仅安装或更新 Argo CD | `helmfile -l name=argocd apply` |
| 在已安装 Argo CD 的集群中更新应用栈 | `helmfile -l name=argocd-stack apply` |

打开 `https://<global.domain>`，查看 `dev-stack` 下的子应用。确认每个子应用都达到 `Synced` 和 `Healthy` 状态。

## 管理应用

**如果只更改应用列表，可以跳过 `helmfile apply`。** 默认情况下，Argo CD 会在合并后自动同步更改。

| 父应用 | 应用列表 | 工作负载分支 | 目标命名空间 |
| --- | --- | --- | --- |
| `platform-stack` | [platform.yaml](../apps/environments/platform.yaml) | `main` | `monitoring` |
| `dev-stack` | [dev.yaml](../apps/environments/dev.yaml) | `develop` | `dev` |
| `qa-stack` | [qa.yaml](../apps/environments/qa.yaml) | `qa` | `qa` |
| `uat-stack` | [uat.yaml](../apps/environments/uat.yaml) | `uat` | `uat` |
| `prod-stack` | [prod.yaml](../apps/environments/prod.yaml) | `main` | `prod` |

所有示例都部署到本地集群。平台栈使用 `region/uk.yaml` 以中心模式运行 Foundations Monitoring。其他应用栈各自包含 `microservice-one`、`microservice-two`、`worker-one` 和 `worker-two`。

### 添加工作负载

1. 在每个目标环境的 `applications` 下添加条目。设置 `name`、`repoURL`、`path` 和 `targetRevision`。
2. 检查 Helm 发布名称。在 dev 环境中，`microservice-one` 对应的应用名称为 `dev-microservice-one`。除非设置 `releaseName`，否则 Helm 发布名称仍为 `microservice-one`。
3. 检查 `valueFiles` 中的路径。父应用的路径相对于 `apps/`，子应用的路径相对于工作负载的 Chart 目录。

合并前，预览 dev 环境的应用清单。

```sh
helm template dev-stack ./apps --namespace argocd -f apps/environments/dev.yaml
```

## 同步策略

在 [stack/values.yaml](../stack/values.yaml) 中设置两项策略。所有应用栈（包括生产环境）默认启用自动同步、自动清理和自愈功能。

| 策略 | `rootSyncPolicy`（应用栈同步） | `workloadSyncPolicy`（应用同步） |
| --- | --- | --- |
| 控制范围 | 父应用如何管理子应用 | 子应用如何部署 Kubernetes 资源 |
| 更改示例 | 在 `main` 分支的 [dev.yaml](../apps/environments/dev.yaml) 中添加 `microservice-three`。 | 在 `develop` 分支中更新 `microservice-one` 的 Chart 所用的镜像。 |
| `automated: false` | 手动同步 `dev-stack` 以创建应用。 | 手动同步 `dev-microservice-one` 以部署镜像。 |
| `automated: true` | Argo CD 创建 `dev-microservice-three`。 | Argo CD 部署新镜像。 |

父应用将 `workloadSyncPolicy` 作为 Helm 参数传递。这些参数优先于环境文件中的 `syncPolicy`。

## 可选集成

这些集成默认使用 External Secrets Operator 和名为 `aws-secrets` 的 ClusterSecretStore。将 `remoteKey` 设为密钥名称或参数路径。请勿将密钥值提交到 Git。

### GitHub 私有仓库

在 [stack/values.yaml](../stack/values.yaml) 中启用 `repositoryCredentials`。将 `url` 设为以斜杠结尾的组织地址。设置 `remoteKey`，并检查 `properties` 中 GitHub App ID、安装 ID 和私钥的字段映射。仅授予 GitHub App 对所需仓库的 Contents 只读权限。

### OIDC 和 Slack

在 [helmfile.yaml](../helmfile.yaml) 的 `argocd` 发布配置中，将修改后的文件添加到 `values` 列表中，放在 `server/values.yaml` 之后。

- **[OIDC](../examples/oidc.yaml)** — 设置签发方、客户端 ID、组映射和密钥引用。此示例会禁用 Dex。
- **[Slack](../examples/notifications.yaml)** — 设置区域。在应用栈中启用 `argocdNotifications` 并设置其 `remoteKey`。ExternalSecret 会将 webhook 合并到现有的 `argocd-notifications-secret` 中。只有带 `env=prod` 标签的应用才会触发告警和恢复通知。

## 许可证

本项目采用 [MIT 许可证](../LICENSE)。

## 参与贡献

欢迎提交拉取请求。请说明更改内容、受影响的应用栈以及验证方法。 [查看或创建拉取请求](https://github.com/BradleyDavel/foundations-argocd/pulls).
