<p align="center">
  <img src="assets/foundations-brick.webp" width="148" alt="Foundations">
</p>

<h1 align="center">FOUNDATIONS · Argo CD</h1>

<p align="center">Despliega Argo CD en Kubernetes y gestiona aplicaciones en varios entornos con Helmfile.</p>

<p align="center">
  <a href="#despliegue-y-sincronización"><img src="https://img.shields.io/badge/GitOps-Argo_CD-EF7B4D?style=flat-square" alt="GitOps · Argo CD"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="Licencia MIT"></a>
</p>

<p align="center">
  <a href="../README.md">English</a> &nbsp;·&nbsp; <strong>Español</strong> &nbsp;·&nbsp; <a href="README.fr.md">Français</a> &nbsp;·&nbsp; <a href="README.pt-BR.md">Português (Brasil)</a> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#antes-del-despliegue">Antes del despliegue</a> &nbsp;·&nbsp; <a href="#políticas-de-sincronización">Políticas de sincronización</a> &nbsp;·&nbsp; <a href="#cómo-contribuir">Cómo contribuir</a>
</p>

[Helmfile](../helmfile.yaml) instala Argo CD y cinco aplicaciones padre en el espacio de nombres `argocd`. Cada una gestiona una pila.

**La sincronización es automática por defecto.** Cada aplicación padre crea o actualiza las aplicaciones hijas. Cada hija despliega su chart de Helm.

```mermaid
flowchart TD
    User[Usuario] -->|HTTPS 443| ALB[ALB interno]
    ALB -->|HTTPS 443| Server[Servidor de Argo CD]
    User -->|Ejecutar| Helmfile
    Helmfile -->|Instalar primero| Server
    Helmfile -->|Crear aplicación padre| Parent[dev-stack]
    Parent -->|Leer de Git| Inventory[apps/environments/dev.yaml]
    Parent -->|Sincronizar pila| Child[dev-microservice-one]
    Child -->|Leer de Git| Chart[microservice-one/deploy/chart]
    Child -->|Sincronizar aplicación| Workload[Carga en el espacio de nombres dev]
```

## Antes del despliegue

Usa Helm, Helmfile y el complemento Helm Diff. Selecciona el contexto de Kubernetes de destino y ejecuta los comandos desde la raíz del repositorio.

1. **Configura el Ingress** en [server/values.yaml](../server/values.yaml). Define `global.domain` y sustituye el ARN de ejemplo por el del certificado de ACM. Comprueba el grupo de ALB `internal-albs` y el orden de la regla `1`.
2. **Elige las pilas** en [stack/values.yaml](../stack/values.yaml). Asigna a `repoURL` la URL Git del proyecto. Edita la lista `stacks` al final del archivo.
3. **Configura las cargas de trabajo** en [apps/environments/](../apps/environments/). Sustituye las aplicaciones de ejemplo y las URL con `github-org-name`. Revisa las rutas de los charts, las revisiones y los espacios de nombres de destino.
4. **Publica las listas de aplicaciones en Git.** Helmfile lee [stack/](../stack/) en local. Por defecto, Argo CD lee [apps/](../apps/) de la rama `main`.

[Limita el acceso de escritura](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/) al repositorio que define las aplicaciones. Para [repositorios privados](#repositorios-privados-de-github), configura las credenciales antes de la primera sincronización.

### Ingress y TLS

El Ingress predeterminado usa AWS Load Balancer Controller y ExternalDNS. El Ingress, el registro DNS, la URL de Argo CD y los enlaces de las notificaciones usan `global.domain`.

| Conexión | Configuración de TLS |
| --- | --- |
| Del usuario al ALB | ACM proporciona el certificado. Con `server.ingress.tls: false`, el Ingress omite la referencia al Secret TLS de Kubernetes. |
| Del ALB a Argo CD | El ALB usa `backend-protocol: HTTPS`. Mantén `configs.params.server.insecure: false` para habilitar TLS en el servidor. |

## Despliegue y sincronización

> **Mantén `selectedEnvironment: all` al actualizar una versión con varias pilas.** Cambiar el filtro de entorno o región puede eliminar aplicaciones padre. El [finalizador de eliminación](https://argo-cd.readthedocs.io/en/stable/user-guide/app_deletion/) puede eliminar también las aplicaciones hijas.

| Alcance | Comando |
| --- | --- |
| Instalar o actualizar Argo CD y después las pilas | `helmfile apply` |
| Instalar o actualizar solo Argo CD | `helmfile -l name=argocd apply` |
| Actualizar las pilas con Argo CD ya instalado | `helmfile -l name=argocd-stack apply` |

Abre `https://<global.domain>` y revisa las aplicaciones hijas de `dev-stack`. Comprueba que todas alcancen los estados `Synced` y `Healthy`.

## Gestión de aplicaciones

**Si solo cambias una lista de aplicaciones, omite `helmfile apply`.** Por defecto, Argo CD sincroniza los cambios después de la fusión.

| Aplicación padre | Lista de aplicaciones | Revisión de la carga | Espacio de nombres de destino |
| --- | --- | --- | --- |
| `platform-stack` | [platform.yaml](../apps/environments/platform.yaml) | `main` | `monitoring` |
| `dev-stack` | [dev.yaml](../apps/environments/dev.yaml) | `develop` | `dev` |
| `qa-stack` | [qa.yaml](../apps/environments/qa.yaml) | `qa` | `qa` |
| `uat-stack` | [uat.yaml](../apps/environments/uat.yaml) | `uat` | `uat` |
| `prod-stack` | [prod.yaml](../apps/environments/prod.yaml) | `main` | `prod` |

Todos los ejemplos usan el clúster local. La pila de plataforma ejecuta Foundations Monitoring en modo central con `region/uk.yaml`. Las demás pilas incluyen `microservice-one`, `microservice-two`, `worker-one` y `worker-two`.

### Añadir una carga de trabajo

1. Añade una entrada en `applications` en cada entorno de destino. Define `name`, `repoURL`, `path` y `targetRevision`.
2. Comprueba el nombre de la versión de Helm. En dev, `microservice-one` crea la aplicación `dev-microservice-one`. El nombre de la versión sigue siendo `microservice-one` salvo que definas `releaseName`.
3. Revisa las rutas de `valueFiles`. Las de la aplicación padre parten de `apps/`. Las de las hijas parten del chart de la carga de trabajo.

Previsualiza las aplicaciones de dev antes de fusionar los cambios.

```sh
helm template dev-stack ./apps --namespace argocd -f apps/environments/dev.yaml
```

## Políticas de sincronización

Configura ambas políticas en [stack/values.yaml](../stack/values.yaml). Todas las pilas, incluida producción, tienen activadas por defecto la sincronización automática, la eliminación de recursos obsoletos y la corrección automática de desviaciones.

| Política | `rootSyncPolicy` (sincronización de la pila) | `workloadSyncPolicy` (sincronización de la aplicación) |
| --- | --- | --- |
| Controla | Cómo gestiona la aplicación padre a sus hijas | Cómo despliega cada hija los recursos de Kubernetes |
| Ejemplo | Añadir `microservice-three` a [dev.yaml](../apps/environments/dev.yaml) en `main`. | Actualizar la imagen del chart de `microservice-one` en `develop`. |
| `automated: false` | Sincroniza `dev-stack` para crear la aplicación. | Sincroniza `dev-microservice-one` para desplegar la imagen. |
| `automated: true` | Argo CD crea `dev-microservice-three`. | Argo CD despliega la imagen nueva. |

La aplicación padre pasa `workloadSyncPolicy` como parámetros de Helm. Estos tienen prioridad sobre `syncPolicy` en el archivo del entorno.

## Integraciones opcionales

Estas integraciones usan por defecto External Secrets Operator y el ClusterSecretStore `aws-secrets`. En `remoteKey`, usa nombres de secretos o rutas de parámetros. No guardes los valores secretos en Git.

### Repositorios privados de GitHub

Activa `repositoryCredentials` en [stack/values.yaml](../stack/values.yaml). En `url`, indica la URL de la organización con una barra al final. Define `remoteKey` y revisa en `properties` las claves del ID de la GitHub App, el ID de instalación y la clave privada. Concede a la aplicación acceso de solo lectura a Contents en los repositorios necesarios.

### OIDC y Slack

En [helmfile.yaml](../helmfile.yaml), añade cada archivo adaptado después de `server/values.yaml` en la lista `values` de la versión `argocd`.

- **[OIDC](../examples/oidc.yaml)** — Configura el emisor, el ID del cliente, la asignación de grupos y la referencia al secreto. Este ejemplo desactiva Dex.
- **[Slack](../examples/notifications.yaml)** — Define la región. Activa `argocdNotifications` en la pila y define su `remoteKey`. El ExternalSecret incorpora el webhook al Secret existente `argocd-notifications-secret`. Las alertas y los avisos de recuperación se aplican a las aplicaciones con la etiqueta `env=prod`.

## Licencia

Este proyecto utiliza la [licencia MIT](../LICENSE).

## Cómo contribuir

Aceptamos solicitudes de cambios. Indica qué cambia, a qué pilas afecta y cómo lo has verificado. [Consultar o abrir solicitudes de cambios](https://github.com/BradleyDavel/foundations-argocd/pulls).
