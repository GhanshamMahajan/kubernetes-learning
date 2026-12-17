# Day 5: Accessing an application with NodePort

In Day 4, I created a ClusterIP Service that I could reach from inside the
cluster. Today I created a second Service of type **NodePort** and tested
Nginx through both the worker node's IP and the control-plane node's IP.

> **About these notes:** The IPs, port, and output below are from my cluster
> when I ran the commands. Kubernetes may assign a different ClusterIP or
> NodePort in another run.

## What is a NodePort Service?

A NodePort Service exposes a Service on a port of each node. A client can
connect to a node IP and that port; the Service then routes traffic to one of
its eligible backend Pods.

My existing ClusterIP Service remains in place. I created a separate
NodePort Service for the same Deployment, so both Services select the same
Nginx Pods:

```text
Client
  -> node IP:30345
      -> nginx-nodeport
          -> one of the eligible Nginx Pods
```

## 1. Create the NodePort Service

I ran:

```sh
kubectl expose deployment nginx-deployment \
  --name=nginx-nodeport \
  --type=NodePort \
  --port=80 \
  --target-port=80
```

Kubernetes confirmed:

```text
service/nginx-nodeport exposed
```

![Creating the NodePort Service](images/day-05-01-create-nodeport-service.png)

The Service selects the Deployment's Pods with the label
`app=nginx-deployment`. This is the same group of Nginx Pods used by my
ClusterIP Service.

## 2. Find the assigned NodePort

I checked the Services:

```sh
kubectl get svc
```

My output showed:

| Service | Type | Cluster IP | Ports |
| --- | --- | --- | --- |
| `nginx-nodeport` | NodePort | `10.99.106.99` | `80:30345/TCP` |
| `nginx-service` | ClusterIP | `10.96.118.178` | `80/TCP` |

![The Services list shows the NodePort and the existing ClusterIP Service](images/day-05-02-services-list.png)

I also checked the NodePort Service directly:

```sh
kubectl get svc nginx-nodeport
```

The assigned NodePort in my output was `30345`.

![The NodePort Service uses node port 30345](images/day-05-03-nodeport-details.png)

In the `PORT(S)` value `80:30345/TCP`:

- `80` is the Service port.
- `30345` is the NodePort on the cluster nodes.

The default Kubernetes NodePort range is usually `30000–32767`, but a
cluster can be configured differently. I should use the port Kubernetes
actually assigned rather than assume it will always be `30345`.

The NodePort Service also has a ClusterIP (`10.99.106.99`), so it can be
reached through the Service inside the cluster as well as through a node
address and the NodePort. The existing `nginx-service` remains a separate
ClusterIP Service.

## 3. Inspect the Service and its backends

I ran:

```sh
kubectl describe svc nginx-nodeport
```

The output showed:

- **Type:** `NodePort`
- **Selector:** `app=nginx-deployment`
- **Service port:** `80/TCP`
- **Target port:** `80/TCP`
- **NodePort:** `30345/TCP`
- **Endpoints:** `192.168.1.221:80`, `192.168.0.240:80`, and
  `192.168.1.237:80`
- **External Traffic Policy:** `Cluster`
- **Internal Traffic Policy:** `Cluster`

![The NodePort Service selector and endpoint details](images/day-05-05-describe-nodeport-service.png)

![Additional captured output for the NodePort Service](images/day-05-06-nodeport-service-details.png)

The endpoints are the current Nginx Pod IPs. The Service provides a stable
way to reach the application without needing to connect to a particular Pod
IP.

## 4. Test through the worker node

From the `controlplane` terminal, I tested the worker node address and port:

```sh
curl http://172.30.2.2:30345
```

The response contained the Nginx **Welcome to nginx!** page.

![The worker node IP and NodePort return the Nginx welcome page](images/day-05-04-worker-node-test.png)

I also retrieved the assigned port from Kubernetes instead of typing it
manually, then tested the worker address again:

```sh
NODEPORT=$(kubectl get svc nginx-nodeport -o jsonpath='{.spec.ports[0].nodePort}')
curl http://172.30.2.2:$NODEPORT
```

This request also returned the Nginx welcome page.

![Dynamically retrieving the NodePort and testing the worker address](images/day-05-07-dynamic-nodeport-test-worker.png)

## 5. Test through the control-plane node

Using the same `NODEPORT` value, I ran:

```sh
curl http://172.30.1.2:$NODEPORT
```

This request also returned the Nginx welcome page.

![The control-plane node IP and NodePort return the Nginx welcome page](images/day-05-08-controlplane-nodeport-test.png)

The NodePort Service reports `External Traffic Policy: Cluster`. In this
configuration, a request received on a node can be forwarded to an eligible
backend Pod elsewhere in the cluster. My tests confirm that both node
addresses worked from the `controlplane` terminal. They do **not** prove that
the Service is reachable from outside the cluster or from every client
network; firewalls and network routing can affect that.

## ClusterIP and NodePort compared

| Service | Address I used | Typical scope |
| --- | --- | --- |
| `nginx-service` (ClusterIP) | `10.96.118.178:80` | Internal cluster access. |
| `nginx-nodeport` (NodePort) | `172.30.2.2:30345` or `172.30.1.2:30345` | Node address and NodePort; reachability depends on network access. |

One NodePort Service can route to the selected Pods; I do not need a separate
NodePort for each Pod. The endpoint list shows which Pods are currently
eligible. These curl tests do not establish that requests are distributed
equally among all backends.

## What I learned

- A NodePort Service opens a Kubernetes-assigned port on cluster nodes.
- My NodePort is `30345`, and the Service port is `80`.
- The NodePort Service and existing ClusterIP Service select the same
  Deployment Pods.
- Requests to both `172.30.2.2:30345` and `172.30.1.2:30345` returned the
  Nginx welcome page from my `controlplane` terminal.
- A successful test from a cluster node does not guarantee access from an
  external network.

## Optional cleanup

If I want to remove only the NodePort Service and keep the Deployment,
Pods, and ClusterIP Service, I can run:

```sh
kubectl delete service nginx-nodeport
```

## Up next

Next, I’ll explore [Kubernetes DNS](day-06-kubernetes-dns.md) for accessing
Services by name. I’ll learn about `LoadBalancer` Services later.
