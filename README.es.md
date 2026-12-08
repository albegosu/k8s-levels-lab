# Laboratorio de Kubernetes por niveles

[English](README.md)

Kubernetes es el sistema que reparte las aplicaciones entre muchas máquinas, las vigila y las vuelve a arrancar cuando fallan. Cuesta entenderlo porque casi todo lo que maneja son órdenes, no cosas que se ven. Este repositorio sirve para verlo y para practicarlo: unas [páginas interactivas](https://albegosu.github.io/k8s-levels-lab/es.html) para entender las piezas sin instalar nada, y un laboratorio en diez niveles que corre en tu ordenador.

¿Una palabra que no conoces? Está en el [glosario](https://albegosu.github.io/k8s-levels-lab/glosario.html), con el nivel donde se practica.

## Empieza aquí

| Si eres… | Empieza por | Necesitas |
| --- | --- | --- |
| **Alguien no técnico** que quiere entender qué es un clúster: ventas, producto, dirección | [Un clúster por capas](https://albegosu.github.io/k8s-levels-lab/cluster.es.html): 16 pasos que montan una tienda en AWS pieza a pieza. Después, el [clúster 3D](https://albegosu.github.io/k8s-levels-lab/map.es.html) | Un navegador |
| **Técnico, pero nuevo en Kubernetes** | El [nivel 1](level-1/README.es.md) con el [clúster 3D](https://albegosu.github.io/k8s-levels-lab/map.es.html) abierto al lado, y los niveles 2 a 4 en orden | Docker y el clúster de [Arrancar](#arrancar) |
| **Alguien que ya despliega en Kubernetes** y quiere operarlo como un equipo de plataforma | Los [niveles 5 a 9](#niveles): nodos, GitOps, almacenamiento, observabilidad y diagnóstico | Lo mismo |
| **Quien prepara el examen CKAD** | La [pista CKAD](ckad/README.es.md). Haz antes los niveles 1 a 4 si `kubectl` es nuevo para ti | Lo mismo |
| **Quien quiere entender cómo se sirven los LLM**: qué GPU necesita un modelo, cuántos usuarios aguanta, qué vigilar | Las [notas de inferencia](inference/README.es.md), en orden, y el [nivel 10](level-10/README.es.md) | Un navegador y Python 3 |

Los caminos son independientes: las páginas y las notas de inferencia no necesitan el clúster.

Para quien ya conoce el ecosistema: los manifiestos copian los patrones de una plataforma EKS de producción (GitOps con Argo CD, Gateway API con Envoy, External Secrets, node pools al estilo Karpenter y kube-prometheus-stack), y el nivel 5 reproduce un incidente real, un DaemonSet atascado porque el nodo está lleno de requests.

## Niveles

Cada nivel tiene su `README.es.md`.

| Nivel | Tema | Practicarás |
| --- | --- | --- |
| [1](level-1/README.es.md) | Fundamentos | Pods, namespaces, `kubectl`, leer eventos |
| [2](level-2/README.es.md) | Workloads | Deployment, ReplicaSet, StatefulSet, DaemonSet, Job, probes, rolling update |
| [3](level-3/README.es.md) | Red | Service, DNS del clúster, Gateway API con Envoy, NetworkPolicy |
| [4](level-4/README.es.md) | Configuración e identidad | ConfigMap, Secret, External Secrets, ServiceAccount, RBAC |
| [5](level-5/README.es.md) | Scheduling y nodos | Requests y allocatable, Pending, cordon/drain, PDB, PriorityClass, overprovisioning |
| [6](level-6/README.es.md) | Helm y GitOps | Charts, values, ApplicationSets de Argo CD, un bump de imagen como el de la CI |
| [7](level-7/README.es.md) | Almacenamiento y nube | PVC, volúmenes por zona, lo que vive fuera del clúster |
| [8](level-8/README.es.md) | Observabilidad | Prometheus, Grafana, ServiceMonitor, alertas |
| [9](level-9/README.es.md) | Operación | Un método de diagnóstico y cinco averías para encontrar a ciegas |
| [10](level-10/README.es.md) | Plataforma de inferencia | Un servidor de modelos en CPU, un gateway LiteLLM con tenants, presupuestos y fallback, métricas y cinco averías de inferencia |

## Preparar el CKAD

La [pista CKAD](ckad/README.es.md) añade doce ejercicios contra reloj para lo que pide el examen y no cubren los niveles: CronJobs, sidecars nativos, SecurityContext, quotas, Ingress, Kustomize, Helm, canary, RBAC, CRDs y construir una imagen. Arranca uno con `./lab.sh drill <n>` y corrígelo con `./lab.sh drill <n> check`.

## Tres mapas

**Verlo en 3D:** un [clúster isométrico interactivo](https://albegosu.github.io/k8s-levels-lab/map.es.html) donde puedes escalar, borrar pods, desplegar una versión nueva, hacer drain de un nodo y añadir uno de Karpenter, y ver cómo reacciona cada controlador. Es un único HTML en [`docs/`](docs/map.es.html), así que también puedes abrirlo en local. Lo acompaña el [recorrido de una petición](https://albegosu.github.io/k8s-levels-lab/request.es.html): sigue a `curl` por el DNS, el balanceador, Envoy, la HTTPRoute y el Service hasta el pod, con nueve averías que puedes activar y un modo de diagnóstico a ciegas.

**Un clúster por capas:** un [recorrido en 16 pasos](https://albegosu.github.io/k8s-levels-lab/cluster.es.html) que construye una tienda en AWS pieza a pieza, en EKS o en ECS: zonas, red, permisos, secretos, despliegue, observabilidad y las herramientas de plataforma. Puedes tirar una máquina o una zona, simular un pico de tráfico, ver por qué elegir Kubernetes y cuándo ECS es mejor, y termina con lo que hay que revisar en un clúster. Cada pieza enlaza al nivel del lab donde se practica.

Cómo funciona un clúster: todo pasa por la API. El control plane decide y los nodos ejecutan.

```mermaid
flowchart TB
  you["<b>Tú, Argo CD o Headlamp</b><br/>mandan el YAML a la API"]
  subgraph cp["Control plane · en EKS, GKE o AKS lo gestiona el proveedor"]
    api["<b>API server</b><br/>la única puerta: todo lo demás habla solo con ella"]
    etcd["<b>etcd</b><br/>guarda el estado deseado y el real"]
    sched["<b>Scheduler</b><br/>elige nodo para cada pod Pending"]
    ctrl["<b>Controladores</b><br/>comparan deseado y real,<br/>crean o borran pods"]
  end
  subgraph n1["lab-worker2 · imita un nodo de Karpenter"]
    k1["<b>kubelet</b><br/>arranca los pods que le asigna la API"]
    r1["<b>containerd</b><br/>descarga imágenes, crea contenedores"]
    p1["pods de las apps: shop…"]
  end
  subgraph n2["lab-worker · imita el node group de sistema"]
    k2["<b>kubelet</b><br/>arranca los pods que le asigna la API"]
    r2["<b>containerd</b><br/>descarga imágenes, crea contenedores"]
    p2["pods de plataforma: CoreDNS, Envoy…"]
  end
  you --> api
  api <--> etcd
  api <--> sched
  api <--> ctrl
  api <-- "los kubelets piden su trabajo a la API y le informan" --> k1
  api <--> k2
  k1 --> r1 --> p1
  k2 --> r2 --> p2
```

Por eso un `kubectl apply` no arranca nada él solo: deja escrito el estado deseado y cada pieza hace su parte.

Cómo se conectan los objetos: todo gira alrededor del pod. Entre paréntesis, el nivel donde se explica cada uno.

```mermaid
flowchart LR
  dep["<b>Deployment</b><br/>réplicas y versión (2)"] --> rs["<b>ReplicaSet</b><br/>mantiene N pods (2)"] --> pod
  es["<b>ExternalSecret</b><br/>copia un secreto de la nube (4)"] --> sec["<b>Secret y ConfigMap</b><br/>variables y ficheros (4)"] --> pod
  gw["<b>Gateway</b><br/>entrada del tráfico (3)"] --> rt["<b>HTTPRoute</b><br/>host y ruta (3)"] --> svc["<b>Service</b><br/>reparte entre pods (3)"] --> pod
  pod["<b>Pods</b><br/>tus contenedores (1)"] --> node["<b>Nodo</b><br/>lo elige el scheduler (5)"]
  pod --> pvc["<b>PVC</b><br/>disco persistente (7)"]
  style pod stroke-width:3px
```

Cuando algo falla, sigue las flechas hacia atrás. Si no hay pods, mira el Deployment y el ReplicaSet. Si el pod no arranca, mira sus secretos, su nodo y su disco. Si arranca pero no le llega tráfico, mira el Service, la HTTPRoute y el Gateway.

## Requisitos

- Docker (Docker Desktop, OrbStack o Colima) con al menos 6 GB de memoria; 8 GB si instalas la monitorización.
- `kind`, `kubectl`, `helm` y `yq`. Opcional: `k9s`.

```bash
brew install kind kubectl helm yq k9s
```

## Arrancar

```bash
./lab.sh up        # clúster kind de 3 nodos + metrics-server + Envoy Gateway + External Secrets
./lab.sh status
```

Añadidos opcionales, cuando llegues a su nivel:

```bash
./lab.sh addon headlamp     # interfaz web del clúster, útil desde el nivel 1
./lab.sh addon argocd       # nivel 6
./lab.sh addon monitoring   # nivel 8
```

Ejecuta todos los comandos desde la raíz del repositorio. Comprueba siempre el contexto: `kubectl config current-context` tiene que decir `kind-lab`.

## Corregir tu progreso

Cada nivel acaba con un check que mira el clúster y te dice qué está hecho y qué falta, con una pista para cada tarea que falla:

```bash
LAB_LANG=es ./lab.sh check 3      # un nivel
LAB_LANG=es ./lab.sh check all    # todos
./lab.sh progress                 # qué niveles has superado
./lab.sh progress --open          # lo mismo como página: una escalera de niveles, los hechos en verde
```

Un nivel cuenta como superado cuando pasan todas sus tareas; la fecha se guarda en `.progress`, fuera de Git. Si tu sistema está en español, `LAB_LANG=es` ya viene por defecto.

## Los nodos

| Nodo | Imita | Notas |
| --- | --- | --- |
| `lab-control-plane` | El control plane gestionado (oculto en EKS, GKE, AKS) | Tiene un taint: no acepta pods normales |
| `lab-worker` | Un node group fijo de "sistema" | Label `role=system` |
| `lab-worker2` | Un nodo pequeño creado por Karpenter | Label `karpenter.sh/nodepool=default`, ~2,4 GiB allocatable |

## Verlo en pantalla

**Headlamp** muestra los nodos con sus requests, los pods de cada nodo, los eventos y el YAML de cada objeto:

```bash
./lab.sh addon headlamp
kubectl create token headlamp -n headlamp --duration=24h | pbcopy
kubectl port-forward svc/headlamp -n headlamp 4466:80
```

Abre `http://localhost:4466` y pega el token. Su ServiceAccount es `cluster-admin`: vale para un laboratorio, nunca para un clúster real.

**k9s** hace lo mismo en la terminal: `k9s --context kind-lab`. Contra clústeres reales, usa `k9s --readonly`. Lo básico: `:pods`, `:nodes`, `:deploy`, `:events`; `0` todos los namespaces; `d` describe; `l` logs; `y` YAML; `/` filtrar; `?` ayuda.

## Qué se puede y qué no se puede practicar en kind

| Se practica en kind | Solo se lee |
| --- | --- |
| Pods, Deployments, StatefulSets, DaemonSets, Jobs | Karpenter y NodePools |
| Services, Gateway API con Envoy, NetworkPolicy | Balanceadores, certificados gestionados y DNS de la nube |
| External Secrets (provider fake), RBAC | IRSA / workload identity, gestores de secretos de la nube |
| Scheduling, cordon, drain, PDB, PriorityClass | Terraform y Atlantis |
| Helm, Argo CD con un repo Git local | Loki, Alloy, Tempo |
| Prometheus, Grafana, Alertmanager | Velero |

## Empezar de cero

```bash
./lab.sh down && ./lab.sh up
```

## Licencia

[MIT](LICENSE)
