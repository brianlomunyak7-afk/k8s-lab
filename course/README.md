# Course Guide

Welcome to the course. Each lesson is designed to be short, practical, and jargon-free. Each lesson starts by explaining the problem the concept solves ("Why does this exist?"), then shows how it works using real-world analogies, a hands-on lab, and test-yourself questions. You'll read a plain-language explanation, study a local SVG diagram, run a hands-on lab, and test yourself — all in about 15 minutes per lesson (~3 hours total for the full course).

If you see a broken-image icon, open the matching `.svg` in `images/`. In VS
Code, **Markdown: Open Preview** (Ctrl+Shift+V) shows the lesson images.

For visuals focused on what common commands do and which cluster components
they talk to, browse the [command image gallery](images/commands/README.md).
The lesson-specific diagrams remain in the main [`images/` folder](images/).

For a quick, connected example before starting the lessons, follow the
[visual online-store tour](ONLINE-STORE.md). It distinguishes the conceptual
store from the NGINX app used by the runnable labs.

## Before you begin

Install the tools with the [step-by-step guide](INSTALL.md), then create the
cluster using the root [README](../README.md). Run lesson commands from the
project directory. All practice resources use the `k8s-lab` namespace.

## Learning path

Track your progress — fork this repo and check off lessons as you go:

- [ ] **00** [Kubernetes and kind](lessons/00-what-is-kubernetes-and-kind.md) — What Kubernetes is, why it exists, and how to create a local cluster
- [ ] **01** [Cluster architecture](lessons/01-how-a-cluster-works.md) — Control plane, worker nodes, and the reconciliation loop
- [ ] **02** [kubectl and YAML](lessons/02-kubectl-yaml-and-state.md) — Talking to your cluster and writing resources in YAML
- [ ] **03** [Pods and workloads](lessons/03-pods-and-workloads.md) — Pods, Deployments, and workload controllers
- [ ] **04** [Configuration and health](lessons/04-configuration-and-health.md) — ConfigMaps, Secrets, and health probes
- [ ] **05** [Networking and Services](lessons/05-networking-and-services.md) — How Pods find each other and Services route traffic
- [ ] **06** [Storage](lessons/06-storage-and-stateful-apps.md) — Persistent volumes, claims, and stateful apps
- [ ] **07** [Scheduling and scaling](lessons/07-scheduling-and-scaling.md) — Pod placement, resource requests, and autoscaling
- [ ] **08** [Security and access](lessons/08-security-and-access.md) — Identity, RBAC, and locking things down
- [ ] **09** [Troubleshooting](lessons/09-observability-and-troubleshooting.md) — Status, events, and logs to diagnose any problem
- [ ] **10** [Releases and extensions](lessons/10-releases-and-extensions.md) — Rolling updates, rollbacks, Helm, and CRDs
- [ ] **Capstone** [Ship, break, and recover lab](CAPSTONE.md) — End-to-end incident diagnosis &amp; recovery challenge

## Quick references

- [kubectl cheatsheet](CHEATSHEET.md) — every command from the course in one page
- [Common mistakes](COMMON-MISTAKES.md) — the gotchas that trip up every beginner

## Study for a certification

After the lessons, choose the goal that fits you:

- **KCNA:** cloud-native and Kubernetes foundations
- **CKAD:** deploying and operating applications
- **CKA:** administering clusters
- **KCSA / CKS:** Kubernetes security concepts / hands-on security

Use the [certification path](CERTIFICATIONS.md) to map lessons to exam
objectives. A short local lab is a foundation, not a substitute for the current
official curriculum and timed practice.
