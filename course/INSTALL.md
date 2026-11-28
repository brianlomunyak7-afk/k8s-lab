# Install the lab tools

You need three tools:

- **Docker** runs the local Kubernetes nodes.
- **kubectl** sends commands to Kubernetes.
- **kind** creates a Kubernetes cluster using Docker.

Choose the instructions for your computer. The Linux commands below are for
Ubuntu. For other Linux distributions, use the linked official instructions.

## Ubuntu Linux

### 1. Install Docker Engine

Add Docker's official package source and install the engine:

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

Allow your account to use Docker without `sudo`, then check it:

```bash
sudo usermod -aG docker "$USER"
newgrp docker
docker run --rm hello-world
```

The `docker` group grants root-equivalent access to your computer. Only add
trusted users to it. If Docker reports a permission error, sign out and back
in, then retry `docker run --rm hello-world`.

### 2. Install kubectl

For an x86-64 computer:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl
kubectl version --client
```

For ARM64, replace `/amd64/` in the download URL with `/arm64/`.

### 3. Install kind

For x86-64:

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64
```

For ARM64, use `kind-linux-arm64` in the URL instead. Then install and check it:

```bash
chmod +x ./kind
sudo install ./kind /usr/local/bin/kind
kind version
```

Check the [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/)
for the latest release and instructions for other Linux distributions.
`kubectl` must be within one minor version of the cluster; see the Kubernetes
[version-skew policy](https://kubernetes.io/releases/version-skew-policy/)
if you pin either version.

## macOS

1. Install and start [Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/).
2. Install [Homebrew](https://brew.sh/) if you do not already have it, then run:

   ```bash
   brew install kubectl kind
   ```

3. Check all three tools:

   ```bash
   docker version
   kubectl version --client
   kind version
   ```

## Windows

The simplest route is to run the lab inside Ubuntu on WSL 2:

1. Open PowerShell as Administrator and run `wsl --install -d Ubuntu`.
2. Restart if Windows asks, then open the Ubuntu app and create its Linux user.
3. Install [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/).
   In Docker Desktop settings, enable the WSL 2 engine and integration for Ubuntu.
4. Open the Ubuntu terminal. Follow the Ubuntu steps above for `kubectl` and
   `kind`. Docker Desktop provides the Docker engine to WSL; do not install a
   second Docker daemon inside WSL.
5. Check `docker version`, `kubectl version --client`, and `kind version` in
   that Ubuntu terminal.

## Create and verify the practice cluster

From the project directory, after all three tools are installed:

```bash
kind create cluster --name beginner-lab
kubectl config current-context
kubectl get nodes
kubectl apply -f manifests/namespace.yaml
```

The context should be `kind-beginner-lab`, and the node should show `Ready`.
You are now ready for [Lesson 00](lessons/00-what-is-kubernetes-and-kind.md).

### If something does not work

- **Docker is not running:** start Docker Desktop, or run `sudo systemctl start docker` on Ubuntu.
- **Permission denied by Docker:** sign out and back in after adding your user to the `docker` group.
- **Wrong Kubernetes context:** run `kubectl config get-contexts`, then
  `kubectl config use-context kind-beginner-lab`.
- **Installation differs on your OS:** use the official
  [Docker](https://docs.docker.com/engine/install/),
  [kubectl](https://kubernetes.io/docs/tasks/tools/), and
  [kind](https://kind.sigs.k8s.io/docs/user/quick-start/) guides.
