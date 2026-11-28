# 08 | Security and access

**Goal:** Understand how Kubernetes checks access and limits workload
permissions.

## Notes

- **Authentication** identifies the caller; **authorization** checks whether
  the caller may perform an action.
- **RBAC** uses Roles and bindings to grant API permissions. Give users and
  ServiceAccounts only what they need.
- Namespaces organize resources but are not a complete security boundary.
- **NetworkPolicy** restricts Pod traffic only when the network plugin
  supports it. Protect Secrets with access controls; base64 is not encryption.

![API identity checks and least-privilege workload access](../images/08-security-and-access.svg)

## Try it

Check what your current identity can do; these commands do not change access:

```bash
kubectl auth can-i get pods -n k8s-lab
kubectl auth can-i create deployments -n k8s-lab
kubectl explain role
kubectl explain rolebinding
```

**Check:** Does a Secret automatically encrypt its values? **No.** Should an
app usually have `cluster-admin`? **No; grant minimum required permissions.**
