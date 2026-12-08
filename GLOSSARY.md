# Glossary

[Español](GLOSARIO.md) · [Back to the README](README.md)

One line per word, in plain language. In brackets, where you practise it: a lab level, the CKAD track or one of the pages ([3D cluster](https://albegosu.github.io/k8s-levels-lab/map.html), [path of a request](https://albegosu.github.io/k8s-levels-lab/request.html), [cluster in layers](https://albegosu.github.io/k8s-levels-lab/cluster.html)).

## The basics

- **Container**: an application packaged with everything it needs to start the same way on any machine. [1]
- **Image**: the package a container is born from. It is kept in a registry (on AWS, ECR) and its version is set with a tag. [1]
- **Cluster**: a group of machines that Kubernetes handles as if they were one. [1, 3D cluster]
- **Node**: one of the machines in the cluster, where containers run. On AWS, an EC2 instance. [1, 5]
- **Control plane**: the brain of the cluster. It stores what you ask for, decides where everything goes and replaces what fails. On EKS, AWS runs it. [1, 3D cluster]
- **Desired state**: you do not say "start two copies", you say "I want two". Kubernetes keeps comparing what there is with what you want and fixes the difference. It is the central idea. [1]
- **Manifest**: the YAML file where you write what you want. Kubernetes adds the actual state to it (`status`). [1]
- **kubectl**: the command-line tool to talk to the cluster. [1]
- **Pod**: the smallest unit Kubernetes starts: one or more containers together. If it dies, it is replaced by another one, never brought back. [1]
- **Namespace**: a logical folder that separates applications, teams or environments inside the cluster, with their permissions and quotas. It is not a physical place. [1, cluster in layers]

## Inside the control plane

- **API server**: the only door into the cluster. Everything, `kubectl` included, talks to it. [1, 3D cluster]
- **etcd**: the database where the control plane keeps the state. [1]
- **Scheduler**: picks the node for each new pod, based on what it asks for and what fits. [5, 3D cluster]
- **Controller**: a process that watches one kind of object and fixes the difference between desired and actual. [2, 3D cluster]
- **kubelet**: the agent on each node that starts the pods the API assigns to it. [1]

## How applications run

- **Deployment**: asks for N copies of a stateless application and manages its versions. [2, 3D cluster]
- **ReplicaSet**: the object that keeps N identical pods. The Deployment creates it, not you. [2]
- **StatefulSet**: like a Deployment, but each copy has its own name and disk. For databases and queues. [2, 7]
- **DaemonSet**: one copy on every node. For log or network agents. [2, 5]
- **Job and CronJob**: tasks that finish; a CronJob repeats them on a schedule. [2, CKAD]
- **Probe**: the check Kubernetes uses to know whether a container is alive (liveness) and whether it can take traffic (readiness). [2]
- **Rolling update**: changing version by replacing pods a few at a time, without cutting the service. [2, 3D cluster]

## Network

- **Service**: a fixed name that always points at the live pods of an application. It is not a server. [3, path of a request]
- **Cluster DNS (CoreDNS)**: turns Service names into addresses. [3]
- **Gateway API and HTTPRoute**: the modern way to let outside traffic in and decide which Service it goes to by domain and path. [3, path of a request]
- **Ingress**: the older way to do the same, still widely used. [CKAD, cluster in layers]
- **Envoy**: the proxy that implements the Gateway in this lab. [3, path of a request]
- **NetworkPolicy**: a firewall between pods: who can talk to whom. [3]
- **Load balancer**: the front door from the internet that spreads visits. On AWS, an ALB or an NLB. [read only; path of a request, cluster in layers]

## Configuration, secrets and permissions

- **ConfigMap**: configuration that is not secret, as variables or files. [4]
- **Secret**: passwords and keys. By default Kubernetes only encodes them, it does not encrypt them: that is why they are brought in from an external manager. [4]
- **External Secrets**: copies secrets from an external manager (1Password, Secrets Manager) into the cluster. [4]
- **ServiceAccount**: the identity a pod uses to talk to the API or to the cloud. [4]
- **RBAC**: the rules for who can do what, usually per namespace. [4, CKAD]

## Capacity and nodes

- **Requests and limits**: the CPU and memory a pod reserves (requests) and cannot go over (limits). The scheduler places pods by their requests. [5]
- **Allocatable**: what is really left on a node for pods. [5]
- **Pending**: a pod that has not found a node it fits on. [5, 3D cluster]
- **Taint and toleration**: a mark on a node that keeps away the pods that do not tolerate it. [1, 5]
- **Cordon and drain**: marking a node so it gets no new pods (cordon) and moving out the ones it has (drain), for example before upgrading it. [5, 3D cluster]
- **PodDisruptionBudget (PDB)**: how many copies may go down at once during maintenance. [5]
- **PriorityClass**: which pods win when not everything fits. [5]
- **Overprovisioning**: keeping spare room so that what matters gets in without waiting for a new machine. [5]
- **Karpenter and NodePool**: Karpenter buys and returns machines based on what the pods ask for; a NodePool says which types it may use. [read only; 5, 3D cluster]
- **Spot**: much cheaper machines that AWS can take back with two minutes notice. [cluster in layers]
- **HPA**: the autoscaler that adds or removes copies based on usage. [cluster in layers]

## Delivery

- **Helm and chart**: a package of manifests with values that change per environment. [6]
- **GitOps**: what runs in the cluster is what a Git repository says; nothing is changed by hand. [6]
- **Argo CD and ApplicationSet**: Argo CD applies Git to the cluster; an ApplicationSet generates many applications from one template. [6]
- **CRD and operator**: a CRD adds a new kind of object to Kubernetes; an operator is the controller that manages it (for example, a database). [CKAD]

## Data

- **PVC and PV**: the PVC is the request for a disk; the PV is the disk it gets. [7]
- **StorageClass**: the type of disk created when one is requested. [7]
- **Availability zone**: a separate data center inside a cloud region. A disk lives in one zone. [7, cluster in layers]

## Observability

- **Prometheus**: stores metrics: numbers that change over time. [8]
- **Grafana**: shows metrics and logs in dashboards. [8]
- **Alertmanager**: decides whom to notify when an alert fires. [8]
- **ServiceMonitor**: tells Prometheus which application to measure. [8]
- **Loki and Alloy**: Loki stores logs; Alloy collects them on each node. [read only]

## Cloud and tools

- **EKS**: Kubernetes run by AWS: AWS runs the control plane and you run the nodes and what runs on them. [cluster in layers]
- **ECS**: AWS's own orchestrator, simpler and AWS only. [cluster in layers]
- **kind**: a Kubernetes cluster that runs inside Docker on your computer. It is the one this lab uses. [Start]
- **Headlamp and k9s**: interfaces to look at the cluster, in the browser and in the terminal. [README]
- **Terraform and Atlantis**: Terraform describes infrastructure as code; Atlantis applies it when a pull request is approved. [read only; cluster in layers]
