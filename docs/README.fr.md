<p align="center">
  <img src="assets/foundations-brick.webp" width="148" alt="Foundations">
</p>

<h1 align="center">FOUNDATIONS · Argo CD</h1>

<p align="center">Déployez Argo CD sur Kubernetes et gérez vos applications dans plusieurs environnements avec Helmfile.</p>

<p align="center">
  <a href="#déploiement-et-synchronisation"><img src="https://img.shields.io/badge/GitOps-Argo_CD-EF7B4D?style=flat-square" alt="GitOps · Argo CD"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="Licence MIT"></a>
</p>

<p align="center">
  <a href="../README.md">English</a> &nbsp;·&nbsp; <a href="README.es.md">Español</a> &nbsp;·&nbsp; <strong>Français</strong> &nbsp;·&nbsp; <a href="README.pt-BR.md">Português (Brasil)</a> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#avant-le-déploiement">Avant le déploiement</a> &nbsp;·&nbsp; <a href="#politiques-de-synchronisation">Politiques de synchronisation</a> &nbsp;·&nbsp; <a href="#contribuer">Contribuer</a>
</p>

[Helmfile](../helmfile.yaml) installe Argo CD et cinq applications parentes dans le namespace `argocd`. Chaque application parente gère une pile.

**La synchronisation est automatique par défaut.** Chaque application parente crée ou met à jour ses applications enfants. Chaque enfant déploie son chart Helm.

```mermaid
flowchart TD
    User[Utilisateur] -->|HTTPS 443| ALB[ALB interne]
    ALB -->|HTTPS 443| Server[Serveur Argo CD]
    User -->|Exécuter| Helmfile
    Helmfile -->|Installer en premier| Server
    Helmfile -->|Créer le parent| Parent[dev-stack]
    Parent -->|Lire depuis Git| Inventory[apps/environments/dev.yaml]
    Parent -->|Synchroniser la pile| Child[dev-microservice-one]
    Child -->|Lire depuis Git| Chart[microservice-one/deploy/chart]
    Child -->|Synchroniser l’application| Workload[Charge dans le namespace dev]
```

## Avant le déploiement

Utilisez Helm, Helmfile et le plugin Helm Diff. Sélectionnez le contexte Kubernetes cible et exécutez les commandes à la racine du dépôt.

1. **Configurez l’Ingress** dans [server/values.yaml](../server/values.yaml). Définissez `global.domain` et remplacez l’ARN d’exemple par celui du certificat ACM. Vérifiez le groupe ALB `internal-albs` et l’ordre de la règle `1`.
2. **Choisissez les piles** dans [stack/values.yaml](../stack/values.yaml). Renseignez l’URL Git du projet dans `repoURL`. Modifiez la liste `stacks` en fin de fichier.
3. **Configurez les charges de travail** dans [apps/environments/](../apps/environments/). Remplacez les applications d’exemple et les URL contenant `github-org-name`. Vérifiez les chemins des charts, les révisions et les namespaces cibles.
4. **Publiez les listes d’applications dans Git.** Helmfile lit [stack/](../stack/) en local. Par défaut, Argo CD lit [apps/](../apps/) sur la branche `main`.

[Limitez les droits d’écriture](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/) sur le dépôt qui définit les applications. Pour les [dépôts privés](#dépôts-github-privés), configurez les identifiants avant la première synchronisation.

### Ingress et TLS

Par défaut, l’Ingress utilise AWS Load Balancer Controller et ExternalDNS. L’Ingress, l’enregistrement DNS, l’URL d’Argo CD et les liens de notification utilisent `global.domain`.

| Connexion | Configuration TLS |
| --- | --- |
| Utilisateur vers ALB | ACM fournit le certificat. Avec `server.ingress.tls: false`, l’Ingress omet la référence au Secret TLS Kubernetes. |
| ALB vers Argo CD | L’ALB utilise `backend-protocol: HTTPS`. Gardez `configs.params.server.insecure: false` pour activer TLS sur le serveur. |

## Déploiement et synchronisation

> **Conservez `selectedEnvironment: all` lors de la mise à jour d’une release qui regroupe plusieurs piles.** Modifier le filtre d’environnement ou de région peut supprimer des applications parentes. Le [finaliseur de suppression](https://argo-cd.readthedocs.io/en/stable/user-guide/app_deletion/) peut alors supprimer leurs applications enfants.

| Opération | Commande |
| --- | --- |
| Installer ou mettre à jour Argo CD, puis les piles | `helmfile apply` |
| Installer ou mettre à jour Argo CD uniquement | `helmfile -l name=argocd apply` |
| Mettre à jour les piles une fois Argo CD installé | `helmfile -l name=argocd-stack apply` |

Ouvrez `https://<global.domain>` et vérifiez les applications enfants de `dev-stack`. Assurez-vous que chacune atteint les états `Synced` et `Healthy`.

## Gestion des applications

**Si vous modifiez uniquement une liste d’applications, inutile de lancer `helmfile apply`.** Par défaut, Argo CD synchronise les changements après la fusion.

| Application parente | Liste des applications | Révision de la charge | Namespace cible |
| --- | --- | --- | --- |
| `platform-stack` | [platform.yaml](../apps/environments/platform.yaml) | `main` | `monitoring` |
| `dev-stack` | [dev.yaml](../apps/environments/dev.yaml) | `develop` | `dev` |
| `qa-stack` | [qa.yaml](../apps/environments/qa.yaml) | `qa` | `qa` |
| `uat-stack` | [uat.yaml](../apps/environments/uat.yaml) | `uat` | `uat` |
| `prod-stack` | [prod.yaml](../apps/environments/prod.yaml) | `main` | `prod` |

Tous les exemples ciblent le cluster local. La pile de plateforme exécute Foundations Monitoring en mode central avec `region/uk.yaml`. Les autres piles contiennent chacune `microservice-one`, `microservice-two`, `worker-one` et `worker-two`.

### Ajouter une charge de travail

1. Ajoutez une entrée sous `applications` dans chaque environnement cible. Définissez `name`, `repoURL`, `path` et `targetRevision`.
2. Vérifiez le nom de la release. En dev, `microservice-one` crée l’application `dev-microservice-one`. La release Helm conserve le nom `microservice-one` sauf si vous définissez `releaseName`.
3. Vérifiez les chemins de `valueFiles`. Ceux du parent commencent dans `apps/`. Ceux des enfants partent du chart de la charge de travail.

Prévisualisez les applications de dev avant la fusion.

```sh
helm template dev-stack ./apps --namespace argocd -f apps/environments/dev.yaml
```

## Politiques de synchronisation

Définissez les deux politiques dans [stack/values.yaml](../stack/values.yaml). La synchronisation automatique, la suppression des ressources obsolètes et la correction des écarts sont actives par défaut pour toutes les piles, production comprise.

| Politique | `rootSyncPolicy` (synchronisation de la pile) | `workloadSyncPolicy` (synchronisation de l’application) |
| --- | --- | --- |
| Rôle | Gestion des applications enfants par le parent | Déploiement des ressources Kubernetes par les enfants |
| Exemple | Ajouter `microservice-three` à [dev.yaml](../apps/environments/dev.yaml) sur `main`. | Mettre à jour l’image du chart de `microservice-one` sur `develop`. |
| `automated: false` | Synchronisez `dev-stack` pour créer l’application. | Synchronisez `dev-microservice-one` pour déployer l’image. |
| `automated: true` | Argo CD crée `dev-microservice-three`. | Argo CD déploie la nouvelle image. |

Le parent transmet `workloadSyncPolicy` sous forme de paramètres Helm. Ils ont priorité sur `syncPolicy` dans le fichier de l’environnement.

## Intégrations facultatives

Ces intégrations utilisent par défaut External Secrets Operator et le ClusterSecretStore `aws-secrets`. Indiquez un nom de secret ou un chemin de paramètre dans `remoteKey`. Ne stockez aucune valeur secrète dans Git.

### Dépôts GitHub privés

Activez `repositoryCredentials` dans [stack/values.yaml](../stack/values.yaml). Indiquez l’URL de l’organisation dans `url` avec une barre oblique finale. Définissez `remoteKey` et vérifiez dans `properties` les correspondances pour l’ID de la GitHub App, l’ID d’installation et la clé privée. Accordez à l’application un accès en lecture seule à Contents sur les seuls dépôts nécessaires.

### OIDC et Slack

Dans [helmfile.yaml](../helmfile.yaml), ajoutez chaque fichier adapté après `server/values.yaml` dans la liste `values` de la release `argocd`.

- **[OIDC](../examples/oidc.yaml)** — Définissez l’émetteur, l’ID client, la correspondance des groupes et la référence au secret. Cet exemple désactive Dex.
- **[Slack](../examples/notifications.yaml)** — Indiquez la région. Activez `argocdNotifications` dans la pile et définissez sa clé `remoteKey`. L’ExternalSecret ajoute le webhook au Secret existant `argocd-notifications-secret`. Les alertes et les notifications de rétablissement concernent les applications portant le label `env=prod`.

## Licence

Ce projet est distribué sous [licence MIT](../LICENSE).

## Contribuer

Les contributions sont les bienvenues. Décrivez la modification, les piles concernées et les vérifications effectuées. [Consulter ou ouvrir une pull request](https://github.com/BradleyDavel/foundations-argocd/pulls).
