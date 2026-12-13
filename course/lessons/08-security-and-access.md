# Lesson 08 — Security and Access Control

> Authentication asks "Who are you?" Authorization asks "What are you allowed to do?" Always grant the minimum access needed.

## Why does this exist?

If every developer, CI pipeline, and Pod had full admin (`cluster-admin`) access, a single compromised container or accidental `kubectl delete` could wipe out the entire cluster.

## How it works

### Authentication vs. Authorization

- **Authentication (AuthN):** Verifies identity (certificates, tokens, OIDC) for human **Users** and in-cluster **ServiceAccounts** (used by Pods).
- **Authorization (AuthZ):** Checks whether that identity is allowed to perform an action (`get`, `list`, `create`, `delete`) on a resource (`pods`, `secrets`).

### RBAC (Role-Based Access Control)

- **Role:** Defines permissions *within a single Namespace* (e.g., "can `get`, `list`, and `watch` Pods in `k8s-lab`").
- **RoleBinding:** Attaches a `Role` to a User or ServiceAccount in that Namespace.
- **ClusterRole / ClusterRoleBinding:** Same idea, but applies *cluster-wide* (across all namespaces, or for cluster-scoped resources like `nodes`).

![Security and access control: building security analogy and Kubernetes RBAC](../images/08-security-and-access.svg)

> [!NOTE]
> **Under the hood:** Every Pod runs with a **ServiceAccount** (defaulting to `default` in its namespace). Kubernetes mounts a short-lived, projected JWT token into `/var/run/secrets/kubernetes.io/serviceaccount/token` so the Pod can authenticate to the API server if needed.

## Hands-on lab

1. **Test your own permissions and the `default` ServiceAccount's permissions.**
   ```bash
   kubectl auth can-i create pods -n k8s-lab
   kubectl auth can-i list pods -n k8s-lab --as=system:serviceaccount:k8s-lab:default
   ```
   Notice the `default` ServiceAccount gets `no` — by default, Pods have zero permissions to inspect cluster resources!

2. **Apply `manifests/rbac.yaml` to create a least-privilege `pod-reader` ServiceAccount, Role, and RoleBinding.**
   ```bash
   kubectl apply -f manifests/rbac.yaml
   kubectl get serviceaccount,role,rolebinding -n k8s-lab
   ```

3. **Verify least privilege with `kubectl auth can-i`.**
   ```bash
   kubectl auth can-i list pods -n k8s-lab --as=system:serviceaccount:k8s-lab:pod-reader
   kubectl auth can-i delete pods -n k8s-lab --as=system:serviceaccount:k8s-lab:pod-reader
   kubectl auth can-i get secrets -n k8s-lab --as=system:serviceaccount:k8s-lab:pod-reader
   ```
   `list pods` returns **`yes`**, while `delete pods` and `get secrets` return **`no`**!

> [!TIP]
> **Pro tip:** Always follow the **principle of least privilege**: create a dedicated `ServiceAccount` for each app, bind only the exact `Role` verbs/resources it needs, and set `automountServiceAccountToken: false` on Pods that don't talk to the Kubernetes API.

## Test yourself

1. What is the difference between authentication and authorization?
2. When should you use a `Role` vs. a `ClusterRole`?
3. What is a `ServiceAccount` used for?
4. How can you quickly check if a user or ServiceAccount has permission to perform an action?

<details>
<summary>See answers</summary>

1. Authentication verifies *who* you are; authorization checks *what* you are allowed to do.
2. Use a `Role` for permissions scoped to a single Namespace; use a `ClusterRole` for cluster-wide or non-namespaced resources (like Nodes).
3. To give Pods (applications running inside the cluster) an identity when talking to the Kubernetes API.
4. `kubectl auth can-i <verb> <resource> [--as=...]`.

</details>

## What's next

You know how to secure your cluster. Next, let's learn how to **troubleshoot** like a detective when things go wrong.
