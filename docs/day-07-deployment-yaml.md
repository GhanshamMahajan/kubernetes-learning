# Day 7: Creating a Deployment with YAML

Until now, I have created resources using commands such as `kubectl run` and
`kubectl create deployment`. Today I wrote a YAML file describing an Nginx
Deployment, applied it, and changed its replica count by editing the file.

> **About these notes:** The screenshots show what happened in my learning
> cluster. Pod names, IPs, and scheduling decisions can differ in another run.

## Imperative and declarative approaches

An imperative command asks Kubernetes to perform an action, such as creating
a Deployment or scaling it. With a declarative configuration, I describe the
desired state in a file and apply it. Kubernetes works to reconcile the
actual resources with that desired state.

Both approaches are useful. A YAML file is especially helpful when I want to
review, share, and repeat a configuration.

## 1. Write the Deployment manifest

On the control-plane machine, I created `nginx-demo.yaml`. The original file
requested **two** replicas:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-demo
  namespace: default
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-demo
  template:
    metadata:
      labels:
        app: nginx-demo
    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - containerPort: 80
```

The final version is saved in [manifests/nginx-demo.yaml](../manifests/nginx-demo.yaml)
with **four** replicas, reflecting the scaling exercise below.

| Field | What it describes |
| --- | --- |
| `apiVersion: apps/v1` | The API version for a Deployment. |
| `kind: Deployment` | The kind of resource. |
| `metadata` | The Deployment's name and namespace. |
| `replicas` | The desired number of Pods. |
| `selector.matchLabels` | Labels used to identify Pods belonging to the Deployment. |
| `template.metadata.labels` | Labels applied to Pods created from the template. |
| `containers` | The container name, image, and declared port in each Pod. |

The selector and the Pod template labels must match: Kubernetes validates
this for a Deployment so its controller can manage the intended Pods. Here,
both specify `app: nginx-demo`. The label also keeps these Pods distinct from
my earlier `nginx-deployment` workload.

`containerPort: 80` documents the container port; it does **not** create a
Service or expose the application outside the cluster.

## 2. Validate and apply the manifest

I first asked the API server to validate the configuration without saving it:

```sh
kubectl apply --dry-run=server -f nginx-demo.yaml
```

The output was:

```text
deployment.apps/nginx-demo created (server dry run)
```

The dry run did not persist the Deployment. It checked the request with the
API server; it did not prove that the Pods would start successfully.

Next, I created the Deployment:

```sh
kubectl apply -f nginx-demo.yaml
kubectl get deployments
```

The captured output showed `nginx-demo` as `2/2` ready and the existing
`nginx-deployment` as `3/3` ready.

![The original manifest, server dry run, apply, and Deployment status](images/day-07-01-manifest-dry-run-and-apply.png)

> The commands above refer to the file I created on the control-plane machine.
> From this repository's root, use `manifests/nginx-demo.yaml` as the file
> argument instead. That saved version already requests four replicas.

## 3. Check the new Pods

I ran:

```sh
kubectl get pods -o wide
```

The output showed two `nginx-demo` Pods running and `1/1` ready: one on
`controlplane` and one on `node01`. My existing three `nginx-deployment` Pods
and the DNS test Pod were also listed.

![Two nginx-demo Pods running alongside existing workloads](images/day-07-02-two-replica-pods.png)

## 4. Scale by changing the YAML

I edited the file and changed:

```yaml
replicas: 2
```

to:

```yaml
replicas: 4
```

![The updated manifest requests four replicas](images/day-07-03-manifest-four-replicas.png)

Then I reapplied it and inspected the resources:

```sh
kubectl apply -f nginx-demo.yaml
kubectl get pods -o wide
kubectl get deployment nginx-demo
kubectl get replicasets
```

The apply reported `deployment.apps/nginx-demo configured`. The Deployment
showed `4/4` ready, `4` up-to-date, and `4` available. Its ReplicaSet showed
`DESIRED`, `CURRENT`, and `READY` all at `4`; the earlier Deployment's
ReplicaSet still showed three ready replicas.

![Applying the updated manifest and checking Pods, Deployment, and ReplicaSets](images/day-07-04-apply-four-replicas.png)

This demonstrated declarative scaling: I changed the desired replica count
in the file and reapplied it, and Kubernetes reconciled the workload to four
Pods. I did not use `kubectl scale` for this change.

## What I learned

- A manifest describes the desired state of a Kubernetes resource.
- A server-side dry run checks a request without persisting it.
- The Deployment's selector must match its Pod template labels.
- Changing `replicas` and reapplying the file can scale the Deployment.
- The final captured state had four ready `nginx-demo` Pods; the earlier
  `nginx-deployment` remained at three ready replicas.

## Repeat or clean up

From the repository root, I can inspect and validate the saved manifest:

```sh
kubectl apply --dry-run=server -f manifests/nginx-demo.yaml
```

Applying the saved manifest creates or updates `nginx-demo` in the `default`
namespace and requests four replicas:

```sh
kubectl apply -f manifests/nginx-demo.yaml
```

When finished, I can remove **only** this exercise's Deployment and its
managed Pods:

```sh
kubectl delete -f manifests/nginx-demo.yaml
```

Before applying or deleting anything, I should check the active context and
confirm that the target resource is the one I intend to change. These
commands do not clean up the separate `nginx-deployment` or `dns-test` Pod.

## Up next

Next, I’ll write a Service manifest to expose a Deployment and explore how
its selector connects the Service to the intended Pods.
