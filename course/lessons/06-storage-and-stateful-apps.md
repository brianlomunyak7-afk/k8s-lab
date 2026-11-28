# Lesson 06 — Storage and Stateful Apps

> When your container restarts, everything it wrote vanishes. Here's how to fix that.

## Why does this exist?

Containers are disposable — when one restarts, its filesystem is wiped clean. Fine for a web server, catastrophic for a database. Persistent storage gives containers a place to write data that survives restarts and rescheduling.

## How it works

A **PersistentVolume (PV)** is like a USB drive plugged into the cluster — it holds data independently of any pod. A **PersistentVolumeClaim (PVC)** is a sticky note request: "I need a 10GB drive, preferably SSD." Kubernetes matches the request with an available PV.

A **StorageClass** is the catalog of available drive types (fast SSD, cheap HDD, cloud networked). When a PVC names a StorageClass, Kubernetes can auto-create a matching PV — that's **dynamic provisioning**.

A **StatefulSet** gives each pod its own PVC. Imagine 3 Postgres replicas — pod postgres-0 needs its own data, postgres-1 needs its own. If postgres-1 crashes and returns, it reconnects to THE SAME storage, not a random new one. That's what StatefulSet guarantees.

> [!WARNING]
> Persistent storage is NOT a backup. If the building floods, the filing cabinet drowns too. Back up separately.

![PVC, PV, provisioner, and mounted storage interaction](../images/06-storage.svg)

## Hands-on lab

1. Check available StorageClasses:

```bash
kubectl get storageclass
```

2. Check for existing PVs and PVCs:

```bash
kubectl get persistentvolumes
kubectl get persistentvolumeclaims --all-namespaces
```

**You should see:** Probably nothing — that's normal on a fresh cluster.

3. Create a test PVC and watch it fail:

```bash
kubectl apply -n k8s-lab -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-claim
  namespace: k8s-lab
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
EOF
```

4. Check why it's stuck:

```bash
kubectl get pvc -n k8s-lab
kubectl describe pvc test-claim -n k8s-lab
```

**You should see:** `Pending` — no provisioner to create the storage. The sticky note has no filing cabinet.

5. Clean up:

```bash
kubectl delete pvc test-claim -n k8s-lab
```

## Test yourself

1. What Kubernetes object does an app use to request storage?
2. Why is a StatefulSet better than a Deployment for a database?
3. If a PVC is stuck in `Pending`, what might be wrong?
4. Is persistent storage the same as a backup?

<details>
<summary>See answers</summary>

1. A PersistentVolumeClaim (PVC). It describes what's needed; Kubernetes finds or creates a matching PV.
2. StatefulSet gives each replica its own PVC with a stable identity. Deployments use random names, so a database can't track which data belongs to which replica.
3. No matching PV exists, or no provisioner/StorageClass can dynamically create one.
4. No. It survives restarts but not disk failure, accidental deletion, or cluster disasters. Backup separately.

</details>

## What's next

Your apps have persistent memory. Next: how Kubernetes decides where to run pods and how many you need.
