# Docker Desktop with Kubernetes - একটি Home Lab / Self-hosted DevOps Infrastructure তৈরি করা

Senior Software Engineer থেকে DevOps/Platform Engineering এবং Tech Lead-level system design শেখার জন্য একটি practical project. বাস্তব Industry-তে যেভাবে Developer → GitHub → CI/CD → Kubernetes → Application Deployment pipeline কাজ করে, সেটার কাছাকাছি একটি environment তৈরি করা।
<br />
`পরিষ্কার লক্ষ্য : Windows-কে একটি 24/7 হোম সার্ভার বানিয়ে, Mac থেকে সেটি পরিচালনা করা, এবং GitHub Actions-এর মাধ্যমে CI/CD পাইপলাইন তৈরি করে Kubernetes-এ ডিপ্লয় করা`

#### কেন Docker Desktop Kubernetes দিয়ে শুরু?

Docker Desktop-এর Kubernetes হলো single-node cluster, যেটি kubeadm ভিত্তিক কিন্তু Docker Desktop নিজেই ম্যানেজ করে। এটি দ্রুত শুরু করার জন্য আদর্শ, কারণ আলাদা Linux VM বা kubeadm init-এর ঝামেলা নেই। শেখার প্রথম ধাপে এটি ব্যবহার করলে Kubernetes API, kubectl, Pod, Deployment ইত্যাদির সাথে পরিচিত হওয়া যায়।

### Kubernetes Home-Lab Architecture Overview

```
Mac (Dev Machine)
  │  GitHub Push
  ▼
GitHub Repository
  │  Webhook
  ▼
GitHub Actions (Self-Hosted Runner)
  │  runs-on: self-hosted (WSL2 Ubuntu)
  ▼
Windows Host (24/7 Server)
  ├── Tailscale/SSH  ← Mac থেকে remote access
  ├── Docker Desktop
  │     └── Kubernetes Cluster (Docker Desktop-এর kubeadm-based)
  |           ├── Ingress controller (browser access)
  │           ├── Application Pods
  │           └── Helm Releases
  └── WSL2 Ubuntu
        ├── GitHub Self-Hosted Runner
        ├── Docker (image build)
        ├── Kubernetes Cluster (Docker Desktop-এর kubeadm-based)
        └── kubectl + helm
```

#### MacBook — Developer Machine

Code লিখবে, GitHub-এ push করবে, Kubernetes manage করবে এবং deployed application access করবে।

- VS Code / IDE
- Git
- Docker CLI
- kubectl
- k9s
- Helm
- SSH client
- GitHub repository

Mac → `GitHub / SSH / Tailscale VPN` → Windows

#### Windows PC — Home Server (Windows 11)

CI/CD execute করবে, Kubernetes cluster host করবে এবং application containers চালাবে।

- Docker Desktop
  - Kubernetes (Local Cluster)
  - Docker Engine

- WSL2 — Ubuntu
  - GitHub Self-hosted Runner
  - Docker CLI
  - kubectl
  - Helm
  - Linux tools

`GitHub Actions → Runner → Helm → Kubernetes`

পুরো flow: Mac থেকে push → GitHub Actions trigger হয় → Windows/WSL এর runner কোড checkout, test, Docker image build করে → registry তে push → helm upgrade --install → cluster এ rolling update → browser এ app দেখা যায়।

মূল নির্ভরতা: Docker Desktop Kubernetes → WSL2 Integration → Self-Hosted Runner → CI/CD Workflow → Helm Deploy → Application Access. প্রতিটি ধাপ আগেরটির উপর নির্ভরশীল, তাই ক্রম ভাঙা যাবে না।

### Tools and Technology কী কাজে ব্যবহার করবে?

| টুল                       | কাজ                                                    | কেন দরকার                                                           | কিসের উপর নির্ভর করে  |
| ------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------- | --------------------- |
| Docker/Docker Desktop     | Container image build/run                              | K8s container চালায়, CI এ image বানাতে হয়                         | WSL2 backend          |
| Kubernetes                | Container orchestrator                                 | Scaling, self-healing, rolling deploy                               | Container runtime     |
| kubectl                   | K8s এর CLI                                             | Cluster নিয়ন্ত্রণ                                                  | kubeconfig            |
| k9s                       | Kubernetes Terminal UI                                 | দ্রুত cluster দেখা                                                  | kubectl/kubeconfig    |
| Helm                      | K8s package manager                                    | YAML template, version, rollback                                    | kubectl access        |
| Ingress controller        | HTTP/HTTPS application routing (domain/path → service) | Browser থেকে access                                                 | Cluster               |
| Container Registry (GHCR) | Image জমা রাখা                                         | Cluster কে image pull করতে হয়                                      | GitHub account        |
| Self-hosted runner        | CI/CD executor                                         | তোমার নিজের PC তে job চলে                                           | Docker, kubectl, helm |
| Tailscale                 | Remote private network access / Private VPN            | Mac থেকে Windows এ নিরাপদ access, public IP বা port forward লাগে না | Tailscale account     |
| SSH                       | Remote shell                                           | Server access                                                       | OpenSSH server        |

### Implementation roadmap (Recommended order)

| Phase | কী implement করবে                         | কোথায় করবে                  |
| ----- | ----------------------------------------- | --------------------------- |
| 01    | Docker Desktop Kubernetes enable          | Windows                     |
| 02    | Mac থেকে Windows & WSL SSH Remote access  | Mac → Windows, WSL          |
| 03    | Mac থেকে Kubectl/K9s দিয়ে Cluster access | Windows + Mac               |
| 04    | GitHub Self-hosted Runner                 | WSL2 Ubuntu                 |
| 05    | GitHub Actions CI pipeline                | GitHub + Runner             |
| 06    | Project Dockerize & Image registry        | Docker + GitHub             |
| 07    | Kubernetes deployment with HELM Chart     | Mac / WSL2                  |
| 08    | CI/CD pipeline with Self-hosted Runner    | GitHub + Runner             |
| 09    | Ingress + application networking + access | Kubernetes + Remote browser |

## Phase 01: Docker Desktop Kubernetes enable করা

Docker Desktop-এর Kubernetes হলো সবচেয়ে সহজ উপায়। kubectl, Helm, Kubernetes এর বেসিক শেখার জন্য দ্রুত একটা cluster পাওয়া যায়।

### Step1: Docker Desktop configuration

- Docker Desktop Settings → General → “Choose Virtual Machine Manager (VMM)” -> select WSL2
- Settings → Resources → WSL Integration -> আপনার Ubuntu ডিস্ট্রো (যেটি runner-এর জন্য ব্যবহার করবেন) চালু করুন। এটি না করলে WSL2 থেকে docker কমান্ড কাজ করবে না, এবং পরবর্তীতে kubectl-ও Docker Desktop-এর cluster-এ connect করতে পারবে না।
  - Enable integration with my default WSL distro: Enabled
  - Ubuntu: Enabled

### Step2: Kubernetes enable

- Docker Desktop → Settings → Kubernetes → Enable Kubernetes.
- Provisioning method হিসেবে kubeadm বেছে নাও (single node, সহজ)। kind দিলে multi-node করা যায়।
- OR বর্তমান Docker Desktop UI-তে সাধারণত:
  - Kubernetes view open করো।
  - Create cluster select করো।
  - Cluster provisioning method হিসেবে Kubeadm select করো।
  - Cluster create করো।
  - Status Running হওয়া পর্যন্ত অপেক্ষা করো।
- Apply & Restart দিন

লক্ষ্য রাখো: WSL থেকে kubectl চালাতে হলে Docker Desktop এ WSL integration চালু থাকতে হবে (তুমি আগেই করেছো)। WSL2-এর Ubuntu থেকে সরাসরি kubectl চালালে connection refused আসতে পারে। কারণ WSL2-তে Docker Desktop-এর kubeconfig ডিফল্টভাবে থাকে না। সমাধান: Windows-এর kubeconfig কপি করে WSL2-তে আনুন

Ubuntu WSL terminal-এ:

```
mkdir -p ~/.kube
cp /mnt/c/Users/<username>/.kube/config ~/.kube/config
chmod 600 ~/.kube/config
```

Docker latest WSL version recommend করে, WSL version check and update করো

```
wsl --version
wsl --update
```

### Step3: Kubernetes verify

```
kubectl version
kubectl cluster-info
kubectl config get-contexts
kubectl config use-context docker-desktop
kubectl config current-context
kubectl get nodes
kubectl get nodes -o wide
kubectl get pods -A
kubectl get namespaces
```

### Step4: Test application deploy

- Kubernetes basic workfolw
  ```
  kubectl create deployment hello-nginx \
  --image=nginx:latest
  ```
  ```
  kubectl get deployments
  kubectl get pods
  ```
- Create Service
  ```
  kubectl expose deployment hello-nginx \
  --port=80 --type=NodePort
  ```
- Check
  ```
  kubectl get services/svc
  kubectl describe service hello-nginx
  ```
- Forward
  ```
  kubectl port-forward service/hello-nginx 8080:80
  ```
- Browse `http://localhost:8080`
- Cleanup
  ```
  kubectl delete service hello-nginx
  kubectl delete deployment hello-nginx
  ```

## Phase 02: Mac থেকে Windows and Ubuntu WSL OpenSSH access

### SSH Key তৈরি

Mac Terminal:

```bash
ssh-keygen -t ed25519 -a 100 -C "mac-to-wsl" -f ~/.ssh/id_ed25519_wsl
cat ~/.ssh/id_ed25519_wsl.pub   # এটা সার্ভারে লাগবে
```

`id_ed25519_wsl.pub` এটা Public Key। প্রয়োজন অনুযায়ী Windows অথবা WSL-এর authorized_keys-এ বসাবে। Private key কখনো Windows, WSL, GitHub বা অন্য কারও সঙ্গে share করবে না।
মনে রাখবে:

```
id_ed25519_wsl       = Private key (Mac-এ থাকবে)
id_ed25519_wsl.pub   = Public key (server-এ যাবে)
```

### Option 1: Windows OpenSSH Server দিয়ে Windows, তারপর WSL access

`Client → Windows sshd (পোর্ট 22) → wsl কমান্ড`
এখানে Windows OpenSSH Server connection গ্রহণ করবে। এরপর Windows shell থেকে WSL চালাবে।

বিস্তারিত: [Windows OpenSSH Access](windows-openssh-access.md)

### Option 2: Windows OpenSSH ছাড়াই সরাসরি WSL OpenSSH দিয়ে Access

`Client → Windows IP:2222 → WSL sshd`
এখানে Windows OpenSSH Server থাকবে না। Mac সরাসরি Ubuntu WSL-এর SSH Server-এ connect করবে।

বিস্তারিত: [WSL OpenSSH Access](wsl-openssh-access.md)

### Option 3: (Recommended) Tailscale দিয়ে Ubuntu WSL-কে Remote Access (private home server বানানো)

এই পদ্ধতিতে WSL নিজেই Tailscale network-এর একটি device হবে।

বিস্তারিত: [Tailscale OpenSSH Access](tailscale-openssh-access.md)

#### Server হিসেবে Windows configure

Windows Power Settings:

- Power plan → Sleep: Never (Plugged in)। ল্যাপটপ হলে lid বন্ধ করলে "Do nothing"।
- Windows Update এর active hours সেট করো যাতে নিজে নিজে restart না হয়।
- Hibernate: Disabled বা প্রয়োজন অনুযায়ী
- Docker Desktop: Start when you sign in চালু করো। মনে রেখো, Docker Desktop user login ছাড়া চলে না, তাই সার্ভারের মতো নির্ভরযোগ্যতার জন্য পরে WSL এর ভেতরে সরাসরি Docker Engine বসানো ভালো।
- Tailscale: Automatic startup
- WSL Ubuntu: Automatic service startup

#### তিনটি Option-এর Final Comparison

| বিষয়                           | Option 1           | Option 2                   | Option 3                    |
| ------------------------------ | ------------------ | -------------------------- | --------------------------- |
| SSH Server                     | Windows            | WSL                        | WSL                         |
| Windows OpenSSH                | লাগে               | লাগে না                    | লাগে না                     |
| WSL OpenSSH                    | লাগে না            | লাগে                       | লাগে                        |
| Remote access                  | Public Internet    | Public Internet            | Private VPN                 |
| Router port forwarding         | লাগে               | লাগে                       | লাগে না                     |
| DDNS                           | লাগে               | লাগে                       | লাগে না                     |
| IP change management           | DDNS               | DDNS                       | MagicDNS                    |
| Windows firewall configuration | TCP 22             | Hyper-V TCP 2222           | Public inbound rule লাগে না |
| SSH key login                  | হ্যাঁ              | হ্যাঁ                      | হ্যাঁ                       |
| WSL auto start                 | প্রয়োজন অনুযায়ী    | প্রয়োজন                    | প্রয়োজন                     |
| Windows LAN IP                 | DHCP Reservation   | DHCP Reservation           | প্রয়োজন নেই                 |
| WSL internal IP                | সাধারণত irrelevant | Mirrored mode-এ irrelevant | Tailscale node IP           |
| Public IP                      | DDNS update        | DDNS update                | Tailscale handle করে        |
| Hostname                       | DDNS               | DDNS                       | MagicDNS                    |

## Phase 03: Mac থেকে Kubectl/K9s দিয়ে Cluster access

এখন আমরা remote Kubernetes management-এর দিকে যাব। আসল Cloude ও (EKS/GKE) তুমি নিজের ল্যাপটপ থেকে kubeconfig দিয়ে API server এ connect করো। মডেলটা একই।
মূল ধারণা: kubeconfig = cluster এর URL + CA certificate + credentials। Kubernetes API server সাধারণত 6443 port এ শোনে।

### Option A: SSH-based management

এটি সবচেয়ে সহজ এবং initial cluster-এর জন্য নিরাপদ।

Mac থেকে:

```bash
ssh user@hostname/ip
# or
ssh wsl-server
```

```bash
kubectl get nodes

kubectl get pods -A

k9s
```

### Option B: SSH tunnel (সবচেয়ে নিরাপদ ও সহজ)

Windows or Ubuntu WSL থেকে kubeconfig কপি করে Mac-এ Kubernetes kubeconfig রাখতে হবে, server address https://127.0.0.1:6443 রাখো। Certificate এর SAN এ 127.0.0.1 থাকে বলে সাধারণত TLS error হয় না।

Mac থেকে:

```
ssh -N -L 6443:127.0.0.1:6443 wsl-server
```

Tunnel Short Command

```
ssh -N -f wsl-server-tunnel
```

~/.ssh/config ফাইলে

```
Host wsl-server-tunnel
  HostName ubuntu-wsl-home-server
  User your_ubuntu_username
  Port 2222
  IdentityFile ~/.ssh/id_ed25519_wsl
  IdentitiesOnly yes
  LocalForward 6443 127.0.0.1:6443

```

Kill Tunnel after use

```
pkill -f "wsl-server-tunnel"
```

### Option C: Tailscale IP দিয়ে Direct Kubernetes API access

এখানে Mac-এ Kubernetes kubeconfig রাখতে হবে এবং API server-এর reachable endpoint ও TLS certificate ঠিকভাবে configure করতে হবে।
Cluster বানানোর সময় API server এর certificate এ Tailscale নাম/IP SAN হিসেবে দিতে হয় (kubeadm এ --apiserver-cert-extra-sans)। Docker Desktop এর cluster এ এটা কঠিন (Kubeconfig এর পরে SSH tunnel use করো), কিন্তু kubeadm/kind এ সহজ ।

#### Mac-এ tools install

```bash
brew install kubectl
brew install helm
brew install k9s
```

#### Tools Verify

```bash
kubectl version --client
helm version
k9s version
```

#### Mac-এ Kubeconfig

```
mkdir -p ~/.kube
chmod 700 ~/.kube
```

#### WSL থেকে kubeconfig copy Mac-এ kubeconfig

```bash
scp wsl-server:~/.kube/config ~/.kube/config-wsl

export KUBECONFIG=~/.kube/config:~/.kube/config-wsl

chmod 600 ~/.kube/config-wsl
```

#### Remote Kubernetes Access

```bash
kubectl config get-contexts
# or
k9s --context <name>
```

## Phase 04: WSL Ubuntu তে GitHub Self-hosted Runner

![github-action-cicd](github-action-cicd.png)

দুটি concept আলাদা করে বোঝো:

- GitHub Actions: Workflow orchestration platform।
- GitHub Self-hosted Runner: তোমার Windows PC-তে workflow job execute করার agent।
  GitHub workflow GitHub-এ থাকবে, কিন্তু job execution হবে তোমার Ubuntu WSL-এ।

### Step 1: Ubuntu prerequisites

```
sudo apt update

sudo apt install -y \
  curl \
  wget \
  git \
  unzip
```

### Step 2: GitHub repository থেকে Runner download

- GitHub repository open করো:
  `Settings → Actions → Runners → New self-hosted runner → Select runner image and Architecture`
- GitHub যে exact installation commands দেখাবে, সেগুলো Ubuntu terminal-এ execute করো
- Github runner এর জন্য একটি নতুন ইউজার তৈরি

  ```
  # # নতুন ইউজার তৈরি
  sudo useradd -m -s /bin/bash github-runner

  # ইউজারকে docker গ্রুপে যুক্ত করে দিন
  sudo usermod -aG docker github-runner

  # নতুন ইউজারে সুইচ করুন
  sudo su - github-runner

  # রানারের জন্য ফোল্ডার তৈরি করে ভেতরে ঢুকুন
  mkdir ~/actions-runner && cd ~/actions-runner

  # রানার ফোল্ডারে যান
  cd /home/github-runner/actions-runner

  # নির্দিষ্ট ইউজার (github-runner) উল্লেখ করে সার্ভিস ইনস্টল করুন
  sudo ./svc.sh install github-runner
  ```

- Configure: `./config.sh --url <url> --token <token>`
- Runner name দাও `wsl-home-runner`
- Runner label দাও `wsl-home-lab`
- Start: Run `./run.sh`
- GitHub-এর Runner settings-এ runner Online দেখা যাবে।

### Step 3: Runner service হিসেবে চালানো

```
sudo ./svc.sh install
sudo ./svc.sh start
sudo ./svc.sh status
sudo ./svc.sh stop
```

এটি runner-কে Linux service হিসেবে চালাবে।

## Phase 05: Project এ GitHub Actions দিয়ে CI test

Docker/k8s ছাড়া শুধু CI implement, Kubernetes deployment যুক্ত করবে না। standard হলো CI (Continuous Integration) এবং CD (Continuous Deployment) আলাদা করা। প্রথমে নিশ্চিত করুন যে কোড push করলে runner কাজ করছে, build/test pass হচ্ছে। তারপর Kubernetes deploy যোগ করুন।

```
my-app/
├── .github/
│   └── workflows/
│       └── ci.yml
└── docker-compose.yml
```

Porject Github File: `.github/workflows/ci.yml`

```yml
name: CI Pipeline

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main

strategy:
  matrix:
    node-version: [20.x, 22.x]

jobs:
  test:
    runs-on: [self-hosted, linux, wsl-home-lab]

    steps:
      - name: Checkout
        uses: actions/checkout@v6

      - name: Setup Node ${{ matrix.node-version }}
        uses: actions/setup-node@v7
        with:
          node-version: ${{ matrix.node-version }}
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Run Tests
        run: npm run test

      - name: Build Application
        run: npm run build
```

Mac থেকে push করে GitHub এর Actions ট্যাবে দেখো runner job ধরেছে কিনা।

## Phase 06: Project Dockerize করা ও Image registry

Project Dockerize করা মানে হলো project-এর জন্য একটি Dockerfile তৈরি করা। Dockerfile হলো একটি text file, যেটিতে container image build করার জন্য step-by-step instruction থাকে। Project-এর source code, dependencies, build artifacts এবং runtime environment সবকিছু container image-এ থাকবে।

#### Step 1: Project Dockerfile create করো (`multi-stage, non-root user, .dockerignore`) project root-এ।

Project Structure

```
my-app/
├── .github/
│   └── workflows/
│       └── ci.yml
├── Dockerfile
└── docker-compose.yml
```

Dockerfile (multi-stage build, non-root user)

```Dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production
FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
ENV PORT=3000

COPY package*.json ./
RUN npm ci --omit=dev

# সরাসরি node ইউজারের মালিকানায় dist ফোল্ডার কপি করা
COPY --from=builder --chown=node:node /app/dist ./dist

# সিকিউরিটির জন্য non-root ইউজার সেট করা
USER node

EXPOSE 3000
CMD ["node", "dist/main.js"]
```

#### Step 2: `.dockerignore` create করো project root-এ।

```
node_modules
npm-debug.log*
dist
*.log
.env
.env.*
!.env.example
.vscode
.idea
.DS_Store
.git
.gitignore
```

#### Step 3: Docker Image Registry

GitHub Container Registry (GHCR)। Free এবং GitHub এর সাথে integrated।
Industry practice অনুযায়ী latest-এর পাশাপাশি commit SHA বা immutable version tag ব্যবহার করবে।
`ghcr.io/<username>/<app-name>:<image-tag>`
`ghcr.io/your-username/my-app:8f34a12`
এতে কোন Git commit থেকে image তৈরি হয়েছে তা বোঝা যাবে।

#### Step 4: GitHub Actions permissions

GHCR-এ পুশ করার জন্য পারমিশন সেট করা

Option 1: Workflow YAML ফাইলের ভেতরে Permissions দেওয়া (Recommended)

```bash
permissions:
  contents: read
  packages: write
```

Option 2: GitHub Actions secret হিসেবে Personal Access Token (PAT) ব্যবহার
`GitHub repository settings → Actions → General → Workflow permissions → Read and write permissions select`

#### Step 4: Docker image build, tag এবং push করার জন্য GitHub Actions workflow তৈরি করো। Workflow-এ runner-কে Docker login করতে হবে GHCR-এ।

```yaml
jobs:
  build-and-push:
    runs-on: [self-hosted, linux, wsl-home-lab]
    permissions:
      contents: read
      packages: write
    steps:
      - name: Checkout
        uses: actions/checkout@v6

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push Docker image
        uses: docker/build-push-action@v6
        with:
          context: .
          file: ./Dockerfile
          push: true
          tags: ghcr.io/${{ github.repository }}:${{ github.sha }}
```

Image tag এ latest নয়, commit SHA ব্যবহার করো (test করা যায়, rollback সহজ, industry standard)।

## Phase 07: Project এ Kubernetes deployment with HELM

#### প্রথমে Kubernetes resources বোঝো।

| Kubernetes resource   | কাজ                                                                                         |
| --------------------- | ------------------------------------------------------------------------------------------- |
| Namespace             | Application isolation (dev, staging)                                                        |
| Pod                   | Container execution                                                                         |
| Deployment            | Replica,image,env,readiness/liveness probe,resources requests/limits এবং rollout management |
| Service               | Stable networking (ClusterIp)                                                               |
| ConfigMap             | Non-sensitive configuration                                                                 |
| Secret                | Sensitive configuration                                                                     |
| Ingress               | HTTP/HTTPS routing (domain/path)                                                            |
| PersistentVolume      | Persistent storage                                                                          |
| PersistentVolumeClaim | Storage request                                                                             |
| StatefulSet           | Stateful workload                                                                           |
| HPA                   | Automatic scaling                                                                           |

#### Application deployment flow

![Kubernetes Deployment Topology](k8s-deployment-topology.png)

#### Basic Flow: `Internet / Private Network → Ingress Controller → Service → Deployment → Pods → Containers`

### HELM

Helm হলো Kubernetes-এর package manager and Industry-standard Kubernetes deployment। Industry-তে application deploy-এর জন্য raw YAML-এর চেয়ে Helm chart বেশি ব্যবহৃত হয়, কারণ এটি templating, versioning, rollback এবং environment-specific values manage করে।

#### Helm chart structure

```text
my-app/
├── .github/
│   └── workflows/
│       └── ci.yml
├── my-app-chart/
│    ├── Chart.yaml
│    ├── values.yaml # default
│    ├── values-dev.yaml # environment অনুযায়ী override
│    ├── values-staging.yaml
│    ├── values-prod.yaml
│    └── templates/
│        ├── namespace.yaml
│        ├── deployment.yaml
│        ├── service.yaml
│        ├── ingress.yaml
│        ├── configmap.yaml
│        ├── _helpers.tpl
│        └── secret.yaml
└── docker-compose.yml
```

#### Helm chart create (template generate)

kubernetes cluster-এ deploy করার জন্য Helm chart create করতে হবে। Helm chart হলো একটি directory structure, যেটিতে Chart.yaml, values.yaml এবং templates থাকে। Helm chart create করতে:

```bash
helm create my-app-chart
```

#### Helm chart validate

helm

```bash
helm lint ./my-app # Validate chart structure and syntax
helm template ./my-app # Validate rendered Kubernetes manifests
```

#### Ingress Controller Install

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx -n ingress-nginx --create-namespace
```

#### Image private হলে cluster এ imagePullSecret:

GHCR image private হলে Kubernetes node-কে registry authentication দিতে হবে। এজন্য imagePullSecret তৈরি করে Deployment-এর imagePullSecrets ব্যবহার করতে হবে। Public image হলে এই authentication প্রয়োজন হবে না।

```bash
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=<github-username> \
  --docker-password=<github-PAT>
```

`my-app/my-app-chart/values.yaml`-এ imagePullSecrets উল্লেখ করতে হবে:

```yaml
imagePullSecrets:
  - name: ghcr-secret
```

#### Helm chart install

```bash
helm install my-app ./my-app-chart \
 --namespace my-app-namespace \
 --create-namespace \
 --set image.tag=<sha> --atomic --wait \
 --f ./my-app-chart/values.yaml
```

#### Helm chart Install/Upgrade

kubernetes cluster-এ deploy করার জন্য Helm chart install বা upgrade করতে হবে। Upgrade করলে নতুন version deploy হয়, এবং --atomic দিলে deploy fail হলে নিজে নিজে rollback হয়।

```bash
helm upgrade --install my-app ./my-app-chart \
 --namespace my-app-namespace \
 --create-namespace \
 --set image.tag=<sha> --atomic --wait \
 --f ./my-app-chart/values.yaml \
 --f ./my-app-chart/values-dev.yaml
```

#### Helm chart check

```bash
helm list -n my-app-namespace
helm status my-app -n my-app-namespace
kubectl get all -n my-app-namespace
```

#### Helm chart Rollback

```bash
helm history my-app -n my-app-namespace
helm rollback my-app 1 -n my-app-namespace
```

#### Helm chart uninstall

```bash
helm uninstall my-app -n my-app-namespace # Uninstall the Helm release
```

## Phase 8: CI/CD pipeline with Self-hosted Runner

#### Flow:

`Mac থেকে GitHub-এ code push → Windows-এর WSL Github Action Runner → Docker image build → Container Registry → Kubernetes Deployment → Helm upgrade`

### CI/CD pipeline architecture diagram

```mermaid
flowchart TD
  A[Mac Developer<br/>Code + Git Push] --> B[GitHub Repository<br/>Workflow trigger]
  subgraph C[Self-hosted Runner]
    D[CI: Test + Build] --> E[Docker<br/>Image build]
  end
  B --> C
  C --> F["GitHub Container Registry (GHCR)<br/>Store Docker images"]
  F --> G[Helm Deployment<br/>helm upgrade --install]
  subgraph H[Kubernetes Cluster]
    I[Deployment] --> J[Pods] --> K[Containers]
  end
  G --> H
```

### Runner-এর Kubernetes permission

Runner আর cluster একই মেশিনে বলে runner user এর ~/.kube/config থাকলেই চলবে। Runner-কে cluster-admin দেওয়া industry-standard approach নয়। Industry Standard করতে চাইলে runner এর জন্য আলাদা ServiceAccount + RBAC বানাও (least privilege, শুধু ওই namespace এ deploy করার অনুমতি), cluster-admin দিও না।

Workflow-এ Kubeconfig decode করে ব্যবহার করা

```yaml
- name: Configure kubectl
  run: |
    mkdir -p "$HOME/.kube"
    echo "${{ secrets.KUBE_CONFIG }}" | base64 -d > "$HOME/.kube/config"
    chmod 600 "$HOME/.kube/config"
```

#### Option 1: Kubernetes cluster-এ runner user কে সরাসরি ~/.kube/config ব্যবহার করে cluster-admin দেওয়া (not recommended)

kubeconfig base64-encode করে output copy করে GitHub Secret-এ রাখা

```bash
kubectl config view --raw | base64 -w0
# or
cat ~/.kube/config | base64 -w 0
```

#### Option 2: Dedicated ServiceAccount (Least Privilege) ব্যবহার করা

- Create ServiceAccount এবং Role: `deployer-rbac.yaml`

  ```yaml
  apiVersion: v1
  kind: ServiceAccount
  metadata:
    name: github-actions-deployer
    namespace: development
  ---
  apiVersion: rbac.authorization.k8s.io/v1
  kind: Role
  metadata:
    name: helm-deployer-role
    namespace: development
  rules:
    - apiGroups: ["", "apps", "extensions", "networking.k8s.io"]
      resources:
        [
          "deployments",
          "services",
          "pods",
          "secrets",
          "configmaps",
          "ingresses",
          "replicasets",
        ]
      verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
  ---
  apiVersion: rbac.authorization.k8s.io/v1
  kind: RoleBinding
  metadata:
    name: helm-deployer-binding
    namespace: development
  subjects:
    - kind: ServiceAccount
      name: github-actions-deployer
      namespace: development
  roleRef:
    kind: Role
    name: helm-deployer-role
    apiGroup: rbac.authorization.k8s.io
  ```

- ServiceAccount-এর জন্য token তৈরি

  ```bash
  kubectl apply -f deployer-rbac.yaml

  kubectl create token <service-account-name> -n <namespace> --duration=8760h

  kubectl create token github-actions-deployer -n development --duration=8760h
  ```

  একটি লম্বা JWT token দেবে

- Exiting kubeconfig থেকে cluster name, server URL এবং CA certificate data বের করা

  ```
  CLUSTER_NAME=$(kubectl config view --minify -o jsonpath='{.clusters[0].name}')
  SERVER_URL=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
  CA_DATA=$(kubectl config view --minify --raw -o jsonpath='{.clusters[0].cluster.certificate-authority-data}')
  ```

- Runner এর জন্য নতুন kubeconfig file create করা, file: `github-kubeconfig.yaml`

  ```yaml
  apiVersion: v1
  kind: Config
  clusters:
    - name: ${CLUSTER_NAME}
      cluster:
        certificate-authority-data: ${CA_DATA}
        server: ${SERVER_URL}
  contexts:
    - name: github-actions-context
      context:
        cluster: ${CLUSTER_NAME}
        namespace: ${NAMESPACE}
        user: ${SERVICE_NAME}
  current-context: github-actions-context
  users:
    - name: ${SERVICE_NAME}
      user:
        token: ${TOKEN}
  ```

- নতুন file টি কাজ করছে কি না তা check করা

  ```
  kubectl --kubeconfig=github-kubeconfig.yaml get pods -n $NAMESPACE
  ```

- GitHub Secret-এর জন্য Base64 output print করে copy করে GitHub Secret-এ রাখা
  `Repository Settings > Secrets and variables > Actions > New repository secret > Name: KUBE_CONFIG, Value: <base64-output>`
  ```
  cat github-kubeconfig.yaml | base64 -w 0
  ```

### CI/CD workflow

`.github/workflows/deploy.yml`

```yml
name: CI CD Pipeline

on:
  workflow_run:
    workflows: ["CI Pipeline"]
    types:
      - completed

permissions:
  contents: read
  packages: write

jobs:
  deploy:
    runs-on: [self-hosted, linux, x64, home-server]
    if: ${{ github.event.workflow_run.conclusion == 'success' }}

    steps:
      - name: Checkout code
        uses: actions/checkout@v6

      - name: Configure kubectl
        run: |
          mkdir -p "$HOME/.kube"
          echo "${{ secrets.KUBE_CONFIG }}" | base64 -d > "$HOME/.kube/config"
          chmod 600 "$HOME/.kube/config"

      - name: Deploy with Helm
        run: |
          helm upgrade --install my-app ./helm/my-app \
            --namespace development \
            --set image.repository=ghcr.io/${{ github.repository }} \
            --set image.tag=${{ github.sha }} \
            --wait \
            --timeout 5m
```

## Phase 8: Ingress + Windows & Remote Mac browser থেকে Application Access

তোমার application Kubernetes-এ deploy হয়েছে। এখন browser থেকে access করতে হবে। Docker Desktop Kubernetes-এর Pod গুলো WSL2 VM-এর ভেতরে চলে। Windows-এর localhost থেকে সরাসরি Pod access করা যায় না, যদি না port-forward বা Ingress কনফিগার করা হয়।

### Kubectl port-forward application access

#### Kubectl port-forward

```bash
kubectl port-forward service/my-app 8080:80 -n development
```

এরপর Windows ব্রাউজারে http://localhost:8080

Mac থেকে access করতে চাইলে Mac-এ আলাদা port-forward চালাতে হবে:

```
ssh -L 8080:localhost:8080 <user>@<hostname>
```

#### Ingress Controller ব্যবহার করে access

Ingress Controller-এর কাজ: HTTP/HTTPS traffic route করা → Pod/Service

- Frontend: `http://myapp.local → Ingress Controller → Service → Frontend Pod`
- Backend: `http://api.myapp.local → Ingress Controller → Service → Backend Pod`

#### Remote Mac access

Tailscale VPN ব্যবহার করলে Mac থেকে Windows/WSL-এর Ingress Controller-এ access করা যায়। Tailscale node IP বা MagicDNS ব্যবহার করে Mac থেকে browser এ access করা যায়।

WSL-এর ভেতরে Tailscale ইনস্টল ও চালু করা

```
# Tailscale ইনস্টল করা
curl -fsSL https://tailscale.com | sh

# Tailscale সার্ভিস স্টার্ট করা (WSL-এ systemd না থাকলে এটি জরুরি)
sudo service tailscaled start

# Tailscale-এ লগইন করা
sudo tailscale up

# Tailscale Funnel চালু করা (80/443 port forward)
sudo tailscale funnel --bg 80
```
