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
  ├── Docker Desktop (WSL2 Backend)
  │     └── Kubernetes Cluster (Docker Desktop-এর kubeadm-based)
  |           ├── Ingress controller (browser access)
  │           ├── Application Pods
  │           └── Helm Releases
  └── WSL2 Ubuntu
        ├── GitHub Self-Hosted Runner
        ├── Docker (image build)
        └── kubectl + helm → Docker Desktop Kubernetes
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

| Phase | কী implement করবে                  | কোথায়              |
| ----- | ---------------------------------- | ------------------ |
| 01    | Docker Desktop Kubernetes enable   | Windows            |
| 02    | Mac থেকে Kubernetes remote access  | Mac → Windows      |
| 03    | Secure remote server access        | Windows + Mac      |
| 04    | WSL2 Ubuntu configuration          | Windows            |
| 05    | GitHub Self-hosted Runner          | WSL2 Ubuntu        |
| 06    | GitHub Actions CI pipeline         | GitHub + Runner    |
| 07    | Kubernetes application deployment  | Windows Kubernetes |
| 08    | Helm chart configuration           | Mac / Runner       |
| 09    | Ingress + application networking   | Kubernetes         |
| 10    | Remote browser application access  | Mac + Windows      |
| 11    | Linux kubeadm cluster              | WSL2 Ubuntu        |
| 12    | kind cluster + advanced Kubernetes | Windows / WSL2     |

## Phase 1: Docker Desktop Kubernetes enable করা

Docker Desktop-এর Kubernetes হলো সবচেয়ে সহজ উপায়। kubectl, Helm, Kubernetes এর বেসিক শেখার জন্য দ্রুত একটা cluster পাওয়া যায়।

### Stpe1: Docker Desktop configuration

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
