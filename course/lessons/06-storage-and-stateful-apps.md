# Lesson 06 — Storage and Stateful Apps

> Container filesystems are like whiteboards — wiped clean the moment a Pod restarts. For data that must survive, you need Persistent Volumes.

## Why does this exist?

By default, anything a container writes to its local filesystem disappears when the container crashes or the Pod is replaced. Databases, file uploads, and queues need storage that outlives individual Pods.

## How it works

### Volumes, PVs, PVCs, and StorageClasses

- **PersistentVolume (PV):** An actual piece of storage in the cluster (a cloud disk, NFS share, or local host directory).
- **PersistentVolumeClaim (PVC):** A request for storage by a user or Pod (*"I need 1Gi of ReadWriteOnce storage"*).
- **StorageClass:** A template that defines *what kinds* of storage exist (e.g., `standard`, `fast-ssd`) and enables **dynamic provisioning** — automatically creating a PV when a PVC is created.

### StatefulSets

Unlike Deployments (where Pods are identical and share nothing), a **StatefulSet** gives each Pod:
- A stable, predictable name (`db-0`, `db-1`, `db-2`)
- Ordered startup and shutdown
- Its own dedicated PVC (`volumeClaimTemplates`)

![Storage and stateful apps: office supplies analogy and Kubernetes PVs/PVCs](../images/06-storage.svg)

> [!WARNING]
> **Critical rule:** **Persistent ≠ backed up.** A PersistentVolume protects your data from *Pod restarts*, not from accidental `DELETE` statements, disk corruption, or `kubectl delete pvc`. Always run regular backups!

## Hands-on lab

1. **Inspect the default StorageClass in your `kind` cluster.**
   ```bash
   kubectl get storageclass
   ```
   `kind` includes `standard` (`rancher.io/local-path`), which uses `WaitForFirstConsumer` binding — meaning the PV is provisioned as soon as a Pod actually claims and mounts it.

2. **Apply `manifests/pvc.yaml` (creates `demo-pvc` and a `storage-demo` Pod).**
   ```bash
   kubectl apply -f manifests/pvc.yaml
   kubectl get pvc,pv,pod storage-demo -n k8s-lab
   ```
   Once `storage-demo` is `Running`, verify the log entry written to `/data/history.log`:
   ```bash
   kubectl exec storage-demo -n k8s-lab -- cat /data/history.log
   ```

3. **Prove persistence: delete ONLY the Pod, recreate it, and check the data!**
   ```bash
   kubectl delete pod storage-demo -n k8s-lab
   kubectl apply -f manifests/pvc.yaml
   kubectl wait --for=condition=Ready pod/storage-demo -n k8s-lab --timeout=60s
   kubectl exec storage-demo -n k8s-lab -- cat /data/history.log
   ```
   You'll see **both** timestamps — the original data survived Pod deletion because it lives on `demo-pvc`!

4. **Clean up the storage demo.**
   ```bash
   kubectl delete -f manifests/pvc.yaml
   ```

> [!NOTE]
> **Under the hood:** When a Pod mounts a PVC, the **attach/detach controller** and **kubelet** (via CSI — Container Storage Interface) mount the underlying volume into the node's filesystem and bind-mount it into the container.

## Test yourself

1. What happens to data written to a container's normal filesystem if the Pod restarts?
2. What is the difference between a PV and a PVC?
3. What does a `StorageClass` do?
4. Why does a database usually run as a `StatefulSet` instead of a `Deployment`?

<details>
<summary>See answers</summary>

1. It is lost permanently.
2. A **PV** is the actual storage resource; a **PVC** is the request/claim for that storage.
3. It defines storage tiers/provisioners and enables dynamic creation of PVs when PVCs are requested.
4. StatefulSets provide stable Pod identities (`pod-0`, `pod-1`), ordered scaling, and dedicated per-Pod persistent storage.

</details>

## What's next

You understand how Kubernetes persists data. Next, let's learn how the **Scheduler** places Pods on nodes and how **HPA** scales them automatically.
