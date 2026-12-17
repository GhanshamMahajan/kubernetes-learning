# Day 11: ConfigMap volume mounts

On Day 10, I used a ConfigMap to provide environment variables. Today I
mounted ConfigMap data as a file, changed the ConfigMap, and read the updated
file from the Pod.

> **About these notes:** The output and screenshots are from my learning
> cluster. The time it takes for a mounted ConfigMap to update can vary.

## 1. Create a ConfigMap containing a file

I initially created `app-file-config.yaml` with:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-file-config
  namespace: default
data:
  application.properties: |
    APP_ENV=development
    LOG_LEVEL=debug
    APP_NAME=Kubernetes-Learning
```

The YAML `|` preserves the multiline text as the value of the
`application.properties` key. When mounted, that key becomes a file.

I applied and inspected the ConfigMap:

```sh
kubectl apply -f app-file-config.yaml
kubectl describe configmap app-file-config
```

Kubernetes reported `configmap/app-file-config created`, and the description
showed the three lines above.

![Creating the ConfigMap](images/day-11-01-configmap-created.png)

## 2. Mount the ConfigMap in a Pod

I created `configmap-volume-demo.yaml` using the exercise configuration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-volume-demo
  namespace: default
spec:
  containers:
    - name: busybox
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts:
        - name: config-volume
          mountPath: /etc/app-config
          readOnly: true
  volumes:
    - name: config-volume
      configMap:
        name: app-file-config
```

The `volumes` section references the ConfigMap. The matching `volumeMounts`
entry makes its contents available at `/etc/app-config` inside the container.
The mount is read-only from the container.

I applied the manifest and waited for the Pod:

```sh
kubectl apply -f configmap-volume-demo.yaml
kubectl wait --for=condition=Ready pod/configmap-volume-demo --timeout=60s
kubectl get pods
```

The Pod was created and the readiness check reported `condition met`. The
Pod listing showed it as `1/1 Running`.

![Inspecting the ConfigMap and creating the Pod](images/day-11-02-configmap-and-pod.png)

## 3. Read the mounted configuration

I listed the mount and read the file:

```sh
kubectl exec configmap-volume-demo -- ls -l /etc/app-config
kubectl exec configmap-volume-demo -- cat /etc/app-config/application.properties
```

The directory listing showed `application.properties` as a symbolic link to
`..data/application.properties`. The file contained:

```text
APP_ENV=development
LOG_LEVEL=debug
APP_NAME=Kubernetes-Learning
```

![Reading the mounted file and applying the update](images/day-11-03-mounted-file-and-update.png)

## 4. Update the ConfigMap

I changed `APP_ENV=development` to `APP_ENV=production` in
`app-file-config.yaml`, then applied it:

```sh
kubectl apply -f app-file-config.yaml
```

The apply reported `configmap/app-file-config configured`. I read the file
again:

```sh
kubectl exec configmap-volume-demo -- cat /etc/app-config/application.properties
```

The first check still returned `APP_ENV=development`. A later check returned:

```text
APP_ENV=production
LOG_LEVEL=debug
APP_NAME=Kubernetes-Learning
```

![The mounted file initially shows the old value, then the new value](images/day-11-04-file-update.png)

This shows that the mounted file eventually reflected the update. No Pod
deletion or restart command is shown between the checks; the screenshots do
not independently establish the Pod's restart count during that interval.
The exact propagation time was not recorded.

## Environment variables and mounted files

| How a Pod consumes a ConfigMap | Effect of updating the ConfigMap |
| --- | --- |
| Environment variables via `envFrom` | A running container retains its existing values; a new container start is needed. |
| ConfigMap volume | Mounted files are updated eventually, but the application must reread or reload them. |
| ConfigMap mounted using `subPath` | The mounted file does not receive automatic updates. |

An immutable ConfigMap cannot be updated in place. A ConfigMap volume update
is also not a guarantee that an application has picked up the new contents.

## Repeat the exercise

The saved manifests are
[manifests/app-file-config.yaml](../manifests/app-file-config.yaml) and
[manifests/configmap-volume-demo.yaml](../manifests/configmap-volume-demo.yaml).
The saved ConfigMap contains the final `production` value. To repeat the
before-and-after exercise, first set it to `development`, apply the
ConfigMap and Pod, and read the file. Then change it to `production`, reapply
the ConfigMap, and check the file again until the update appears.

From the repository root, the apply commands use these paths:

```sh
kubectl apply -f manifests/app-file-config.yaml
kubectl apply -f manifests/configmap-volume-demo.yaml
```

Before applying resources, I should verify the active Kubernetes context and
confirm which resources will be changed. The `sleep 3600` container can
restart after an hour under the default Pod restart policy, so I should also
check the Pod's restart count when interpreting a long-running experiment.

## What I learned

- ConfigMap keys can be projected as files in a Pod.
- A mounted ConfigMap file can update eventually without recreating the Pod.
- A running application must reread or reload the file to use changed data.
- Environment variables and `subPath` mounts do not receive automatic updates.

## Up next

Next, I’ll learn about Kubernetes Secrets.
