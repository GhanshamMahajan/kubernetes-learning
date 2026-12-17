# Day 4: Exposing my application with a Kubernetes Service

My Nginx Deployment now runs three Pods. Each Pod has its own IP, and a Pod's
IP can change when that Pod is replaced. Today I created a **ClusterIP
Service** to give the Deployment a stable endpoint inside the cluster.

> **About these notes:** The IP addresses and output below are from my
> cluster when I ran the commands. A ClusterIP is assigned when a Service is
> created and can be different in another cluster.

## Why use a Service?

Connecting directly to a Pod IP is inconvenient: Pods can be replaced, and a
replacement can receive a different IP. A Service gives clients a stable
network endpoint and routes traffic to the Pods selected as its backends.

For this exercise, I created a Service in front of my Nginx Deployment:

```text
Client
  -> nginx-service (stable ClusterIP)
      -> one of the eligible Nginx Pods
```

## 1. Check the control-plane taint

Earlier, one of my Nginx replicas was scheduled on `controlplane`. I checked
the node's taints with:

```sh
kubectl describe node controlplane | grep -i taints
```

The output was:

```text
Taints: <none>
```

![The control-plane node reports no taints](images/day-04-01-controlplane-taints.png)

This confirms that no taints were reported for the node in this output.
Taints can prevent Pods from scheduling unless they tolerate them; other
scheduling rules and available resources can still affect placement.

## 2. Create a ClusterIP Service

I exposed the Deployment on port 80:

```sh
kubectl expose deployment nginx-deployment \
  --name=nginx-service \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP
```

The command returned:

```text
service/nginx-service exposed
```

| Option | Meaning |
| --- | --- |
| `expose deployment nginx-deployment` | Create a Service for the existing Deployment. |
| `--name=nginx-service` | Name the Service. |
| `--port=80` | Set the port clients use on the Service. |
| `--target-port=80` | Send traffic to port 80 on the selected Pods. |
| `--type=ClusterIP` | Make the Service available through an internal cluster IP. |

![Creating the Service and listing Services](images/day-04-02-create-and-list-service.png)

The command selected the Deployment's Pods using the label
`app=nginx-deployment`, as shown by `kubectl describe service`.

## 3. Check the Service address

I listed Services with:

```sh
kubectl get services
```

My output showed:

| Service | Type | Cluster IP | Port |
| --- | --- | --- | --- |
| `kubernetes` | ClusterIP | `10.96.0.1` | `443/TCP` |
| `nginx-service` | ClusterIP | `10.96.118.178` | `80/TCP` |

![The new Service has ClusterIP 10.96.118.178](images/day-04-05-services-wide.png)

The Service IP, `10.96.118.178`, is different from the individual Pod IPs.
It is the stable address I can use to reach this Service from within the
cluster while the Service exists. `EXTERNAL-IP` is `<none>` because this is
not an externally exposed Service type.

## 4. Check the Service backends

I queried the EndpointSlice associated with the Service:

```sh
kubectl get endpointslices -l kubernetes.io/service-name=nginx-service
```

The output listed three IPv4 endpoints on port 80:

```text
192.168.1.221
192.168.0.240
192.168.1.237
```

Then I inspected the Service:

```sh
kubectl describe service nginx-service
```

The details showed:

- **Selector:** `app=nginx-deployment`
- **Type:** `ClusterIP`
- **Service IP:** `10.96.118.178`
- **Service port:** `80/TCP`
- **Target port:** `80/TCP`
- **Endpoints:** the three Nginx Pod IPs on port 80

![EndpointSlice and Service details show the three Nginx backends](images/day-04-03-service-endpoints.png)

EndpointSlices record the Pod addresses that are backends for a Service. If a
Pod is replaced, Kubernetes updates the Service's backend information; I do
not need to configure the new Pod IP by hand.

![Detailed Service output, including its selector, ClusterIP, port, and endpoints](images/day-04-06-service-details.png)

## 5. Test the ClusterIP

From the `controlplane` terminal, I requested the Service IP:

```sh
curl http://10.96.118.178
```

The response contained the **Welcome to nginx!** page.

![curl to the ClusterIP returns the Nginx welcome page](images/day-04-04-curl-clusterip.png)

This confirms that, from this terminal, the request reached the Service and
an Nginx backend responded. It does not expose the Service outside the
cluster; ClusterIP is an internal Service type.

## How the Service fits together

When I request `http://10.96.118.178`, the cluster networking layer handles
the Service address and directs the connection to an eligible backend Pod.
The Service selector and EndpointSlice connect the stable Service endpoint
with the current Nginx Pod addresses.

| Address type | Example from my environment | What it identifies |
| --- | --- | --- |
| Node IP | `172.30.2.2` | A Kubernetes node. |
| Pod IP | `192.168.1.221` | An individual Pod. |
| Service ClusterIP | `10.96.118.178` | The stable internal endpoint for this Service. |

I should use the Service address rather than relying on a Pod IP when I want
to reach this application from within the cluster.

## What I learned

- A Service provides a stable endpoint for reaching a changing set of Pods.
- `ClusterIP` is an internal Service type; my Service has no external IP.
- The Service selects the Deployment's Pods using `app=nginx-deployment`.
- The EndpointSlice listed all three current Nginx Pod addresses on port 80.
- Curling the ClusterIP from `controlplane` returned the Nginx welcome page.
- The `controlplane` node reported `Taints: <none>` in my check.

## Optional cleanup

If I want to remove only the Service and keep the Deployment and its Pods
running, I can run:

```sh
kubectl delete service nginx-service
```

## Up next

Next, I’ll learn about `NodePort` and `LoadBalancer` Services and how they
differ from ClusterIP when accessing an application from outside the cluster.
