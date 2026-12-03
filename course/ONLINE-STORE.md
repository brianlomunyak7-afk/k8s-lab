# Kubernetes at a glance: an online store

Imagine a small online store. A shopper visits the storefront, Kubernetes keeps
its Pods running, and the team observes and updates it. This quick tour connects
that story to the course lessons.

![An illustrative online store journey through six Kubernetes concepts](images/online-store-journey.svg)

> [!NOTE]
> The store is a teaching example, not an application deployed by this
> repository. The runnable lab uses an NGINX `web` Deployment, Service, and
> ConfigMap. It does not include a real storefront, database, or payment system.

## Follow the request

```text
Shopper → Service → Deployment → Storefront Pods
```

- A **Service** is the stable address; it selects matching Pods by label.
- A **Deployment** describes how many copies should run; its ReplicaSet creates
  and replaces Pods.
- In a real store, the application might also talk to a database. This local
  lab does not deploy one.

## Follow the learning path

1. **Deploy:** A Deployment declares the desired Pod count. Kubernetes
   schedules Pods and replaces them if they fail.
   See [Pods and workloads](lessons/03-pods-and-workloads.md).
2. **Expose:** A Service gives the Pods a stable in-cluster address. For local
   testing, port-forward traffic from your computer.
   See [networking and Services](lessons/05-networking-and-services.md).
3. **Configure and check:** A ConfigMap keeps settings outside the image.
   Readiness probes keep unready Pods out of Service traffic.
   See [configuration and health](lessons/04-configuration-and-health.md).
4. **Scale and update:** Change the desired replica count or image, then watch
   the rollout. Kubernetes works toward the new state.
   See [scheduling and scaling](lessons/07-scheduling-and-scaling.md) and
   [releases](lessons/10-releases-and-extensions.md).
5. **Secure and store data:** Use least-privilege access and treat Secrets
   carefully. A real store may need persistent storage; a PVC needs a matching
   volume or provisioner to become usable.
   See [security and access](lessons/08-security-and-access.md) and
   [storage](lessons/06-storage-and-stateful-apps.md).
6. **Troubleshoot:** Check status, inspect events and details, then read
   container logs. Follow the evidence instead of guessing.
   See [troubleshooting](lessons/09-observability-and-troubleshooting.md).

## Run the matching local demo

After completing the root [setup](../README.md), run these from the project
directory. This deploys the NGINX teaching app, **not an online store**:

```bash
kubectl apply -f manifests/configmap.yaml
kubectl apply -f manifests/deployment.yaml
kubectl rollout status deployment/web -n k8s-lab
kubectl apply -f manifests/service.yaml
```

In one terminal, start a temporary local connection:

```bash
kubectl port-forward service/web 8080:80 -n k8s-lab
```

In another terminal, visit `http://localhost:8080` or run
`curl http://localhost:8080`. Stop port-forward with Ctrl+C. When you are done
with all course exercises, the root README has the cluster cleanup commands.

Continue with the [full course guide](README.md) or browse the
[command image gallery](images/commands/README.md).
