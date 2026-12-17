# Day 9: Troubleshooting a Kubernetes Service

On Day 8, I created a `ClusterIP` Service for the `nginx-demo` Deployment.
Today I intentionally changed its selector so it no longer matched the Pod
labels, investigated the missing endpoints, and restored the working
configuration.

> **About these notes:** The commands and output are from my learning
> cluster. Pod names and IP addresses can change as Pods are replaced.

## 1. Check the working labels and selector

I first listed the Pods and their labels:

```sh
kubectl get pods --show-labels
```

The four ready `nginx-demo` Pods had the label `app=nginx-demo`. The three
ready Pods from the other Deployment had `app=nginx-deployment`. The
`dns-test` Pod had `run=dns-test`.

I checked the Service:

```sh
kubectl describe svc nginx-demo-service
```

The Service selector was `app=nginx-demo`, and it showed four endpoints on
port 80. The selector matched the intended Pods.

## 2. Introduce a selector mismatch

For this exercise, I changed only the Service selector in
`nginx-demo-service.yaml` from:

```yaml
selector:
  app: nginx-demo
```

to:

```yaml
selector:
  app: nginx-wrong
```

I left the Deployment and Pod labels unchanged, then applied the modified
Service manifest:

```sh
kubectl apply -f nginx-demo-service.yaml
```

Kubernetes reported:

```text
service/nginx-demo-service configured
```

The Service still existed and kept its ClusterIP, but its selector no
longer matched the `nginx-demo` Pods.

## 3. Investigate the empty endpoints

I described the Service again:

```sh
kubectl describe svc nginx-demo-service
```

The output showed:

```text
Selector:  app=nginx-wrong
IP:        10.103.143.81
Endpoints:
```

There were no endpoints. The Pods had `app=nginx-demo`, while the Service
looked for `app=nginx-wrong`. A valid ClusterIP alone does not mean that a
Service has eligible backends.

EndpointSlices provide another way to inspect backend information:

```sh
kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx-demo-service
```

## 4. Test the broken Service

From the `dns-test` Pod, I tried the same Service request:

```sh
kubectl exec dns-test -- wget -T 5 -qO- http://nginx-demo-service
```

In my cluster, the connection failed with:

```text
wget: can't connect to remote host (10.103.143.81): No route to host
command terminated with exit code 1
```

The exact connection error can depend on the cluster's networking
implementation. The important diagnostic was that the Service had no
eligible endpoints because its selector did not match the Pod labels.

## 5. Restore the Service

I restored the selector to `app=nginx-demo` and applied the manifest again:

```sh
kubectl apply -f nginx-demo-service.yaml
```

Kubernetes reported:

```text
service/nginx-demo-service configured
```

Then I verified the Service selector and endpoints:

```sh
kubectl describe svc nginx-demo-service
```

The selector was `app=nginx-demo`, and four endpoints were listed again.
The displayed Pod IPs differed slightly from the earlier output, which can
happen as Pods change.

Finally, I tested the Service again:

```sh
kubectl exec dns-test -- wget -qO- http://nginx-demo-service
```

This time, the request returned the Nginx welcome page. The repository copy
of the restored manifest is
[manifests/nginx-demo-service.yaml](../manifests/nginx-demo-service.yaml).

## Troubleshooting checklist

When a Service exists but an application cannot be reached, I can check:

1. Is the Service in the expected namespace?
2. Does its selector match the labels on the intended Pods?
3. Does the Service have endpoints or EndpointSlices with backend addresses?
4. Are the selected Pods Ready?
5. Does `targetPort` match the port where the application listens?
6. Can a client resolve and connect to the Service name?

Useful inspection commands include:

```sh
kubectl get svc
kubectl describe svc nginx-demo-service
kubectl get pods --show-labels
kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx-demo-service
kubectl get pods -o wide
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

## What I learned

- A Service can keep its ClusterIP even when it has no eligible endpoints.
- A selector mismatch can prevent traffic from reaching otherwise healthy
  Pods.
- Comparing `kubectl describe svc` with `kubectl get pods --show-labels` can
  reveal a mismatch quickly.
- Restoring the matching selector restored endpoints and successful HTTP
  access through the Service.
- I should verify both the selector and the backend endpoints before
  investigating more complex networking causes.

## Safety note

The mismatch was intentional and temporary. I restored
`app: nginx-demo` after the test. Before changing or applying a manifest, I
should verify my Kubernetes context, and I should not leave a working
Service with an incorrect selector.

## Up next

Next, I started learning how ConfigMaps provide configuration to Kubernetes
workloads in the [Day 10 lesson](day-10-configmaps.md).
