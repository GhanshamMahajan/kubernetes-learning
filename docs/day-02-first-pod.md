# Day 2: My first Kubernetes Pod

After checking that my cluster was healthy, I created a standalone Pod running
Nginx. I then checked its status, found the node and Pod IP, inspected the
events, and used port forwarding to open the Nginx welcome page.

> **About these notes:** The results and screenshots are from my cluster on
> the day I ran the commands. Pod IPs, names, and timings can differ or change
> when a Pod is recreated.

## What is a Pod?

A Pod is the smallest deployable unit in Kubernetes. It runs one or more
closely related containers that share a network identity and can share
storage.

For this exercise, my Pod contains one Nginx container:

```text
Kubernetes cluster
└── Pod: nginx-pod
    └── Container: Nginx
```

The Pod is the Kubernetes resource; the container is the running application
process inside it. Kubernetes scheduled this Pod onto `node01`.

## 1. Create the Pod

I ran this command from the `controlplane` terminal:

```sh
kubectl run nginx-pod --image=nginx:stable --restart=Never
```

| Part | Meaning |
| --- | --- |
| `kubectl run` | Ask Kubernetes to create a Pod. |
| `nginx-pod` | Give the Pod this name. |
| `--image=nginx:stable` | Use the `nginx:stable` container image. |
| `--restart=Never` | Set the Pod's restart policy to `Never`. |

The command returned:

```text
pod/nginx-pod created
```

![The nginx-pod creation command succeeded](images/day-02-01-pod-created.png)

This command creates a **standalone Pod**, not a Deployment. With
`--restart=Never`, the kubelet does not restart the container if it exits, and
there is no Deployment controller to create a replacement Pod. I used this
form intentionally to learn the Pod basics; later, I’ll compare it with a
Deployment, which is the usual way to manage application replicas.

## 2. Check the Pod status

I ran:

```sh
kubectl get pods
```

My output showed `nginx-pod` as `1/1` ready and `Running`, with zero restarts.
The `AGE` value was about 70 seconds when I captured this screenshot.

| Column | Meaning |
| --- | --- |
| `NAME` | Pod name. |
| `READY` | Ready containers out of the total containers in the Pod. |
| `STATUS` | The Pod's current status. |
| `RESTARTS` | Number of times its containers have restarted. |
| `AGE` | How long ago the Pod was created. |

![The Pod is Running and its container is ready](images/day-02-02-pod-status.png)

The Pod can briefly show a status such as `ContainerCreating` while Kubernetes
sets it up. If it gets stuck or shows an error such as `ImagePullBackOff`, I
can inspect it with `kubectl describe pod nginx-pod` and look at the Events
section for clues.

## 3. Find the node and Pod IP

To see extra details, I ran:

```sh
kubectl get pods -o wide
```

My output showed:

| Detail | Value from my output |
| --- | --- |
| Pod | `nginx-pod` |
| Status | `Running`, `1/1` ready |
| Pod IP | `192.168.1.143` |
| Node | `node01` |

![The wide output shows the Pod IP and its node](images/day-02-03-pod-node-and-ip.png)

The Pod IP is assigned by the cluster networking setup and may change if the
Pod is replaced. It is different from the node's IP (`172.30.2.2` in my
earlier cluster output) and the control-plane/API address (`172.30.1.2`).

## 4. Inspect the Pod and its events

I ran:

```sh
kubectl describe pod nginx-pod
```

The output confirmed that:

- The Pod is in the `default` namespace.
- Its status is `Running` and its container is ready.
- The scheduler assigned it to `node01` (`172.30.2.2`).
- It uses the `nginx:stable` image and has a restart count of zero.
- The events show the sequence: `Scheduled`, `Pulling`, `Pulled`,
  `Created`, and `Started`.

Those events tell the story of the Pod starting: Kubernetes selected a node,
the node pulled the image, and the container runtime created and started the
container. In this run, the image pull completed successfully.

![Details and startup events for nginx-pod](images/day-02-04-pod-details.png)

The describe output lists `Port: <none>`. This does not mean Nginx has no
listening port: the container can still listen on port 80. The Pod's
`containerPort` field is descriptive metadata; it does not start a server or
by itself expose a Pod outside the cluster.

## 5. Forward a local port to the Pod

I ran:

```sh
kubectl port-forward pod/nginx-pod 8080:80
```

The command stayed running and reported forwarding from local port `8080` to
port `80` in the Pod. I kept that terminal open and used a second terminal for
the next command.

![kubectl port-forward is forwarding local port 8080 to Pod port 80](images/day-02-05-port-forward.png)

This is a convenient way to test an application without creating a Service.
The forwarding command only works while it is running; I stopped it with
`Ctrl+C` after testing.

## 6. Confirm that Nginx responds

In the second terminal, I ran:

```sh
curl http://127.0.0.1:8080
```

The response contained Nginx's **Welcome to nginx!** page. The Nginx access
log also recorded a `GET /` request with HTTP status `200`, confirming that the
request reached the server successfully.

![curl returned the Nginx welcome page](images/day-02-06-nginx-response.png)

The request path for this test was:

```text
curl on controlplane
    -> 127.0.0.1:8080
    -> kubectl port-forward
    -> port 80 in nginx-pod
    -> Nginx welcome page
```

## 7. Look at the container logs

I ran:

```sh
kubectl logs nginx-pod
```

The output included Nginx startup messages and the request to `/` with status
`200`. Logs are useful for understanding what an application is doing; if an
application is not behaving as expected, they are a good place to look.

![Nginx startup and request messages from kubectl logs](images/day-02-07-container-logs.png)

## What I learned

- A Pod is a Kubernetes resource that runs one or more containers.
- `kubectl run` created my standalone `nginx-pod`.
- The scheduler placed the Pod on `node01`; I did not need to log in to that
  node to manage the Pod.
- A Pod has its own IP, separate from the node and control-plane addresses.
- `kubectl get` gives a quick status; `kubectl describe` shows details and
  startup events; `kubectl logs` shows application output.
- `kubectl port-forward` let me test Nginx locally, and the welcome page plus
  an HTTP `200` in the log confirmed it worked.
- A standalone Pod is useful for learning, but it does not provide the
  replacement and rollout behavior of a Deployment.

## Quick knowledge check

1. What is the difference between a Pod and a Node?
2. Which component chose `node01` for this Pod?
3. If the Pod is on `node01`, do I need to log in to that node to manage it?

<details>
<summary>Answers</summary>

1. A Node is a machine in the cluster; a Pod is a workload Kubernetes runs on
   a node.
2. The scheduler selected the node.
3. No. I can manage the Pod through the Kubernetes API using `kubectl`.

</details>

## Optional cleanup

When I’m finished practicing, I can remove this standalone Pod with:

```sh
kubectl delete pod nginx-pod
```

This deletes the Pod, so I should only run it when I no longer need this
exercise running. Because it is standalone, Kubernetes will not create a
replacement Pod for it.

## Up next

Next, I’ll explore the Pod lifecycle and what happens when a Pod is deleted or
fails. After that, I’ll learn how a Deployment can keep the requested number
of application replicas running.
