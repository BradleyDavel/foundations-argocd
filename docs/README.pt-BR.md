<p align="center">
  <img src="assets/foundations-brick.webp" width="148" alt="Foundations">
</p>

<h1 align="center">FOUNDATIONS · Argo CD</h1>

<p align="center">Instale o Argo CD no Kubernetes e gerencie aplicações em vários ambientes com o Helmfile.</p>

<p align="center">
  <a href="#implantação-e-sincronização"><img src="https://img.shields.io/badge/GitOps-Argo_CD-EF7B4D?style=flat-square" alt="GitOps · Argo CD"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="Licença MIT"></a>
</p>

<p align="center">
  <a href="../README.md">English</a> &nbsp;·&nbsp; <a href="README.es.md">Español</a> &nbsp;·&nbsp; <a href="README.fr.md">Français</a> &nbsp;·&nbsp; <strong>Português (Brasil)</strong> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#antes-da-implantação">Antes da implantação</a> &nbsp;·&nbsp; <a href="#políticas-de-sincronização">Políticas de sincronização</a> &nbsp;·&nbsp; <a href="#como-contribuir">Como contribuir</a>
</p>

O [Helmfile](../helmfile.yaml) instala o Argo CD e cinco aplicações pai no namespace `argocd`. Cada aplicação pai gerencia uma stack.

**A sincronização é automática por padrão.** Cada aplicação pai cria ou atualiza as aplicações filhas. Cada filha implanta seu chart Helm.

```mermaid
flowchart TD
    User[Usuário] -->|HTTPS 443| ALB[ALB interno]
    ALB -->|HTTPS 443| Server[Servidor do Argo CD]
    User -->|Executar| Helmfile
    Helmfile -->|Instalar primeiro| Server
    Helmfile -->|Criar aplicação pai| Parent[dev-stack]
    Parent -->|Ler do Git| Inventory[apps/environments/dev.yaml]
    Parent -->|Sincronizar stack| Child[dev-microservice-one]
    Child -->|Ler do Git| Chart[microservice-one/deploy/chart]
    Child -->|Sincronizar aplicação| Workload[Carga de trabalho no namespace dev]
```

## Antes da implantação

Use Helm, Helmfile e o plugin Helm Diff. Selecione o contexto do Kubernetes de destino e execute os comandos na raiz do repositório.

1. **Configure o Ingress** em [server/values.yaml](../server/values.yaml). Defina `global.domain` e substitua o ARN de exemplo pelo ARN do certificado no ACM. Confira o grupo do ALB `internal-albs` e a ordem da regra `1`.
2. **Escolha as stacks** em [stack/values.yaml](../stack/values.yaml). Informe a URL Git do projeto em `repoURL`. Edite a lista `stacks` no fim do arquivo.
3. **Configure as cargas de trabalho** em [apps/environments/](../apps/environments/). Substitua as aplicações de exemplo e as URLs com `github-org-name`. Confira os caminhos dos charts, as revisões e os namespaces de destino.
4. **Publique as listas de aplicações no Git.** O Helmfile lê [stack/](../stack/) localmente. Por padrão, o Argo CD lê [apps/](../apps/) na branch `main`.

[Restrinja o acesso de escrita](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/) ao repositório que define as aplicações. Para [repositórios privados](#repositórios-privados-do-github), configure as credenciais antes da primeira sincronização.

### Ingress e TLS

O Ingress padrão usa o AWS Load Balancer Controller e o ExternalDNS. O Ingress, o registro DNS, a URL do Argo CD e os links das notificações usam `global.domain`.

| Conexão | Configuração de TLS |
| --- | --- |
| Do usuário ao ALB | O ACM fornece o certificado. Com `server.ingress.tls: false`, o Ingress omite a referência ao Secret TLS do Kubernetes. |
| Do ALB ao Argo CD | O ALB usa `backend-protocol: HTTPS`. Mantenha `configs.params.server.insecure: false` para habilitar TLS no servidor. |

## Implantação e sincronização

> **Mantenha `selectedEnvironment: all` ao atualizar uma release com várias stacks.** Alterar o filtro de ambiente ou região pode excluir aplicações pai. O [finalizador de exclusão](https://argo-cd.readthedocs.io/en/stable/user-guide/app_deletion/) também pode excluir as aplicações filhas.

| Operação | Comando |
| --- | --- |
| Instalar ou atualizar o Argo CD e depois as stacks | `helmfile apply` |
| Instalar ou atualizar apenas o Argo CD | `helmfile -l name=argocd apply` |
| Atualizar as stacks com o Argo CD já instalado | `helmfile -l name=argocd-stack apply` |

Acesse `https://<global.domain>` e confira as aplicações filhas de `dev-stack`. Confirme que todas atingem os estados `Synced` e `Healthy`.

## Gerenciar aplicações

**Se você alterar apenas uma lista de aplicações, pule a etapa `helmfile apply`.** Por padrão, o Argo CD sincroniza as alterações após o merge.

| Aplicação pai | Lista de aplicações | Revisão da carga de trabalho | Namespace de destino |
| --- | --- | --- | --- |
| `platform-stack` | [platform.yaml](../apps/environments/platform.yaml) | `main` | `monitoring` |
| `dev-stack` | [dev.yaml](../apps/environments/dev.yaml) | `develop` | `dev` |
| `qa-stack` | [qa.yaml](../apps/environments/qa.yaml) | `qa` | `qa` |
| `uat-stack` | [uat.yaml](../apps/environments/uat.yaml) | `uat` | `uat` |
| `prod-stack` | [prod.yaml](../apps/environments/prod.yaml) | `main` | `prod` |

Todos os exemplos usam o cluster local. A stack de plataforma executa o Foundations Monitoring em modo central com `region/uk.yaml`. As demais stacks incluem `microservice-one`, `microservice-two`, `worker-one` e `worker-two`.

### Adicionar uma carga de trabalho

1. Adicione uma entrada em `applications` em cada ambiente de destino. Defina `name`, `repoURL`, `path` e `targetRevision`.
2. Confira o nome da release. Em dev, `microservice-one` cria a aplicação `dev-microservice-one`. A release Helm mantém o nome `microservice-one` a menos que você defina `releaseName`.
3. Confira os caminhos em `valueFiles`. Os da aplicação pai são relativos a `apps/`. Os das filhas são relativos ao chart da carga de trabalho.

Confira a prévia das aplicações de dev antes do merge.

```sh
helm template dev-stack ./apps --namespace argocd -f apps/environments/dev.yaml
```

## Políticas de sincronização

Configure as duas políticas em [stack/values.yaml](../stack/values.yaml). Por padrão, todas as stacks, inclusive a de produção, usam sincronização automática, remoção de recursos obsoletos e correção automática de desvios.

| Política | `rootSyncPolicy` (sincronização da stack) | `workloadSyncPolicy` (sincronização da aplicação) |
| --- | --- | --- |
| Controla | Como a aplicação pai gerencia as filhas | Como cada filha implanta recursos do Kubernetes |
| Exemplo | Adicionar `microservice-three` a [dev.yaml](../apps/environments/dev.yaml) na branch `main`. | Atualizar a imagem do chart de `microservice-one` na branch `develop`. |
| `automated: false` | Sincronize `dev-stack` para criar a aplicação. | Sincronize `dev-microservice-one` para implantar a imagem. |
| `automated: true` | O Argo CD cria `dev-microservice-three`. | O Argo CD implanta a nova imagem. |

A aplicação pai passa `workloadSyncPolicy` como parâmetros do Helm. Eles têm prioridade sobre `syncPolicy` no arquivo do ambiente.

## Integrações opcionais

Por padrão, essas integrações usam o External Secrets Operator e o ClusterSecretStore `aws-secrets`. Em `remoteKey`, informe o nome do segredo ou o caminho do parâmetro. Mantenha os valores secretos fora do Git.

### Repositórios privados do GitHub

Habilite `repositoryCredentials` em [stack/values.yaml](../stack/values.yaml). Em `url`, informe a URL da organização com uma barra no final. Defina `remoteKey` e confira em `properties` o mapeamento do ID do GitHub App, do ID de instalação e da chave privada. Conceda ao aplicativo acesso somente de leitura a Contents nos repositórios necessários.

### OIDC e Slack

Em [helmfile.yaml](../helmfile.yaml), adicione cada arquivo adaptado após `server/values.yaml` na lista `values` da release `argocd`.

- **[OIDC](../examples/oidc.yaml)** — Defina o emissor, o ID do cliente, o mapeamento de grupos e a referência ao segredo. Este exemplo desabilita o Dex.
- **[Slack](../examples/notifications.yaml)** — Defina a região. Habilite `argocdNotifications` na stack e defina seu `remoteKey`. O ExternalSecret adiciona o webhook ao Secret existente `argocd-notifications-secret`. Os alertas e as notificações de recuperação se aplicam às aplicações com o rótulo `env=prod`.

## Licença

Este projeto usa a [licença MIT](../LICENSE).

## Como contribuir

Aceitamos pull requests. Descreva a alteração, as stacks afetadas e como você verificou o resultado. [Consultar ou abrir uma pull request](https://github.com/BradleyDavel/foundations-argocd/pulls).
