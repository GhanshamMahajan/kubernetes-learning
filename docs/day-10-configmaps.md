# Day 10: Kubernetes ConfigMaps

Today I started learning how Kubernetes stores non-sensitive application
configuration separately from container images. I created a ConfigMap, used
it to populate environment variables in a test Pod, and then updated one of
its values.

> **Progress:** I created the ConfigMap and Pod, verified the initial
> environment variables, updated `APP_ENV`, and recreated the Pod. The
> reported final value in the recreated Pod was `production`.

## What is a ConfigMap?

A ConfigMap stores non-sensitive key-value configuration. A Pod can use
ConfigMap values as environment variables or as files mounted into a
container. This makes it possible to vary configuration between
environments without rebuilding the container image.

For example, development and production might use different values for
`APP_ENV` or `LOG_LEVEL`. ConfigMaps are for non-sensitive values; passwords
and other credentials should not be stored in a ConfigMap.

## 1. Create the ConfigMap

The initial configuration used `APP_ENV: "development"`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: default
data:
  APP_ENV: "development"
  LOG_LEVEL: "debug"
  APP_MESSAGE: "Welcome to Kubernetes ConfigMap Learning"
```

I validated and applied the initial configuration:

```sh
kubectl apply --dry-run=server -f app-config.yaml
kubectl apply -f app-config.yaml
kubectl get configmaps
```

The dry run reported:

```text
configmap/app-config created (server dry run)
```

Applying it reported:

```text
configmap/app-config created
```

`kubectl get configmaps` showed `app-config` with three data entries. I
inspected its values with:

```sh
kubectl describe configmap app-config
```

The output showed:

| Key | Initial value |
| --- | --- |
| `APP_ENV` | `development` |
| `LOG_LEVEL` | `debug` |
| `APP_MESSAGE` | `Welcome to Kubernetes ConfigMap Learning` |

## 2. Create a Pod that consumes the ConfigMap

I created a separate test Pod rather than changing the existing Nginx
Deployment. Its manifest references `app-config` through `envFrom`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-demo
  namespace: default
spec:
  containers:
    - name: busybox
      image: busybox:1.36
      command:
        - sh
        - -c
        - sleep 3600
      envFrom:
        - configMapRef:
            name: app-config
```

The saved manifests are [manifests/app-config.yaml](../manifests/app-config.yaml)
and [manifests/configmap-demo.yaml](../manifests/configmap-demo.yaml).
The repository ConfigMap manifest reflects the latest value shown in my
terminal, `APP_ENV: "production"`; the initial value for this exercise was
`development`. The commands above use the filenames from my control-plane
home directory. From the repository root, I use the paths under `manifests/`.

To reproduce the same sequence from the saved files, I first set
`APP_ENV` to `development` in `manifests/app-config.yaml` and apply it before
creating the Pod. After the Pod is running, I change the value to
`production` and apply the ConfigMap again. The saved ConfigMap is left at
the latest `production` value.

I applied the Pod manifest and checked its status:

```sh
kubectl apply -f configmap-demo.yaml
kubectl get pods
```

Kubernetes reported `pod/configmap-demo created`, and the Pod appeared as
`1/1 Running`.

## 3. Verify the initial environment variables

Before updating the ConfigMap, I read each variable inside the container:

```sh
kubectl exec configmap-demo -- printenv APP_ENV
kubectl exec configmap-demo -- printenv LOG_LEVEL
kubectl exec configmap-demo -- printenv APP_MESSAGE
```

The commands returned, respectively:

```text
development
debug
Welcome to Kubernetes ConfigMap Learning
```

These results confirm that the container received the initial ConfigMap
values.

## 4. Update the ConfigMap

After creating the Pod, I changed the ConfigMap value from:

```yaml
APP_ENV: "development"
```

to:

```yaml
APP_ENV: "production"
```

Then I reapplied the ConfigMap:

```sh
kubectl apply -f app-config.yaml
```

The terminal reported:

```text
configmap/app-config configured
```

The repository copy at [manifests/app-config.yaml](../manifests/app-config.yaml)
contains this latest `production` value.

### Do environment variables update automatically?

No. Environment variables sourced from a ConfigMap are set when a container
starts. Updating the ConfigMap does not change environment variables in an
already-running container, whether its Pod is standalone or managed by a
Deployment. A new container start can receive the updated value. This
differs from ConfigMap data mounted as files, which can eventually be updated
by Kubernetes; a `subPath` mount does not receive those updates. An
application may also need to reload a changed file.

The `configmap-demo` Pod is a standalone Pod, not a Deployment, so a
Deployment rolling restart is not applicable to it. A Deployment does not
automatically restart its Pods when a referenced ConfigMap changes, but
`kubectl rollout restart deployment <deployment-name>` can trigger a rolling
restart. For this standalone Pod, I can recreate it to start a new container
with the updated value.

## 5. Verify the update and recreate the Pod

To check the ConfigMap and the existing Pod, I can run:

```sh
kubectl get configmap app-config -o jsonpath='{.data.APP_ENV}{"\n"}'
kubectl get pod configmap-demo
kubectl exec configmap-demo -- printenv APP_ENV
```

The ConfigMap was reported as `production`. Earlier checks returned an empty
value and then `development`, so the available summary does not establish a
clear before-recreation comparison. The container should still report
`development` if it has not restarted since the update. The Pod uses
`sleep 3600` and the default restart policy, so its container can restart
after an hour and receive the new value. The restart count helps identify
this case; `production` after a restart would not demonstrate an automatic
change to a running container.

I deleted and recreated the standalone Pod, waited for readiness, and checked
the new container using the exercise commands:

```sh
kubectl delete pod configmap-demo
kubectl apply -f configmap-demo.yaml
kubectl wait --for=condition=Ready pod/configmap-demo --timeout=60s
kubectl exec configmap-demo -- printenv APP_ENV
```

The reported final result was a Ready Pod with `APP_ENV=production`. The
shared summary does not include the full command output for these steps.
These commands use the manifest on my control-plane machine. From the
repository root, I use `manifests/configmap-demo.yaml` as the apply argument.
Deleting a Pod temporarily interrupts it; before repeating these commands I
should verify the active Kubernetes context and target resource.

## What I learned

- ConfigMaps keep non-sensitive configuration outside the container image.
- `envFrom.configMapRef` makes ConfigMap keys available as container
  environment variables.
- Updating a ConfigMap does not refresh environment variables in an
  already-running container.
- The initial `printenv` checks returned `development`, `debug`, and the
  configured welcome message.
- The recreated Pod was reported Ready with `APP_ENV=production`.

## Up next

Next, I practiced mounting ConfigMap data as a file in the
[Day 11 lesson](day-11-configmap-volume-mounts.md).
