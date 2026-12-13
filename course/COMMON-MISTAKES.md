# Common Mistakes

The gotchas that trip up every Kubernetes beginner. Each one comes from a lesson — linked so you can review the full context.

## YAML and config

**Tabs instead of spaces in YAML** ([Lesson 02](lessons/02-kubectl-yaml-and-state.md))
YAML only accepts spaces. A single tab causes a parse error that points to the wrong line. Use 2-space indentation and an editor that shows whitespace.

**Updating a ConfigMap but seeing old values** ([Lesson 04](lessons/04-configuration-and-health.md))
If the ConfigMap is mounted with `subPath`, the file won't auto-update. You need to restart the pod: `kubectl rollout restart deployment/<name>`.

**Thinking base64 means encrypted** ([Lesson 04](lessons/04-configuration-and-health.md))
Kubernetes Secrets are base64-encoded, not encrypted. Anyone with access can decode them with `echo <value> | base64 -d`. Never commit real credentials to a repo. Use a secrets manager in production.

## Networking

**LoadBalancer stuck in Pending on kind** ([Lesson 05](lessons/05-networking-and-services.md))
kind has no cloud provider, so `type: LoadBalancer` won't get an external IP. Use `kubectl port-forward` for local testing instead.

**Service has no endpoints** ([Lesson 05](lessons/05-networking-and-services.md))
If `kubectl get endpointslices` shows nothing, the Service's label selector doesn't match any running pods. Check that the labels in the Service's `selector` match the labels in your Pod/Deployment template.

## Storage

**Thinking persistent storage is a backup** ([Lesson 06](lessons/06-storage-and-stateful-apps.md))
A PersistentVolume survives pod restarts — but not disk failure, accidental deletion, or cluster disasters. Always back up data separately.

**PVC stuck in Pending** ([Lesson 06](lessons/06-storage-and-stateful-apps.md))
Either no matching PV exists / `storageClassName` doesn't match `kubectl get storageclass`, OR the StorageClass uses `WaitForFirstConsumer` (like `kind`'s `standard` class) and is waiting for a Pod to mount the PVC before binding.

## Scheduling and resources

**Not setting resource requests** ([Lesson 07](lessons/07-scheduling-and-scaling.md))
Without requests, the scheduler assumes your pod needs zero resources and places it on any node — even overloaded ones. Always set at least `resources.requests`.

**Memory over limit vs CPU over limit** ([Lesson 07](lessons/07-scheduling-and-scaling.md))
Memory over limit = killed (OOMKilled). CPU over limit = throttled (slowed but alive). The difference matters when debugging restarts vs slowness.

**Expecting HPA to add nodes** ([Lesson 07](lessons/07-scheduling-and-scaling.md))
The Horizontal Pod Autoscaler scales pod count, not node count. If you need more machines, that's the Cluster Autoscaler (a separate component, not covered in this course).

## Probes and health

**Liveness probe killing slow-starting apps** ([Lesson 04](lessons/04-configuration-and-health.md))
If your app takes 60 seconds to boot and the liveness probe starts checking at 10 seconds, Kubernetes kills the container before it's ready — causing an endless restart loop. Use a startup probe to give slow apps breathing room.

**Confusing readiness and liveness** ([Lesson 04](lessons/04-configuration-and-health.md))
Readiness failure = pod gets pulled from traffic (but keeps running). Liveness failure = pod gets restarted. Don't set them to the same endpoint if one should stay up while the other shouldn't.

## Rollouts

**Thinking rollout undo reverts everything** ([Lesson 10](lessons/10-releases-and-extensions.md))
`kubectl rollout undo` only reverts the Kubernetes Deployment spec. It does NOT undo database migrations, API contract changes, or anything outside the cluster. Plan those rollbacks separately.

## Security

**Running everything as cluster-admin** ([Lesson 08](lessons/08-security-and-access.md))
It works in dev, then someone deletes a production namespace by accident. Use `kubectl auth can-i` to verify what your service accounts can actually do, and create scoped roles with least privilege.
