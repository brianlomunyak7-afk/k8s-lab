# Lesson 08 — Security and Access

> Just because you can talk to the cluster doesn't mean you should be allowed to do everything in it.

## Why does this exist?

By default, anyone with cluster access can do anything — read secrets, delete deployments, wreck production. Security in Kubernetes enforces boundaries: who can do what (RBAC), which pods can talk to which (NetworkPolicy), and making sure every identity has only the minimum access it needs.

## How it works

### Authentication & RBAC

Every API request passes two checks. **Authentication** verifies identity — certificates, tokens, or ServiceAccounts answer "who are you?" **Authorization** checks permissions — "are you allowed to do this?" Fail either one, and the request is rejected.

**RBAC** manages authorization. A **Role** lists permissions (like "read pods") scoped to one namespace. A **ClusterRole** works across all namespaces. A **RoleBinding** connects a Role to a user or ServiceAccount; a **ClusterRoleBinding** does the same for ClusterRoles.

### Boundaries: Namespaces & NetworkPolicy

**Namespaces** are organizational walls — a developer might get full access to `dev` but read-only on `production`. But namespaces alone don't block network traffic. **NetworkPolicy** acts as firewall rules between pods — without any, all pods can talk to all other pods. Requires a compatible network plugin (Calico, Cilium).

### Secrets & Least Privilege

**Secrets** store passwords, API keys, and certificates. They're base64-encoded, which is NOT encryption — anyone who can read the Secret can decode it in one command. For real encryption, use sealed-secrets or HashiCorp Vault. Always follow **least privilege**: start with zero permissions, add only what's required.

![API identity checks and least-privilege workload access](../images/08-security-and-access.svg)

## Hands-on lab

1. **Check your permissions:**
   ```bash
   kubectl auth can-i get pods -n k8s-lab
   kubectl auth can-i create deployments -n k8s-lab
   ```
   Both return `yes` — you're cluster admin in kind.

2. **Explore Role and RoleBinding structure:**
   ```bash
   kubectl explain role
   kubectl explain rolebinding
   ```
   A Role has `rules` (apiGroups, resources, verbs). A RoleBinding has `roleRef` and `subjects`.

3. **List ServiceAccounts:**
   ```bash
   kubectl get serviceaccounts -n k8s-lab
   ```

4. **See a Forbidden error — impersonate the default ServiceAccount:**
   ```bash
   kubectl auth can-i delete deployments -n k8s-lab --as=system:serviceaccount:k8s-lab:default
   ```
   Returns `no` — least privilege in action.

## Test yourself

1. What's the difference between authentication and authorization?
2. What's the difference between a Role and a ClusterRole?
3. Does base64-encoding a Secret make it secure? Why or why not?
4. Your app only needs to read ConfigMaps. Should you give it `cluster-admin`? Why not?

<details>
<summary>See answers</summary>

1. **Authentication** verifies identity ("who are you?"). **Authorization** checks permissions ("what can you do?"). Authentication happens first.
2. A **Role** is scoped to one namespace. A **ClusterRole** works across all namespaces and covers cluster-wide resources.
3. No. base64 is encoding, not encryption. Anyone with access to the Secret can decode it trivially.
4. No. `cluster-admin` can do everything everywhere — wildly excessive. Create a Role granting only `get` and `list` on ConfigMaps.

</details>

## What's next

Security fundamentals down. Next, learn how to observe and debug what's happening inside your cluster.
