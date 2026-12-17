# Day 3: Pod lifecycle and self-healing

Today I compared two ways to run an application:

1. A standalone Pod, which I created directly.
2. A Deployment, which manages a ReplicaSet that maintains the requested
   number of Pods.

I deleted the standalone Pod and saw that it was not replaced. Then I created
a Deployment, deleted the Pod it managed, and watched Kubernetes create a
replacement.

> **About these notes:** The resource names, IPs, and timings below come from
> my cluster when I ran the exercise. Generated Pod names and IP addresses can
> differ in another run.

## 1. Delete the standalone Pod

Before deleting it, I checked that `nginx-pod` was running:

```sh
kubectl get pods -o wide
```

The Pod was `1/1` ready and running on `node01`, with Pod IP
`192.168.1.143`.

![Standalone nginx-pod before deletion](images/day-03-01-standalone-pod-before-delete.png)

I deleted it:

```sh
kubectl delete pod nginx-pod
```

Kubernetes confirmed:

```text
pod "nginx-pod" deleted from default namespace
```

![Deleting the standalone Pod](images/day-03-02-delete-standalone-pod.png)

Then I checked again:

```sh
kubectl get pods
```

The result was:

```text
No resources found in default namespace.
```

![No Pods remain in the default namespace](images/day-03-03-no-pods-left.png)

This is expected. I created `nginx-pod` directly, with no Deployment or other
workload controller responsible for maintaining it. Deleting a standalone Pod
does not ask Kubernetes to create a new one.

## 2. Create a Deployment

Next, I asked Kubernetes to run one replica of Nginx:

```sh
kubectl create deployment nginx-deployment --image=nginx:stable --replicas=1
```

Kubernetes responded:

```text
deployment.apps/nginx-deployment created
```

![Creating the nginx Deployment](images/day-03-04-create-deployment.png)

A **Deployment** records the desired state for an application and manages
updates. It creates a **ReplicaSet**, and that ReplicaSet creates and maintains
the requested number of Pods.

```text
Deployment: nginx-deployment
└── ReplicaSet: nginx-deployment-868d44c859
    └── Pod: nginx-deployment-868d44c859-cdr9c
```

The names above are from this run. The suffixes are generated and can be
different in another cluster or after a change to the Pod template.

I checked the Deployment:

```sh
kubectl get deployments
```

My output showed `nginx-deployment` with `1/1` ready, `1` up-to-date, and
`1` available replica.

![The Deployment reports one ready and available replica](images/day-03-05-deployment-ready.png)

Then I checked where its Pod was running:

```sh
kubectl get pods -o wide
```

The generated Pod name was
`nginx-deployment-868d44c859-cdr9c`. It was `Running` and `1/1` ready on
`node01`, with Pod IP `192.168.1.114`.

![The Deployment-managed Pod is running on node01](images/day-03-06-deployment-pod.png)

## 3. Delete the Deployment-managed Pod

I checked the Pod name before deleting it:

```sh
kubectl get pods
```

![Checking the generated Pod name](images/day-03-07-pod-before-deletion.png)

Then I deleted that Pod:

```sh
kubectl delete pod nginx-deployment-868d44c859-cdr9c
```

Kubernetes confirmed that the Pod was deleted from the `default` namespace.

![Deleting the Pod managed by the Deployment](images/day-03-08-delete-deployment-pod.png)

I watched for changes:

```sh
kubectl get pods -w
```

The Deployment-managed Pod was replaced with a new Pod named
`nginx-deployment-868d44c859-fvxlf`. The screenshot shows it `Running` and
`1/1` ready.

![kubectl get pods -w shows the replacement Pod](images/day-03-09-watch-replacement-pod.png)

The Pod name changed, but the ReplicaSet name stayed
`nginx-deployment-868d44c859`. The ReplicaSet is responsible for making the
actual number of Pods match its desired number. After I deleted the Pod, the
ReplicaSet noticed that it had zero and created another one.

I also checked the ReplicaSet directly:

```sh
kubectl get replicasets
```

My output showed `DESIRED`, `CURRENT`, and `READY` all equal to `1`.

![The ReplicaSet has one desired, current, and ready Pod](images/day-03-10-replicaset.png)

### Repeating the self-healing test

I repeated the test with the Pod that was running at the time:

```sh
kubectl get pods -o wide
kubectl delete pod nginx-deployment-868d44c859-qlvl8
kubectl get pods -o wide
```

The Pod `nginx-deployment-868d44c859-qlvl8` was deleted. The next output
showed a replacement, `nginx-deployment-868d44c859-pd6ms`, running and ready
on `node01`. Its Pod IP was `192.168.1.221`; the deleted Pod's IP had been
`192.168.1.60`.

![Deleting a Deployment-managed Pod and observing its replacement](images/day-03-11-self-healing-replacement.png)

The replacement name and IP are different because Kubernetes created a new
Pod. The Deployment's requested replica count remained one, so its ReplicaSet
created a replacement to bring the count back to the desired state.

## 4. Scale the Deployment to three replicas

After confirming self-healing, I changed the desired replica count from one
to three:

```sh
kubectl scale deployment nginx-deployment --replicas=3
```

Kubernetes confirmed:

```text
deployment.apps/nginx-deployment scaled
```

I checked the Pods:

```sh
kubectl get pods -o wide
```

The first output briefly showed one new Pod in `ContainerCreating`. In the
later output, all three Pods were `Running` and `1/1` ready, with zero
restarts. The final output showed this placement:

| Pod IP | Node | Status |
| --- | --- | --- |
| `192.168.1.237` | `node01` | Running, `1/1` ready |
| `192.168.0.240` | `controlplane` | Running, `1/1` ready |
| `192.168.1.221` | `node01` | Running, `1/1` ready |

![Scaling to three replicas and checking the final Pod status](images/day-03-12-scale-to-three-replicas.png)

I also checked the ReplicaSet:

```sh
kubectl get replicasets
```

Its output showed `DESIRED`, `CURRENT`, and `READY` all equal to `3`.
Together, the Pod and ReplicaSet output show that the cluster reached the
requested count.

One useful observation: one of the three Pods was scheduled on
`controlplane`, while two were on `node01`. Node placement depends on the
cluster's scheduling rules and available resources. I should check the actual
`NODE` column rather than assume that workloads can only run on the worker.

## What these results show

| What I created | What happened when its Pod was deleted? | Why? |
| --- | --- | --- |
| Standalone Pod: `nginx-pod` | It stayed deleted. | No controller was managing it. |
| Deployment: `nginx-deployment` | A new Pod was created. | Its ReplicaSet reconciled the Pod count with the desired replica count. |

This ongoing process of comparing actual state with desired state and taking
action is called **reconciliation**. It is the basis of Kubernetes
self-healing for controller-managed workloads.

`--restart=Never`, which I used for the standalone Pod in Day 2, controls what
happens if that Pod's container exits. It does not create a replacement Pod
after the Pod itself is deleted. A Deployment provides a separate controller
that maintains the requested replica count.

## What I learned

- Deleting a standalone Pod does not make Kubernetes recreate it.
- A Deployment manages a ReplicaSet, and the ReplicaSet maintains the
  requested number of Pods.
- Deleting a Deployment-managed Pod does not delete the Deployment or change
  its desired replica count.
- Kubernetes created a replacement Pod with a new generated name.
- Scaling the Deployment changed the desired replica count, and the ReplicaSet
  created Pods until all three were ready.
- The scheduler placed workloads on both `node01` and `controlplane` in this
  run.
- `kubectl get deployments`, `kubectl get replicasets`, and `kubectl get pods`
  show different parts of the workload hierarchy.

## Current cluster state

At the end of this exercise, the Deployment requested three replicas, and the
captured output showed all three Pods running and ready. I should check my
active Kubernetes context before making further changes, especially before
scaling down or deleting the Deployment.

## Optional cleanup

If I want to remove the exercise entirely, I can delete the Deployment:

```sh
kubectl delete deployment nginx-deployment
```

Deleting the Deployment also removes the ReplicaSet and the Pod it manages.
I should only run this if I no longer want the application running.

## Up next

Next, I’ll learn how to expose an application with a Kubernetes Service, so
clients can reach Pods without relying on a Pod IP that may change.
