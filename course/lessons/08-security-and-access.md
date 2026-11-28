# Lesson 08 — Security and Access

> Just because you can talk to the cluster doesn't mean you should be allowed to do everything in it.

## Why does this exist?

By default, if someone gets access to your cluster, they can do anything — read secrets, delete deployments, wreck production. And if one compromised pod can talk to every other pod in the cluster, a single vulnerability spreads everywhere. Security in Kubernetes exists to enforce boundaries: who can do what (RBAC), which pods can talk to which (NetworkPolicy), and making sure every identity has only the minimum access it needs. Without these controls, your cluster is an open house where anyone can walk into any room.

## How it works

Think of it this way: Kubernetes security works like an office building. First, you show your ID badge at the front door — that's **authentication** ("who are you?"). Then you swipe your keycard at specific doors — that's **authorization** ("what are you allowed to do?"). Just because you work in the building doesn't mean you can walk into every room.

In Kubernetes, every API request goes through this same two-step check before anything happens.

### Authentication and authorization

**Authentication** is showing your ID badge at the door. That badge might be a certificate, a token, or a ServiceAccount (we'll cover those in the lab below) — different forms of ID, same question: "are you who you claim to be?" If Kubernetes can't verify your identity, the request is rejected immediately — you don't even get through the door.

**Authorization** is swiping your keycard at a specific door. Even with a valid ID, you might not have permission to enter that room. Kubernetes checks whether your identity is allowed to do what you're asking — like "can this ServiceAccount create pods in the production namespace?" If not, you get a `Forbidden` error and the request is blocked.

### RBAC: the keycard system

**Role-Based Access Control (RBAC)** is how Kubernetes manages authorization. Think of it as the building's keycard system:

A **Role** defines which doors a keycard can open — it lists specific permissions like "read pods" or "create services." A Role is scoped to a single **namespace**, like a keycard that only works on one floor.

A **ClusterRole** is the master keycard — it works across all namespaces and can also cover cluster-wide resources like nodes.

A **RoleBinding** hands the keycard to a person. It connects a Role to a user or ServiceAccount. Similarly, a **ClusterRoleBinding** hands out the master keycard.

**In plain English:** Role = what you can do. RoleBinding = who gets to do it.

### Namespaces as boundaries

**Namespaces** are like departments in an office building. The `production` namespace is the executive floor. The `dev` namespace is the workshop. A developer's RoleBinding might give them full access to `dev` but read-only on `production` — they can look but not touch. Without a RoleBinding in a namespace, you can't access anything there.

**Heads up:** Namespaces provide organizational separation, but they're not an airtight security wall on their own. Network traffic can still flow between namespaces unless you add NetworkPolicies.

### NetworkPolicy

A **NetworkPolicy** acts as firewall rules between departments. You can write rules like "pods in the accounting namespace can talk to HR, but not directly to engineering." Without any NetworkPolicies, all pods can talk to all other pods — it's an open floor plan by default.

**Heads up:** NetworkPolicies only work if your cluster's network plugin supports them (like Calico or Cilium). Kind clusters with the default network plugin may not enforce them.

### Secrets: sealed envelopes, not locked safes

Kubernetes **Secrets** store sensitive data like passwords, API keys, and certificates. They're encoded in base64, which makes them look encrypted but absolutely isn't.

**Heads up:** base64 is NOT encryption. Anyone who can read the Secret can decode it in one command (`echo <value> | base64 -d`). Secrets are like sealed envelopes — they keep things out of plain sight, but anyone who picks one up can open it. For real encryption, look into tools like sealed-secrets or external vaults like HashiCorp Vault.

### The least privilege principle

Give every app the minimum access it needs. A cashier doesn't need the vault combination. If your web frontend only needs to read ConfigMaps, don't give it permission to delete Deployments. Start with zero permissions and add only what's required.

![API identity checks and least-privilege workload access](../images/08-security-and-access.svg)

## Hands-on lab

These commands check permissions without changing anything — safe to run on any cluster.

1. **Check if your current identity can read pods.**

   ```bash
   kubectl auth can-i get pods -n k8s-lab
   ```

   **You should see:** `yes` — since you're likely running as the cluster admin in your kind cluster. In a real production cluster, different users would see different answers.

2. **Check if you can create deployments.**

   ```bash
   kubectl auth can-i create deployments -n k8s-lab
   ```

   **You should see:** `yes` again, because cluster-admin can do everything. The important thing is that this command exists — in production, you'd use it to verify that a ServiceAccount has exactly the permissions it needs and nothing more.

3. **Explore what a Role looks like.**

   ```bash
   kubectl explain role
   ```

   **Notice:** A Role has `rules` — each rule specifies `apiGroups`, `resources`, and `verbs`. The verbs are actions like `get`, `list`, `create`, `update`, and `delete`. This is how you spell out exactly what a keycard opens.

4. **Explore what a RoleBinding looks like.**

   ```bash
   kubectl explain rolebinding
   ```

   **Notice:** A RoleBinding has two key parts: `roleRef` (which Role or ClusterRole it points to) and `subjects` (who gets the permissions — a User, Group, or ServiceAccount).

5. **See what ServiceAccounts exist in your namespace.**

   ```bash
   kubectl get serviceaccounts -n k8s-lab
   ```

   **Notice:** Every namespace has at least a `default` ServiceAccount. Pods that don't specify a ServiceAccount automatically use this one. In production, you'd create dedicated ServiceAccounts with specific permissions for each app.

6. **See what a Forbidden error looks like.** Try checking permissions as if you were the default ServiceAccount (which has almost no permissions):

   ```bash
   kubectl auth can-i delete deployments -n k8s-lab --as=system:serviceaccount:k8s-lab:default
   ```

   **You should see:** `no` — because the default ServiceAccount doesn't have permission to delete deployments. In a real scenario, your request would be rejected with a `Forbidden` error. This is least privilege in action — the default identity can't do anything destructive.

## Test yourself

1. What's the difference between authentication and authorization?
2. What's the difference between a Role and a ClusterRole?
3. Does base64-encoding a Secret make it secure? Why or why not?
4. Your app only needs to read ConfigMaps. Should you give it `cluster-admin`? Why not?

<details>
<summary>See answers</summary>

1. **Authentication** verifies identity ("who are you?"). **Authorization** checks permissions ("are you allowed to do this?"). Authentication happens first — if it fails, authorization is never reached.
2. A **Role** is scoped to a single namespace (one floor's keycard). A **ClusterRole** works across all namespaces and can cover cluster-wide resources (master keycard).
3. No. base64 is encoding, not encryption. Anyone who can access the Secret object can decode the value trivially. For real security, use external secret management tools.
4. No. `cluster-admin` can do everything in every namespace — that's wildly excessive for reading ConfigMaps. Follow the principle of least privilege: create a Role that grants only `get` and `list` on ConfigMaps, and bind it to the app's ServiceAccount.

</details>

## What's next

You've got the security fundamentals down. Next, you'll learn how to observe what's happening inside your cluster with logging, monitoring, and debugging tools.
