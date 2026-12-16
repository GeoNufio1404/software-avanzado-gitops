# PrintHub GitOps

Estado deseado del clúster de **PrintHub**, una plataforma de microservicios en Kubernetes (GKE). Este
repositorio es la **única fuente de verdad**: ArgoCD lo lee y aplica los cambios; nadie despliega con
`kubectl` ni `helm upgrade`.

El código de los servicios, el Terraform, el pipeline y la documentación están en
[printhub](https://github.com/GeoNufio1404/printhub).

```mermaid
flowchart LR
    CI["Pipeline de printhub"] -- "Pull Request<br/>con la nueva versión" --> R["Este repositorio"]
    R --> CD["ArgoCD<br/>app-of-apps"]
    CD --> W0["Wave 0<br/>operadores y observabilidad"]
    W0 --> W1["Wave 1<br/>configuración y restauración"]
    W1 --> W2["Wave 2<br/>PrintHub"]
```

| Tema | Cómo se resuelve |
|---|---|
| Despliegue progresivo | Argo Rollouts: canary 20 → 50 → 80 % con análisis de métricas de Prometheus |
| Políticas | Kyverno: sin etiqueta `latest`, con límites de recursos y sin root |
| Secretos | External Secrets con GCP Secret Manager; no se versiona ningún secreto |
| Respaldos | Velero cada hora, con restauración automática de MySQL al reconstruir |
| Observabilidad | Prometheus, Grafana, Loki, Tempo y OpenTelemetry; alertas por SLO |

## Estructura

```
apps/                       Applications hijas del app-of-apps (raíz: root-sa-p9, ns argocd)
  argo-rollouts.yaml        wave 0  Argo Rollouts
  kyverno.yaml              wave 0  Kyverno
  external-secrets.yaml     wave 0  External Secrets Operator (Workload Identity)
  velero.yaml               wave 0  Velero + schedule velero-sa-p9-hourly → gs://sa-p9-velero-201901444
  platform-config.yaml      wave 1  carpeta config/
  velero-restore.yaml       wave 1  carpeta restore/ (restaura MySQL antes de la wave 2)
  kube-prometheus-stack, loki, tempo, otel-collector (wave 0) y observability-config (wave 1)
  sa-platform.yaml          wave 2  chart charts/sa-platform en el namespace sa-p9
config/
  cluster-secret-store.yaml ClusterSecretStore → GCP Secret Manager
  kyverno-policies.yaml     disallow-latest-tag, require-resource-limits, require-run-as-non-root
restore/
  restore-mysql.yaml        Job que, si no existe el volumen de MySQL, lo restaura desde el
                            último respaldo de velero-sa-p9-hourly y bloquea la wave 2 hasta terminar
observability/              reglas de SLO, alertas y tablero de Grafana
charts/sa-platform/         chart padre + un subchart por microservicio
  values.yaml               valores base
  values-dev.yaml / values-prod.yaml / values-gke.yaml   valores por ambiente (ArgoCD usa values-gke)
```

## Reglas

- El pipeline solo modifica las etiquetas `tag:` de `charts/sa-platform/values-gke.yaml`
  mediante un Pull Request.
- No se versionan secretos: los `ExternalSecret` solo referencian nombres de Secret Manager.
- Namespace, ResourceQuota, LimitRange, RBAC, ArgoCD y la aplicación raíz los crea Terraform.
