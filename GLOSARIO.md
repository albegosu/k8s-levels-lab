# Glosario

[English](GLOSSARY.md) · [Volver al README](README.es.md)

Una línea por palabra, en lenguaje llano. Entre corchetes, dónde se practica: un nivel del lab, la pista CKAD o una de las páginas ([clúster 3D](https://albegosu.github.io/k8s-levels-lab/map.es.html), [recorrido de una petición](https://albegosu.github.io/k8s-levels-lab/request.es.html), [clúster por capas](https://albegosu.github.io/k8s-levels-lab/cluster.es.html)).

## Lo básico

- **Contenedor**: una aplicación empaquetada con todo lo que necesita para arrancar igual en cualquier máquina. [1]
- **Imagen**: el paquete del que nace un contenedor. Se guarda en un registro (en AWS, ECR) y su versión se indica con un tag. [1]
- **Clúster**: un grupo de máquinas que Kubernetes maneja como si fueran una sola. [1, clúster 3D]
- **Nodo**: una de las máquinas del clúster, donde corren los contenedores. En AWS, una instancia EC2. [1, 5]
- **Control plane**: el cerebro del clúster. Guarda lo que pides, decide dónde va cada cosa y repone lo que falla. En EKS lo opera AWS. [1, clúster 3D]
- **Estado deseado**: no dices «arranca dos copias», dices «quiero dos». Kubernetes compara sin parar lo que hay con lo que quieres y corrige la diferencia. Es la idea central. [1]
- **Manifiesto**: el fichero YAML donde escribes lo que quieres. Kubernetes le añade el estado real (`status`). [1]
- **kubectl**: la herramienta de terminal para hablar con el clúster. [1]
- **Pod**: la unidad mínima que arranca Kubernetes: uno o varios contenedores juntos. Si muere, se sustituye por otro, no se resucita. [1]
- **Namespace**: una carpeta lógica que separa aplicaciones, equipos o entornos dentro del clúster, con sus permisos y cuotas. No es un sitio físico. [1, clúster por capas]

## Las piezas del control plane

- **API server**: la única puerta del clúster. Todo, incluido `kubectl`, habla con él. [1, clúster 3D]
- **etcd**: la base de datos donde el control plane guarda el estado. [1]
- **Scheduler**: elige en qué nodo va cada pod nuevo, según lo que pide y lo que cabe. [5, clúster 3D]
- **Controlador**: un proceso que vigila un tipo de objeto y corrige la diferencia entre lo deseado y lo real. [2, clúster 3D]
- **kubelet**: el agente de cada nodo que arranca los pods que le asigna la API. [1]

## Cómo se ejecutan las aplicaciones

- **Deployment**: pide N copias de una aplicación sin estado y gestiona sus versiones. [2, clúster 3D]
- **ReplicaSet**: el objeto que mantiene N pods iguales. Lo crea el Deployment, no tú. [2]
- **StatefulSet**: como un Deployment, pero cada copia tiene nombre y disco propios. Para bases de datos y colas. [2, 7]
- **DaemonSet**: una copia en cada nodo. Para agentes de logs o de red. [2, 5]
- **Job y CronJob**: tareas que terminan; el CronJob las repite según un horario. [2, CKAD]
- **Probe**: la comprobación con la que Kubernetes sabe si un contenedor está vivo (liveness) y si puede recibir tráfico (readiness). [2]
- **Rolling update**: cambiar de versión sustituyendo pods poco a poco, sin cortar el servicio. [2, clúster 3D]

## Red

- **Service**: un nombre fijo que siempre apunta a los pods vivos de una aplicación. No es un servidor. [3, recorrido]
- **DNS del clúster (CoreDNS)**: traduce los nombres de los Services a direcciones. [3]
- **Gateway API y HTTPRoute**: la forma moderna de dejar entrar tráfico de fuera y decidir a qué Service va según el dominio y la ruta. [3, recorrido]
- **Ingress**: la forma anterior de hacer lo mismo, aún muy usada. [CKAD, clúster por capas]
- **Envoy**: el proxy que en este lab implementa el Gateway. [3, recorrido]
- **NetworkPolicy**: un cortafuegos entre pods: quién puede hablar con quién. [3]
- **Balanceador (load balancer)**: la puerta de entrada desde internet que reparte las visitas. En AWS, un ALB o un NLB. [solo se lee; recorrido, clúster por capas]

## Configuración, secretos y permisos

- **ConfigMap**: configuración que no es secreta, en variables o ficheros. [4]
- **Secret**: contraseñas y claves. Por defecto Kubernetes solo los codifica, no los cifra: por eso se traen de un gestor externo. [4]
- **External Secrets**: copia secretos desde un gestor externo (1Password, Secrets Manager) al clúster. [4]
- **ServiceAccount**: la identidad con la que un pod habla con la API o con la nube. [4]
- **RBAC**: las reglas de quién puede hacer qué, normalmente por namespace. [4, CKAD]

## Capacidad y nodos

- **Requests y limits**: la CPU y la memoria que un pod reserva (requests) y la que no puede pasar (limits). El scheduler coloca según las requests. [5]
- **Allocatable**: lo que de verdad queda libre en un nodo para pods. [5]
- **Pending**: un pod que no ha encontrado nodo donde caber. [5, clúster 3D]
- **Taint y toleration**: una marca en un nodo que aparta a los pods que no la toleran. [1, 5]
- **Cordon y drain**: marcar un nodo para que no reciba pods nuevos (cordon) y sacar los que tiene (drain), por ejemplo antes de actualizarlo. [5, clúster 3D]
- **PodDisruptionBudget (PDB)**: cuántas copias pueden caer a la vez durante un mantenimiento. [5]
- **PriorityClass**: qué pods tienen prioridad cuando no cabe todo. [5]
- **Overprovisioning**: dejar hueco de reserva para que lo importante entre sin esperar a una máquina nueva. [5]
- **Karpenter y NodePool**: Karpenter compra y devuelve máquinas según lo que piden los pods; un NodePool dice qué tipos puede usar. [solo se lee; 5, clúster 3D]
- **Spot**: máquinas mucho más baratas que AWS puede retirar con dos minutos de aviso. [clúster por capas]
- **HPA**: el autoescalado que añade o quita copias según el uso. [clúster por capas]

## Despliegue

- **Helm y chart**: un paquete de manifiestos con valores que cambian por entorno. [6]
- **GitOps**: lo que hay en el clúster es lo que dice un repositorio Git; nada se cambia a mano. [6]
- **Argo CD y ApplicationSet**: Argo CD aplica Git al clúster; un ApplicationSet genera muchas aplicaciones a partir de una plantilla. [6]
- **CRD y operador**: un CRD añade un tipo de objeto nuevo a Kubernetes; un operador es el controlador que lo gestiona (por ejemplo, una base de datos). [CKAD]

## Datos

- **PVC y PV**: el PVC es la petición de un disco; el PV, el disco que se le asigna. [7]
- **StorageClass**: el tipo de disco que se crea cuando se pide uno. [7]
- **Zona de disponibilidad**: un centro de datos separado dentro de una región de la nube. Un disco vive en una zona. [7, clúster por capas]

## Observabilidad

- **Prometheus**: guarda métricas: números que cambian con el tiempo. [8]
- **Grafana**: enseña las métricas y los logs en paneles. [8]
- **Alertmanager**: decide a quién avisar cuando una alerta salta. [8]
- **ServiceMonitor**: le dice a Prometheus qué aplicación debe medir. [8]
- **Loki y Alloy**: Loki guarda logs; Alloy los recoge en cada nodo. [solo se lee]

## Nube y herramientas

- **EKS**: Kubernetes gestionado por AWS: AWS opera el control plane y tú, los nodos y lo que corre en ellos. [clúster por capas]
- **ECS**: el orquestador propio de AWS, más sencillo y solo para AWS. [clúster por capas]
- **kind**: un clúster de Kubernetes que corre dentro de Docker en tu ordenador. Es el que usa este lab. [Arrancar]
- **Headlamp y k9s**: interfaces para ver el clúster, en el navegador y en la terminal. [README]
- **Terraform y Atlantis**: Terraform describe la infraestructura como código; Atlantis lo aplica cuando se aprueba un pull request. [solo se lee; clúster por capas]
