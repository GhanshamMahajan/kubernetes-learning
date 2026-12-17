# Day 6: Finding a Service with Kubernetes DNS

So far, I have accessed Nginx using a Service IP and node addresses. Today I
tested another approach: using the Service's name from inside a Pod.

> **About these notes:** The commands and screenshots record what I saw at
> the time. Names, IPs, and cluster DNS configuration may differ in another
> environment.

## Why use a Service name?

Kubernetes DNS lets workloads find Services by name. A normal ClusterIP
Service has a DNS record pointing to its ClusterIP, so a client does not need
to track individual Pod addresses. The Service then routes traffic to an
eligible backend Pod.

For my `nginx-service`, the name shown by DNS was:

```text
nginx-service.default.svc.cluster.local
```

| Part | Meaning |
| --- | --- |
| `nginx-service` | Service name. |
| `default` | Namespace containing the Service. |
| `svc` | Service DNS subdomain. |
| `cluster.local` | Cluster domain in this environment. |

`cluster.local` is common, but a cluster can use a different domain. The short
name `nginx-service` works from my test Pod in the same namespace because its
DNS search configuration expands the name.

## 1. Create a test Pod

I created a temporary BusyBox Pod with networking tools:

```sh
kubectl run dns-test \
  --image=busybox:1.36 \
  --restart=Never \
  --command -- sleep 3600
```

The command returned `pod/dns-test created`. The container runs `sleep` to
stay available for testing for up to an hour.

![Creating the BusyBox DNS test Pod](images/day-06-01-create-test-pod.png)

I checked that the Pod was running:

```sh
kubectl get pods
```

The output showed `dns-test` and three Nginx Pods `Running` and `1/1` ready.

![The DNS test Pod and Nginx Pods are running](images/day-06-02-pod-status.png)

## 2. Resolve the short Service name

I ran `nslookup` inside the test Pod:

```sh
kubectl exec dns-test -- nslookup nginx-service
```

The output showed:

```text
Server:   10.96.0.10
Name:     nginx-service.default.svc.cluster.local
Address:  10.110.124.177
```

![Resolving the short Service name](images/day-06-03-short-name-lookup.png)

The server address is the DNS server used by the Pod. The returned address
is the Service address reported by DNS, not the address of an individual
Nginx Pod.

**A change from Day 4:** I recreated my Kubernetes environment after the
earlier lessons. The earlier Service screenshot showed `10.96.118.178`,
whereas this lookup returned `10.110.124.177`. A Service's ClusterIP is
normally stable for the lifetime of that Service, but a recreated Service
can receive a different IP. I should check the current Service rather than
rely on an address from an old screenshot.

## 3. Request Nginx using the short name

I then ran:

```sh
kubectl exec dns-test -- wget -qO- http://nginx-service
```

The response contained **Welcome to nginx!**. The test Pod could resolve the
Service name and reach an Nginx backend through it.

![Fetching the Nginx welcome page using the short Service name](images/day-06-04-short-name-http.png)

## 4. Try the full Service name

I repeated the lookup using the full name:

```sh
kubectl exec dns-test -- nslookup nginx-service.default.svc.cluster.local
```

It also returned `10.110.124.177`.

![Resolving the full Service name](images/day-06-05-fqdn-lookup.png)

Then I requested the application by that name:

```sh
kubectl exec dns-test -- wget -qO- http://nginx-service.default.svc.cluster.local
```

The response again contained the Nginx welcome page.

![Fetching the Nginx welcome page using the full Service name](images/day-06-06-fqdn-http.png)

Both names worked from this test Pod. These requests show successful
connectivity to an Nginx backend; they do not prove which backend answered or
that all replicas were tested.

## 5. Delete and recreate the test Pod

I deleted the temporary Pod:

```sh
kubectl delete pod dns-test
```

Kubernetes confirmed its deletion from the `default` namespace. This command
does not delete the Nginx Deployment or Services.

![Deleting the DNS test Pod](images/day-06-07-delete-test-pod.png)

I then created `dns-test` again and checked the Pods:

```sh
kubectl run dns-test --image=busybox:1.36 --restart=Never --command -- sleep 3600
kubectl get pods -o wide
```

The new test Pod was `Running` and `1/1` ready on `node01`, with Pod IP
`192.168.1.222`.

![Recreating the test Pod and checking its node and IP](images/day-06-08-recreate-test-pod.png)

## 6. Repeat the lookup and HTTP test

I repeated the short-name lookup:

```sh
kubectl exec dns-test -- nslookup nginx-service
```

This time the output included an `NXDOMAIN` result for
`nginx-service.cluster.local`, followed by a successful answer for
`nginx-service.default.svc.cluster.local` at `10.110.124.177`.

![A lookup showing an NXDOMAIN result and a successful Service name resolution](images/day-06-09-search-domain-lookup.png)

An `NXDOMAIN` answer means the particular queried name was not found. Here it
does not mean that the Service name failed altogether: the output also shows
the Service's full name resolving successfully. Short-name lookups can involve
multiple candidate names based on DNS search settings. If a lookup is unclear,
the full Service name is useful to check separately.

I repeated the HTTP request:

```sh
kubectl exec dns-test -- wget -qO- http://nginx-service
```

The Nginx welcome page appeared again.

![Repeating the HTTP request using the short Service name](images/day-06-10-repeat-http-test.png)

## 7. Check the full name and Pod DNS settings again

I repeated the full-name lookup:

```sh
kubectl exec dns-test -- nslookup nginx-service.default.svc.cluster.local
```

The DNS server was `10.96.0.10`, and the Service name resolved to
`10.110.124.177`.

![Repeating the full Service name lookup](images/day-06-11-repeat-full-name-lookup.png)

I inspected the test Pod's resolver configuration:

```sh
kubectl exec dns-test -- cat /etc/resolv.conf
```

The output was:

```text
search default.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

![The test Pod's DNS resolver configuration](images/day-06-12-pod-resolver-config.png)

- `nameserver` identifies the DNS server the Pod uses.
- `search` lists suffixes that can be tried with a short name. For example,
  `nginx-service` can be expanded to
  `nginx-service.default.svc.cluster.local` for this Pod in `default`.
- `ndots:5` influences whether many resolvers try search suffixes before an
  unqualified lookup: names with fewer than five dots may be searched first.
  Exact behavior depends on the resolver or tool.

The earlier `NXDOMAIN` concerned the candidate
`nginx-service.cluster.local`; the subsequent successful answer was for
`nginx-service.default.svc.cluster.local`. An error for one candidate is not
proof that the Service itself is unavailable. The shared lookup did not
show an exit code, so I should not infer one from the successful answer.

Finally, I tested HTTP with the full name:

```sh
kubectl exec dns-test -- wget -qO- http://nginx-service.default.svc.cluster.local
```

It returned the Nginx welcome page again.

![Repeating the HTTP request using the full Service name](images/day-06-13-repeat-full-name-http.png)

## Checking Service endpoints and troubleshooting DNS

These are useful diagnostic commands to run when needed; the outputs below
were not captured in this follow-up. Check the active context and namespace
first. `dns-test` must exist and be running for the `kubectl exec` commands.

1. **Check the Service and its current ClusterIP:**

   ```sh
   kubectl get svc nginx-service -n default -o wide
   kubectl describe svc nginx-service -n default
   ```

   Check its selector, ports, and displayed endpoints. If the Service is
   missing or in another namespace, correct the name or namespace used in the
   lookup.

2. **Inspect backend addresses and readiness:**

   ```sh
   kubectl get endpointslices -n default -l kubernetes.io/service-name=nginx-service -o wide
   kubectl describe endpointslices -n default -l kubernetes.io/service-name=nginx-service
   kubectl get pods -n default -l app=nginx-deployment -o wide
   ```

   Compare the Service selector with Pod labels and check the EndpointSlice
   addresses, ports, and readiness conditions. Empty or unready endpoints can
   prevent the Service from reaching the application even when DNS resolves.

3. **Check DNS and compare a full-name lookup with an HTTP request:**

   ```sh
   kubectl get pods -n kube-system -l k8s-app=kube-dns
   kubectl exec -n default dns-test -- cat /etc/resolv.conf
   kubectl exec -n default dns-test -- nslookup nginx-service.default.svc.cluster.local
   kubectl exec -n default dns-test -- wget -qO- http://nginx-service.default.svc.cluster.local
   ```

   Check that the DNS Pods are healthy and that the Pod has the expected
   nameserver and search domains. A successful lookup but failed HTTP request
   points to investigating the Service ports, endpoints, application, or
   network path; DNS success alone does not establish connectivity.

## What I learned

- Kubernetes DNS lets a Pod find a Service by name instead of an IP.
- My test Pod resolved both `nginx-service` and
  `nginx-service.default.svc.cluster.local`.
- Both HTTP requests returned the Nginx welcome page from inside the Pod.
- A failed DNS candidate in the output does not negate a separate successful
  answer for the Service name.
- My Pod's search domains and `ndots` setting help explain the different
  names tried during a short-name lookup.
- After recreating the environment, I should check the Service's current IP
  instead of reusing the historical one.

## Optional cleanup

The screenshots show that I recreated `dns-test` after deleting it. Its
`sleep 3600` command eventually exits; if the Pod still exists and I no longer
need it, I can remove it with:

```sh
kubectl delete pod dns-test
```

This removes only the test Pod. I should check my active context and
namespace before deleting resources.

## Up next

Next, I’ll create Kubernetes resources using YAML files. I’ll explore
`LoadBalancer` Services in a later lesson.
