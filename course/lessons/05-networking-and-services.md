# 05 | Networking and Services

**Goal:** Reach replaceable Pods through a stable Service.

## Notes

- A **Service** selects Pods by label and provides a stable address and DNS
  name. `port` is the Service port; `targetPort` is the container port.
- **ClusterIP** is internal. **NodePort** exposes a node port.
  **LoadBalancer** needs support from the cluster environment.
- **Ingress/Gateway** routes HTTP traffic only when a matching controller is
  installed. kind does not provide a cloud load balancer by default.

![Service routing, stable DNS name, and Pod backends](../images/05-networking.svg)

## Try it

```bash
kubectl apply -f manifests/service.yaml
kubectl get service,endpointslices -n k8s-lab
kubectl port-forward service/web 8080:80 -n k8s-lab
```

In another terminal, run `curl http://localhost:8080`. Stop forwarding with
Ctrl+C. Port-forward is a learning tunnel, not a production ingress.

**Check:** Why not connect to a Pod IP directly? **Pods are replaceable; the
Service address stays stable.**
