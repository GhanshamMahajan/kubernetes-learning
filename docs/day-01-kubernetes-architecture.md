# Day 1: Getting to know my Kubernetes cluster

Before deploying an application, I wanted to understand the cluster I’ll be
working with. In this lesson, I checked the nodes, namespaces, system Pods, and
the connection between `kubectl` and the cluster.

> **About these notes:** The outputs below are from my cluster when I ran the
> commands. Cluster names, versions, addresses, and resource counts may be
> different in another environment or may change later.

## What is Kubernetes?

Kubernetes is a system for running and managing containerized applications. I
describe the state I want—for example, how many copies of an application
should be running—and Kubernetes works to keep the cluster close to that
desired state.

If I later ask Kubernetes to run three copies of an application, it can create
Pods for them and work to replace a Pod if one stops working. I’ll explore
Pods and Deployments hands-on in a later lesson.

## My cluster at a glance

I have two nodes:

| Node | Role | Status | Internal IP | Kubernetes version |
| --- | --- | --- | --- | --- |
| `controlplane` | Control plane | Ready | `172.30.1.2` | `v1.37.1` |
| `node01` | Worker | Ready | `172.30.2.2` | `v1.37.1` |

Both nodes report Ubuntu 24.04.5 LTS, kernel `6.8.0-155-generic`, and
`containerd://2.2.1` as their container runtime in the captured output.

In the `ROLES` column, Kubernetes labels the first node `control-plane` and
shows `<none>` for `node01`. That does **not** mean `node01` is broken or
unusable; it means no additional role label is displayed for it. It is still a
Ready node that can run workloads.

### Checking the nodes

I ran:

```sh
kubectl get nodes -o wide
```

`kubectl get` asks Kubernetes to list a resource. Here, `nodes` is the resource
type, and `-o wide` adds useful columns such as internal IP, operating system,
kernel, and container runtime.

![Output of kubectl get nodes -o wide](images/nodes-wide.png)

## The control plane and the worker

I find it helpful to think of the **control plane** as the part of Kubernetes
that coordinates the cluster, and a **worker node** as a machine where
application workloads can run.

Some of the main Kubernetes components are:

| Component | In plain language |
| --- | --- |
| API server | The Kubernetes API endpoint. Tools such as `kubectl` send requests here. |
| Scheduler | Chooses a suitable node for a newly created Pod. |
| Controller manager | Runs controllers that compare the current state with the desired state and respond to differences. |
| etcd | Stores Kubernetes cluster state and configuration. |
| Kubelet | Runs on a node and communicates with the control plane to make sure assigned Pods are running. |
| Container runtime | Runs the containers for Pods; my nodes report `containerd`. |
| Network components | Provide connectivity for Pods and Services. This cluster uses Cilium, as reflected in the node conditions and system Pods. |

This is a conceptual overview, not a complete inventory of every component or
how it is installed. Kubernetes distributions can arrange their components
differently.

## Namespaces: organizing resources

A namespace is a way to group namespaced Kubernetes resources inside a
cluster. For example, `kube-system` contains system workloads, while
`default` is the namespace used when I don’t specify one in a command.

I ran:

```sh
kubectl get namespaces
```

My output included `default`, `kube-system`, `kube-public`,
`kube-node-lease`, `cilium-secrets`, and `local-path-storage`. The last two
are related to components installed in this cluster; their presence is one
reason cluster output can differ between setups.

![Output of kubectl get namespaces](images/namespaces.png)

When I run `kubectl get pods` without a namespace option, it only checks the
current namespace (usually `default`). That’s why an empty result there does
not mean the whole cluster has no Pods.

## Looking at Pods across the cluster

To see Pods in every namespace, I ran:

```sh
kubectl get pods -A
```

`-A` is shorthand for `--all-namespaces`. My captured output showed Pods in
`kube-system` and `local-path-storage`, including:

- Cilium components, which provide cluster networking.
- CoreDNS, which provides DNS-based service discovery inside the cluster.
- Control-plane components such as the API server, scheduler, controller
  manager, and etcd.
- A local path storage provisioner.

The `READY` column shows how many containers in each Pod are ready. `STATUS`
shows the Pod’s current phase/status, and `RESTARTS` counts container
restarts. In this screenshot, the listed Pods were `Running` and `1/1` ready;
some had non-zero restart counts. A past restart does not by itself mean a Pod
is currently unhealthy, but repeated or recent restarts are worth
investigating with `kubectl describe` and `kubectl logs`.

![Output of kubectl get pods -A](images/pods-all-namespaces.png)

## Inspecting the worker node

I ran:

```sh
kubectl describe node node01
```

`kubectl describe` gives a more detailed view of a resource than `kubectl
get`. For this node, I looked at:

- **Conditions:** `Ready` was `True`; memory, disk, and PID pressure were
  `False`. The Cilium-related network condition was also healthy in the output.
- **Addresses:** the node’s internal IP was `172.30.2.2`.
- **Capacity and allocatable:** capacity is the node’s reported total
  resources; allocatable is the amount Kubernetes makes available for Pods.
- **Non-terminated Pods:** the output listed two Cilium Pods on this node.
- **Events:** the output included the node registration and a `NodeReady`
  event.

Resource requests and limits shown for Pods are useful clues about how much
CPU or memory workloads ask for or are allowed to use. I’ll study those
settings in a later lesson.

![Output of kubectl describe node node01](images/describe-node-node01.png)

## How `kubectl` reaches the cluster

I ran:

```sh
kubectl cluster-info
```

The output said the Kubernetes control plane was available at
`https://172.30.1.2:6443` and showed the CoreDNS service-proxy URL. This
confirms that `kubectl` could reach the configured cluster when I ran the
command. The endpoint is specific to my environment.

![Output of kubectl cluster-info](images/cluster-info.png)

The flow, at a high level, is:

1. I enter a command using `kubectl`.
2. `kubectl` sends a request to the Kubernetes API server using the active
   cluster context.
3. The API server returns the requested information, or handles a request to
   change cluster state.

That is why it is important to check the active context before running
commands that create, update, or delete resources.

## Commands from this lesson

These commands inspect cluster state; they do not create or delete
Kubernetes resources:

```sh
kubectl get nodes -o wide
kubectl get namespaces
kubectl get pods -A
kubectl describe node node01
kubectl cluster-info
```

Some useful command patterns I learned:

| Command | What it tells me |
| --- | --- |
| `kubectl get <resource>` | A quick list or summary of resources. |
| `kubectl get pods -A` | Pods across all namespaces. |
| `kubectl describe <resource> <name>` | Detailed information, conditions, and events for one resource. |
| `kubectl cluster-info` | The API server and cluster service endpoint information. |

## What I learned

- My cluster has one Ready control-plane node and one Ready worker node.
- `kubectl` was able to reach the control plane at the time I checked.
- Namespaces help group resources; a command without `-A` only shows the
  current namespace.
- Kubernetes system components and networking/storage components also appear
  as Pods.
- `Running` and `Ready` are useful status signals, while restart counts and
  events can provide additional context.
- `kubectl get` is a quick overview; `kubectl describe` helps me investigate
  a resource in more detail.

## Practice before the next lesson

Run these commands again and compare the results with the screenshots:

```sh
kubectl get nodes -o wide
kubectl get namespaces
kubectl get pods -A
kubectl cluster-info
```

Before sharing output publicly, review it for internal addresses, usernames,
or other details you do not want to disclose.

## Up next

In Day 2, I’ll create my first Pod and learn how to inspect its status, view
its logs, and remove it when I’m finished. I’ll clearly mark any commands
that change the cluster before using them.
