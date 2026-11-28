# Lesson 06 — Storage and Stateful Apps

> When your container restarts, everything it wrote vanishes. Here's how to fix that.

## Why does this exist?

Containers are designed to be disposable — that's their superpower. But it's also a problem. When a container restarts, its entire filesystem is wiped clean. For a web server serving static pages, that's fine. For a database? That's a catastrophe — all your data vanishes. Persistent storage exists to give containers a place to write data that survives restarts, rescheduling, and even node failures.

## How it works

Think of it this way: a container's filesystem is like a whiteboard in a meeting room. You can scribble notes all over it, but the moment the meeting ends (the container restarts), someone wipes it clean. That's fine for stateless apps, but terrible for a database. In Kubernetes, **persistent storage** solves this. It gives your app a place to keep data that survives container restarts, pod rescheduling, and even node failures.

A **PersistentVolume (PV)** is like a USB drive plugged into the cluster. It exists independently of any single pod or container. Even if every pod gets deleted, the PV still holds your data.

But how does a pod actually get one of these USB drives? It files a request. A **PersistentVolumeClaim (PVC)** is that request — think of it as a sticky note that says "I need a 10GB USB drive, preferably SSD." Kubernetes reads the sticky note and matches it with an available PV.

**In plain English:** PV = the actual storage. PVC = "hey, I need some storage please."

A **StorageClass** is the catalog of available USB drive types. Some clusters offer fast SSDs, cheap spinning disks, or cloud-networked storage. When a PVC asks for storage from a particular StorageClass, Kubernetes can automatically provision a matching PV. This is called **dynamic provisioning**.

For stateful apps like databases, you usually want each replica to have its own dedicated storage. A **StatefulSet** handles this — it gives each pod its own PVC, like every employee getting their own labeled desk drawer. If the office moves (pods get rescheduled), each person still gets back their own drawer with their own stuff inside.

**In plain English:** StatefulSet + PVC = each replica gets its own private, persistent storage that follows it around.

**Heads up:** Persistent storage is NOT a backup. It's like having a filing cabinet — great for keeping things, but if the building floods, you still lose everything. Always back up important data separately.

![PVC, PV, provisioner, and mounted storage interaction](../images/06-storage.svg)

## Hands-on lab

Most `kind` clusters don't come with a full storage provisioner out of the box, so this lab is observational. That's perfectly fine — understanding the concepts matters more than clicking buttons right now.

1. **Check what StorageClasses are available on your cluster.**

   ```bash
   kubectl get storageclass
   ```

   **You should see:** Either a list of StorageClasses (like `standard` or `local-path`) or nothing at all. An empty result is completely normal on a fresh kind cluster. It just means no provisioner is installed yet.

2. **See if any PersistentVolumes exist.**

   ```bash
   kubectl get persistentvolumes
   ```

   **You should see:** Probably nothing. PVs only exist if someone (or a provisioner) has created them. That's expected.

3. **Check for PersistentVolumeClaims across all namespaces.**

   ```bash
   kubectl get persistentvolumeclaims --all-namespaces
   ```

   **Notice:** If there are no PVCs, it means no app has requested persistent storage yet. If you do see one stuck in `Pending`, it means a PVC was created but no matching PV or provisioner is available to fulfill it.

4. **Explore what a PVC spec looks like.**

   ```bash
   kubectl explain persistentvolumeclaim.spec
   ```

   **Notice:** Look at the fields — `accessModes` (who can read/write), `resources` (how much storage), and `storageClassName` (which catalog entry to use). These are the building blocks of your "sticky note request."

## Test yourself

1. What Kubernetes object does an app use to request storage?
2. Why is a StatefulSet better than a Deployment for a database?
3. If a PVC is stuck in `Pending`, what might be wrong?
4. Is persistent storage the same as a backup? Why or why not?

<details>
<summary>See answers</summary>

1. A **PersistentVolumeClaim (PVC)**. The app describes what it needs, and Kubernetes finds or creates a matching PersistentVolume.
2. A StatefulSet gives each replica its own PVC with a stable identity. A Deployment shares storage or creates random pod names, which makes it hard for a database to know which data belongs to which replica.
3. There may be no matching PersistentVolume available, or no StorageClass/provisioner is installed to dynamically create one.
4. No. Persistent storage survives pod restarts, but it doesn't protect against disk failure, accidental deletion, or cluster-wide disasters. You still need a separate backup strategy.

</details>

## What's next

Now that you know how to give apps persistent memory, the next lesson covers how Kubernetes decides where to run your pods and how many of them you need.
