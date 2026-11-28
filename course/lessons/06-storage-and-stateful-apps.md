# 06 | Storage and stateful apps

**Goal:** Understand how an app asks Kubernetes for persistent storage.

## Notes

- A container's writable layer is temporary. A **PersistentVolumeClaim (PVC)**
  asks for storage; Kubernetes binds it to a **PersistentVolume (PV)**.
- A **StorageClass** describes how storage can be provisioned. A **StatefulSet**
  can give each replica its own claim.
- Persistent storage is not a backup. Test restore procedures.
- Storage add-ons vary by kind version and cluster setup. Check for a
  StorageClass before creating a claim; without a matching PV or provisioner,
  a PVC stays `Pending`.

![PVC, PV, provisioner, and mounted storage interaction](../images/06-storage.svg)

## Try it

```bash
kubectl get storageclass
kubectl get persistentvolumes
kubectl get persistentvolumeclaims --all-namespaces
kubectl explain persistentvolumeclaim.spec
```

An empty result is normal on a fresh cluster. Do not create a PVC until a
StorageClass/provisioner is available.

**Check:** What requests storage? **PVC.** Is a StatefulSet a backup plan?
**No.**
