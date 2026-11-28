# DevOps · Kubernetes y Argo CD

Repositorio de tareas de la materia DevOps (UDLA), de Mateo Puga: los manifiestos de Kubernetes y Argo CD, y una copia del pipeline de CircleCI.

| Carpeta | Tarea | Qué hay |
|---|---|---|
| [`grafana/`](grafana/) | Configuración de clúster: Deployment y ReplicaSet | Grafana con un **Deployment de 3 réplicas** (que crea y maneja su **ReplicaSet**), el **Service NodePort** `30300` que lo expone, el tablero cargado como código (ConfigMap) y, para comparar, un **ReplicaSet solo** de nginx |
| [`argocd/`](argocd/) | Automatización de la configuración continua con Argo CD (GitOps) | Los tres manifiestos que Argo CD sincroniza desde este repo ([`argocd/app/`](argocd/app/)): **Deployment** (`deployment.yml`, 2 réplicas, con requests y limits), **Service NodePort** (`service.yml`, `30080`) y **HPA** (`hpa.yml`, de 2 a 5 réplicas al 50 % de CPU); la **Application** de Argo CD con sincronización automática ([`argocd/application.yaml`](argocd/application.yaml)) y un generador de carga para probar el HPA |
| [`circleci/`](circleci/) | Comparación de casos de uso CI/CD: Jenkins vs CircleCI | Copia del pipeline de CircleCI (`config.yml`, 15 jobs, 3 workflows, caché, matrix y avisos por Telegram). El original corre en el repo privado de mi proyecto de titulación |

## El clúster

Clúster local de un nodo con [k3d](https://k3d.io) (k3s v1.35 dentro de Docker Desktop). k3s ya trae el **Metrics Server**, que el HPA necesita.

```bash
k3d cluster create devops --servers 1 --agents 0 \
  --k3s-arg "--disable=traefik@server:0" \
  -p "30300:30300@server:0" -p "30080:30080@server:0" -p "30443:30443@server:0"
```

Si el host de Docker usa cgroup v1, como en esta laptop (la VM de WSL2 de Docker Desktop), hace falta además `--k3s-arg "--kubelet-arg=fail-cgroupv1=false@server:0"`. Desde Kubernetes 1.35 el kubelet no arranca con cgroup v1 si no se le permite.

## Tarea 2 · Grafana con Deployment y ReplicaSet

```bash
kubectl apply -f grafana/00-namespace.yaml
kubectl apply -f grafana/
kubectl get deploy,rs,pods,svc -n grafana-demo
```

- **Ver la plataforma:** http://localhost:30300 (modo solo lectura, sin usuario).
- **Probar lo que hace el ReplicaSet:**
  - `kubectl delete pod <uno> -n grafana-demo` → aparece uno nuevo;
  - `kubectl scale deploy grafana --replicas=5 -n grafana-demo`.
- **Actualizar sin cortar el servicio** (el Deployment crea un ReplicaSet nuevo):
  - `kubectl set env deploy/grafana GF_USERS_DEFAULT_THEME=dark -n grafana-demo`;
  - `kubectl rollout history deploy/grafana -n grafana-demo`;
  - `kubectl rollout undo deploy/grafana -n grafana-demo`.

## Tarea 4 · Argo CD

1. **Instalar Argo CD:**

   ```bash
   kubectl create namespace argocd
   kubectl apply -n argocd --server-side --force-conflicts \
     -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.3/manifests/install.yaml
   ```

2. **Crear la aplicación,** que apunta a `argocd/app` de este repo, con Automated Sync, prune y selfHeal:

   ```bash
   kubectl apply -f argocd/application.yaml
   ```

3. **Ver la app:** http://localhost:30080.
4. **Probar el HPA:**

   ```bash
   kubectl apply -f argocd/carga-de-prueba.yaml
   kubectl get hpa web-hpa -n web-hpa --watch
   kubectl delete -f argocd/carga-de-prueba.yaml
   ```

5. **GitOps:** cualquier cambio a `argocd/app/` que se sube a `main`, Argo CD lo aplica solo.

La `Application` ignora `/spec/replicas` del Deployment (`ignoreDifferences`): así Argo CD no pelea con el HPA cuando este cambia las réplicas.
