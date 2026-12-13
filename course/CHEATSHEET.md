# kubectl Cheatsheet

Every command used in this course, organized by what you're trying to do.

## Cluster setup

| Command | What it does |
| --- | --- |
| `kind create cluster --name beginner-lab` | Create a local cluster |
| `kind create cluster --name beginner-lab --config kind-config.yaml` | Create a multi-node cluster |
| `kind delete cluster --name beginner-lab` | Delete the cluster |
| `kubectl config current-context` | Show which cluster you're talking to |
| `kubectl cluster-info` | Show control plane address |
| `kubectl get nodes` | List nodes and their status |

## Creating and managing resources

| Command | What it does |
| --- | --- |
| `kubectl apply -f <file.yaml>` | Create or update a resource from YAML |
| `kubectl delete -f <file.yaml>` | Delete a resource defined in YAML |
| `kubectl delete pod <name> -n k8s-lab` | Delete a specific pod |
| `kubectl run <name> --image=<image>` | Create a one-off pod |

## Inspecting resources

| Command | What it does |
| --- | --- |
| `kubectl get pods -n k8s-lab` | List pods |
| `kubectl get pods -n k8s-lab -o wide` | List pods with node and IP info |
| `kubectl get all -n k8s-lab` | List all resource types |
| `kubectl get service,endpointslices -n k8s-lab` | List services and their backends |
| `kubectl get storageclass` | List available storage types |
| `kubectl get pv` | List persistent volumes |
| `kubectl get pvc -n k8s-lab` | List persistent volume claims |
| `kubectl describe pod <name> -n k8s-lab` | Full details, events, and status |
| `kubectl describe nodes \| grep -A 5 "Allocated resources"` | See node resource usage |
| `kubectl explain <resource>` | Show the YAML fields a resource accepts |

## Debugging

| Command | What it does |
| --- | --- |
| `kubectl logs <pod> -n k8s-lab` | Show container stdout/stderr |
| `kubectl logs <pod> -n k8s-lab --previous` | Show logs from the last crashed container |
| `kubectl exec <pod> -n k8s-lab -- <command>` | Run a command inside a container |
| `kubectl get events -n k8s-lab --sort-by=.lastTimestamp` | Show recent cluster events |
| `kubectl describe pod <name> -n k8s-lab \| tail -10` | Quick look at recent events for a pod |

## Deployments and rollouts

| Command | What it does |
| --- | --- |
| `kubectl rollout status deployment/web -n k8s-lab` | Watch a rollout in progress |
| `kubectl rollout restart deployment/web -n k8s-lab` | Restart all pods gracefully |
| `kubectl set image deployment/web web=nginx:1.27-alpine -n k8s-lab` | Update the container image |
| `kubectl rollout undo deployment/web -n k8s-lab` | Roll back to previous version |
| `kubectl rollout history deployment/web -n k8s-lab` | Show revision history |
| `kubectl describe deployment/web -n k8s-lab \| grep Image` | Check which image is running |

## Networking

| Command | What it does |
| --- | --- |
| `kubectl port-forward service/web 8080:80 -n k8s-lab` | Tunnel from localhost to a service |
| `kubectl run tmp-curl --image=curlimages/curl --rm -i --restart=Never -n k8s-lab -- curl -s http://web.k8s-lab.svc.cluster.local` | Test in-cluster DNS |

## Security and access

| Command | What it does |
| --- | --- |
| `kubectl auth can-i list pods -n k8s-lab` | Check if you can do something |
| `kubectl auth can-i delete pods -n k8s-lab --as=random-user` | Check permissions as another user |
| `kubectl create role <name> --verb=get,list --resource=pods -n k8s-lab` | Create a role |
| `kubectl create rolebinding <name> --role=<role> --user=<user> -n k8s-lab` | Bind a role to a user |

## Shortcuts

| Short | Full | Example |
| --- | --- | --- |
| `po` | pods | `kubectl get po` |
| `deploy` | deployments | `kubectl get deploy` |
| `svc` | services | `kubectl get svc` |
| `ns` | namespaces | `kubectl get ns` |
| `no` | nodes | `kubectl get no` |
| `pv` | persistentvolumes | `kubectl get pv` |
| `pvc` | persistentvolumeclaims | `kubectl get pvc` |
| `cm` | configmaps | `kubectl get cm` |
| `sa` | serviceaccounts | `kubectl get sa` |

## Useful flags

| Flag | What it does |
| --- | --- |
| `-n k8s-lab` | Target a specific namespace |
| `-o wide` | Show extra columns (node, IP) |
| `-o yaml` | Output full YAML |
| `-w` or `--watch` | Stream updates live |
| `-l app=web` | Filter by label |
| `--dry-run=client -o yaml` | Preview/generate YAML without touching cluster |
| `--sort-by=.metadata.creationTimestamp` | Sort output by field |
