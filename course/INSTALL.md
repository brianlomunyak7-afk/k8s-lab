# Install the lab tools

You need three things on your machine — that's it:

- **Docker** — runs the containers that become your cluster nodes.
- **kubectl** — the command-line remote control for Kubernetes.
- **kind** — creates a real Kubernetes cluster inside Docker containers on your laptop.

### Tested with

| Tool | Version |
| --- | --- |
| Kubernetes (via kind) | v1.33 |
| kind | v0.33.0 |
| kubectl | v1.33.x |
| Docker Engine / Desktop | 24+ |

Pick the tab for your OS. The Linux commands are for Ubuntu; other distros can follow the official links at the bottom.

## Ubuntu Linux

### 1. Install Docker Engine

Add Docker's official package source and install it:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add Docker's official Ubuntu package source.
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

Let your user account run Docker without `sudo`, then test it:

```bash
sudo usermod -aG docker "$USER"
newgrp docker
docker run --rm hello-world
```

**Heads up:** The `docker` group grants root-equivalent access. Only add people you trust. If Docker complains about permissions, sign out and back in, then retry `docker run --rm hello-world`.

### 2. Install kubectl

For x86-64:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl
kubectl version --client
```

ARM64? Replace `/amd64/` with `/arm64/` in the download URL.

### 3. Install kind

For x86-64:

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64
```

ARM64? Use `kind-linux-arm64` in the URL instead. Then install it:

```bash
chmod +x ./kind
sudo install ./kind /usr/local/bin/kind
kind version
```

Check the [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/) for the latest release. `kubectl` must be within one minor version of the cluster — see the [version-skew policy](https://kubernetes.io/releases/version-skew-policy/) if you pin versions.

## macOS

1. Install and start [Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/).
2. Install [Homebrew](https://brew.sh/) if you don't have it, then:

   ```bash
   brew install kubectl kind
   ```

3. Verify all three:

   ```bash
   docker version
   kubectl version --client
   kind version
   ```

## Windows

The simplest route is Ubuntu on WSL 2:

1. Open PowerShell as Administrator: `wsl --install -d Ubuntu`.
2. Restart if Windows asks, then open the Ubuntu app and create your Linux user.
3. Install [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/). In settings, enable the WSL 2 engine and integration for Ubuntu.
4. Open the Ubuntu terminal. Follow the **Ubuntu steps above** for `kubectl` and `kind`. Docker Desktop provides the engine — don't install a second Docker daemon inside WSL.
5. Verify: `docker version`, `kubectl version --client`, `kind version`.

## Minimum requirements

- **Docker:** 4 GB RAM allocated (Docker Desktop default is usually enough).
- **Disk:** ~2 GB free for the kind node image and cluster state.
- **CPU:** Any modern x86-64 or ARM64 processor.

## Create and verify your cluster

From the project directory, once all three tools are installed:

```bash
kind create cluster --name beginner-lab
kubectl config current-context
kubectl get nodes
kubectl apply -f manifests/namespace.yaml
```

The context should say `kind-beginner-lab`, and the node should show `Ready`. You're set for [Lesson 00](lessons/00-what-is-kubernetes-and-kind.md).

**Want multiple nodes?** Use the included kind config to see scheduling across nodes (useful for Lesson 07):

```bash
kind create cluster --name beginner-lab --config kind-config.yaml
```

## Quick checklist

After setup, all five should pass:

```bash
docker version          # Docker is running
kubectl version --client # kubectl is installed
kind version            # kind is installed
kubectl get nodes       # Node shows Ready
kubectl get ns k8s-lab  # Namespace exists
```

## Troubleshooting

- **Docker is not running:** Start Docker Desktop, or `sudo systemctl start docker` on Ubuntu.
- **Permission denied by Docker:** Sign out and back in after adding yourself to the `docker` group.
- **Wrong Kubernetes context:** `kubectl config get-contexts`, then `kubectl config use-context kind-beginner-lab`.
- **Node stuck in NotReady:** Give it 30 seconds — kind nodes need time to pull images. If still stuck, `kind delete cluster --name beginner-lab` and recreate.
- **Different OS or version?** Use the official guides: [Docker](https://docs.docker.com/engine/install/), [kubectl](https://kubernetes.io/docs/tasks/tools/), [kind](https://kind.sigs.k8s.io/docs/user/quick-start/).
