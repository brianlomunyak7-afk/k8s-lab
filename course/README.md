# Course Guide

Welcome to the course. Each lesson is designed to be short, practical, and jargon-free. Each lesson starts by explaining the problem the concept solves ("Why does this exist?"), then shows how it works using real-world analogies, a hands-on lab, and test-yourself questions. You'll read a plain-language explanation, study a local SVG diagram, run a hands-on lab, and test yourself — all in about 15 minutes per lesson (~3 hours total for the full course).

If you see a broken-image icon, open the matching `.svg` in `images/`. In VS
Code, **Markdown: Open Preview** (Ctrl+Shift+V) shows the lesson images.

For visuals focused on what common commands do and which cluster components
they talk to, browse the [command image gallery](images/commands/README.md).
The lesson-specific diagrams remain in the main [`images/` folder](images/).

## Before you begin

Install the tools with the [step-by-step guide](INSTALL.md), then create the
cluster using the root [README](../README.md). Run lesson commands from the
project directory. All practice resources use the `k8s-lab` namespace.

## Learning path

| Lesson | Topic | What you'll learn |
| --- | --- | --- |
| 00 | [Kubernetes and kind](lessons/00-what-is-kubernetes-and-kind.md) | What Kubernetes is, why it exists, and how to create a local cluster with kind |
| 01 | [Cluster architecture](lessons/01-how-a-cluster-works.md) | The control plane, worker nodes, and how Kubernetes constantly reconciles desired vs. actual state |
| 02 | [kubectl and YAML](lessons/02-kubectl-yaml-and-state.md) | How to talk to your cluster using kubectl and write resources in YAML |
| 03 | [Pods and workloads](lessons/03-pods-and-workloads.md) | Pods as the smallest deployable unit, plus Deployments and other workload controllers |
| 04 | [Configuration and health](lessons/04-configuration-and-health.md) | Injecting config with ConfigMaps and keeping apps healthy with probes |
| 05 | [Networking and Services](lessons/05-networking-and-services.md) | How Pods find each other and how Services route external traffic |
| 06 | [Storage](lessons/06-storage-and-stateful-apps.md) | Persistent volumes, claims, and running apps that need to remember data |
| 07 | [Scheduling and scaling](lessons/07-scheduling-and-scaling.md) | How Kubernetes decides where to place Pods and how to scale them up |
| 08 | [Security and access](lessons/08-security-and-access.md) | Identity, RBAC, and keeping your cluster locked down |
| 09 | [Troubleshooting](lessons/09-observability-and-troubleshooting.md) | The detective flow: status, events, and logs to diagnose any Pod problem |
| 10 | [Releases and extensions](lessons/10-releases-and-extensions.md) | Rolling updates, rollbacks, Helm, Kustomize, and extending Kubernetes |

## Study for a certification

After the lessons, choose the goal that fits you:

- **KCNA:** cloud-native and Kubernetes foundations
- **CKAD:** deploying and operating applications
- **CKA:** administering clusters
- **KCSA / CKS:** Kubernetes security concepts / hands-on security

Use the [certification path](CERTIFICATIONS.md) to map lessons to exam
objectives. A short local lab is a foundation, not a substitute for the current
official curriculum and timed practice.
