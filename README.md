# Kubernetes Lab: Beginner to Certification Prep

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.33-blue.svg)](https://kubernetes.io/)
[![Lessons](https://img.shields.io/badge/Lessons-11-orange.svg)](course/README.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**Learn Kubernetes by building. Understand clusters by doing.**

Whether you're a developer curious about containers or someone who keeps hearing "Kubernetes" and wants to finally understand it — you're in the right place.

This is a beginner-friendly, hands-on course for learning Kubernetes on your own computer. Every lesson includes plain-language explanations, real-world analogies, a local SVG diagram, a small lab you can run, and questions to test your understanding.

<p align="center">
  <img src="course/images/kubernetes-intro.gif" alt="Animated Kubernetes learning prompts with an API server connected to Pods" width="850">
</p>

## Who is this for?

- Developers or ops folks who've heard of Kubernetes but never used it
- Anyone who learns best by doing rather than reading docs
- People preparing for KCNA, CKAD, or CKA certification

**You need:** a laptop, basic terminal comfort, and about 3 hours.

## Start in three steps

> [!TIP]
> No cloud account needed. Everything runs locally on your machine — zero cost, zero risk.

1. **Install Docker, kubectl, and kind:** follow the
   [step-by-step install guide](course/INSTALL.md).

2. **Create your local cluster** from this project directory:

   ```bash
   kind create cluster --name beginner-lab
   kubectl get nodes
   kubectl apply -f manifests/namespace.yaml
   ```

3. **Start learning:** open the [course guide](course/README.md) and follow the
   lessons in order.

> [!TIP]
> Want the big picture first? Take the [visual online-store tour](course/ONLINE-STORE.md).

> [!NOTE]
> Want to see scheduling across multiple nodes? Use `kind create cluster --name beginner-lab --config kind-config.yaml` to create a 3-node cluster instead.

## Visual diagrams

Every lesson includes a dual-panel SVG — a real-world analogy on the left, the Kubernetes technical view on the right. They render natively in VS Code Markdown Preview and on GitHub.

![Kubernetes certification learning paths](course/images/certification-path.svg)

For diagrams showing what common `kind` and `kubectl` commands interact with,
visit the [visual command guide](course/images/commands/README.md).

## Quick references

- [Capstone break-fix lab](course/CAPSTONE.md) — end-to-end deploy, break, and recover challenge
- [kubectl cheatsheet](course/CHEATSHEET.md) — every command from the course in one page
- [Common mistakes](course/COMMON-MISTAKES.md) — the gotchas that trip up every beginner

## Certification direction

This course builds a solid foundation for the KCNA, CKAD, CKA, KCSA, and CKS certifications. It won't make you exam-ready by itself — you'll need the official objectives and timed practice — but it gives you the mental models that make exam study click. See the [certification study path](course/CERTIFICATIONS.md).

## Clean up

```bash
kubectl delete namespace k8s-lab
kind delete cluster --name beginner-lab
```

## Contributing

Found a typo? Have a better analogy? PRs are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

The `manifests/` directory contains the practice resources (`Namespace`, `Pod`, `Deployment`, `Service`, `ConfigMap`, `Secret`, `Job`, `PVC`, and `RBAC`). Each lesson tells you which manifests to apply and when.
