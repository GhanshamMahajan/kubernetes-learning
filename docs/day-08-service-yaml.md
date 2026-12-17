# Day 8: Creating a Kubernetes Service with YAML

On Day 7, I created and scaled the `nginx-demo` Deployment with a YAML
manifest. Today I created a second manifest for a `ClusterIP` Service and
used it to reach the Deployment's Nginx Pods by Service name.

> **About these notes:** The screenshots show results from my learning
> cluster. Service and Pod IP addresses are assigned by the cluster and can
> differ in another environment.

## Why use a Service?

A Deployment manages Pods, but clients should not have to track individual
Pod IP addresses. A Service provides a stable endpoint and selects eligible
Pods using labels. Kubernetes updates the Service's backend endpoints as
Pods change.

For this exercise, the Service selector is `app=nginx-demo`, matching the
labels on the Pods created by the `nginx-demo` Deployment.

## 1. Create the Service manifest

I created `nginx-demo-service.yaml` with this configuration. The repository
copy is [manifests/nginx-demo-service.yaml](../manifests/nginx-demo-service.yaml).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-demo-service
  namespace: default
spec:
  type: ClusterIP
  selector:
    app: nginx-demo
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

| Field | What it describes |
| --- | --- |
| `apiVersion: v1` | Services use the core Kubernetes API. |
| `kind: Service` | The resource to create. |
| `metadata.name` | The Service name, `nginx-demo-service`. |
| `spec.type: ClusterIP` | Makes the Service available inside the cluster. |
| `spec.selector` | Selects Pods carrying the `app=nginx-demo` label. |
| `ports[].port` | The port clients use on the Service. |
| `ports[].targetPort` | The destination port on selected Pods. |

The Service selector is not a Deployment selector: it chooses matching Pods
as backends. Since it uses `app=nginx-demo`, it selects the four Pods from
that Deployment, not the three Pods belonging to `nginx-deployment`.

## 2. Validate and apply

I first used a server-side dry run to ask the API server to validate the
manifest without saving the Service:

```sh
kubectl apply --dry-run=server -f nginx-demo-service.yaml
```

The result was:

```text
service/nginx-demo-service created (server dry run)
```

Then I created the Service:

```sh
kubectl apply -f nginx-demo-service.yaml
```

The result was:

```text
service/nginx-demo-service created
```

The dry run checks whether the API server accepts the resource definition; it
does not create the Service or test application connectivity.

## 3. Inspect the Service and its endpoints

I listed the Services:

```sh
kubectl get svc -o wide
```

My output showed `nginx-demo-service` as a `ClusterIP` Service on port
`80/TCP`, with ClusterIP `10.103.143.81`.

I inspected its selector and backends:

```sh
kubectl describe svc nginx-demo-service
```

The output showed:

- **Namespace:** `default`
- **Selector:** `app=nginx-demo`
- **Type:** `ClusterIP`
- **ClusterIP:** `10.103.143.81`
- **Port and target port:** `80/TCP`
- **Endpoints:** four Pod addresses on port 80

The terminal showed three endpoint addresses followed by `+ 1 more...`,
consistent with the four ready `nginx-demo` Pods. The Service's selector
matches those Pods' labels, so Kubernetes can route traffic to them.

## 4. Resolve the Service name and test HTTP

I reused the running `dns-test` Pod to look up the Service's fully qualified
DNS name:

```sh
kubectl exec dns-test -- nslookup nginx-demo-service.default.svc.cluster.local
```

The lookup returned the Service IP `10.103.143.81`. I then requested the
Service by its short name from the same namespace:

```sh
kubectl exec dns-test -- wget -qO- http://nginx-demo-service
```

The response contained the Nginx welcome page, including `Welcome to
nginx!`. Together, the DNS result and HTTP response confirm that the Service
name resolved and a request through the Service reached an Nginx backend.

## What if the selector does not match?

If a Service selects `app=nginx-production` while the intended Pods are
labeled `app=nginx-demo`, the Service resource can still exist, but those
Pods will not be selected. The Service will have no eligible backends from
that Deployment, and requests will not reach its Nginx Pods unless other
matching Pods exist. A selector mismatch is one thing to check when
troubleshooting Service connectivity.

## What I learned

- A YAML manifest can define a Service just as it can define a Deployment.
- `ClusterIP` gives the Service a stable endpoint inside the cluster.
- A Service routes to Pods matching its selector; here, that was the four
  `nginx-demo` Pods, not every Nginx Pod in the cluster.
- The Service DNS name resolved to its ClusterIP from `dns-test`.
- An HTTP request through the Service returned the Nginx welcome page.

## Repeat or clean up

From the repository root, I can validate and apply the saved manifest:

```sh
kubectl apply --dry-run=server -f manifests/nginx-demo-service.yaml
kubectl apply -f manifests/nginx-demo-service.yaml
```

Applying the manifest creates or updates only the Service. To remove only
this exercise's Service while leaving both Deployments and their Pods
running, I can run:

```sh
kubectl delete -f manifests/nginx-demo-service.yaml
```

Before applying or deleting resources, I should check my active Kubernetes
context and confirm that the target is the one I intend to change.

## Up next

Next, I practiced troubleshooting a Service selector mismatch and finding
why a Service had no eligible backends in the
[Day 9 lesson](day-09-service-troubleshooting.md).
