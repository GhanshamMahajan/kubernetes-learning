# Kubernetes Learning

Welcome! This is my learning journal for Kubernetes. I’m documenting what I
try, what I see in my cluster, and what I learn along the way. The goal is to
make these notes useful to me in the future and understandable to anyone
learning Kubernetes.

I’ll add each lesson as a separate page, with the commands, explanations,
results, screenshots, and any questions I want to revisit.

## Learning journal

| Lesson | Topic | Status |
| --- | --- | --- |
| [Day 1: Kubernetes architecture](docs/day-01-kubernetes-architecture.md) | Inspecting my cluster, nodes, namespaces, and system Pods | Complete |
| [Day 2: My first Pod](docs/day-02-first-pod.md) | Creating, inspecting, and testing an Nginx Pod | Complete |
| [Day 3: Pod lifecycle and self-healing](docs/day-03-pod-lifecycle-and-self-healing.md) | Comparing a standalone Pod with a Deployment-managed Pod | Complete |
| [Day 4: Exposing an application with a Service](docs/day-04-kubernetes-services.md) | Creating and testing a ClusterIP Service | Complete |
| [Day 5: Accessing an application with NodePort](docs/day-05-nodeport.md) | Exposing Nginx through both node addresses | Complete |
| [Day 6: Kubernetes Service DNS](docs/day-06-kubernetes-dns.md) | Resolving and accessing a Service by name from a Pod | Complete |
| [Day 7: Creating a Deployment with YAML](docs/day-07-deployment-yaml.md) | Creating and scaling an Nginx Deployment declaratively | Complete |
| [Day 8: Creating a Service with YAML](docs/day-08-service-yaml.md) | Creating and testing a ClusterIP Service declaratively | Complete |
| [Day 9: Troubleshooting a Kubernetes Service](docs/day-09-service-troubleshooting.md) | Diagnosing and fixing a Service selector mismatch | Complete |
| [Day 10: Kubernetes ConfigMaps](docs/day-10-configmaps.md) | Creating a ConfigMap and consuming values in a Pod | Complete |
| [Day 11: ConfigMap volume mounts](docs/day-11-configmap-volume-mounts.md) | Reading and updating ConfigMap-backed files | Complete |
| Upcoming | Kubernetes Secrets | Up next |
| Upcoming | LoadBalancer Services | Planned |

## How each lesson is organized

Each lesson aims to include:

- **What I’m learning** — the concept in plain language.
- **Commands I ran** — so the steps are easy to repeat.
- **What my cluster showed** — with screenshots where helpful.
- **What the output means** — including details that are specific to my setup.
- **Practice and reflection** — small next steps and questions to revisit.

## My current setup

I’m learning on a Kubernetes cluster with one control-plane node and one worker
node. I recreated the environment after the earlier lessons, so their IP
addresses are historical. See the [Day 6 lesson](docs/day-06-kubernetes-dns.md)
for the latest DNS exercise and check the cluster before reusing an address.

## Repository layout

```text
.
├── README.md
├── docs/          # Lessons and screenshots
└── manifests/     # Kubernetes YAML used in exercises
```

As the journal grows, I may add folders for exercises or small projects.

## Learning approach

I’m taking this one concept at a time: understand it, try it in my cluster,
look carefully at the output, and write down what I learned before moving on.
Commands that change cluster resources will be clearly identified, and I’ll
check my Kubernetes context before using them.

## Helpful references

- [Kubernetes documentation](https://kubernetes.io/docs/home/)
- [Kubernetes concepts](https://kubernetes.io/docs/concepts/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Kubernetes tutorials](https://kubernetes.io/docs/tutorials/)
