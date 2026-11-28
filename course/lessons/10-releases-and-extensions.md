# 10 | Releases and extensions

**Goal:** Update and roll back an app, then recognize the wider Kubernetes
ecosystem.

## Notes

- A **Deployment rollout** replaces Pods gradually. Check it with `rollout
  status`; `rollout undo` returns to an earlier revision.
- Rollback does not restore database data.
- **Kustomize** composes manifests; **Helm** packages apps; **GitOps** keeps
  cluster state aligned with version control.
- **CRDs** add API resource types. Controllers watch them and reconcile the
  associated resources.

![Deployment rollout and Kubernetes extension flow](../images/10-releases-and-extensions.svg)

## Try it

```bash
kubectl set image deployment/web web=nginx:stable-alpine -n k8s-lab
kubectl rollout status deployment/web -n k8s-lab
kubectl rollout undo deployment/web -n k8s-lab
kubectl rollout status deployment/web -n k8s-lab
```

**Check:** Does `rollout undo` undo a database migration? **No.**

## Next

Use the [certification paths](../CERTIFICATIONS.md) to choose KCNA, CKAD,
CKA, KCSA, or CKS study. Check the current exam objectives before booking.
