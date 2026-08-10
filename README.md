<div align="center">

# ☁️ CloudOps Platform

### Production-Grade DevOps Infrastructure on AWS EKS

[![CI Pipeline](https://github.com/ktotla07/cloudops-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/ktotla07/cloudops-platform/actions/workflows/ci.yml)
![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.31-326CE5?logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-v1.15-7B42BC?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EKS%20%7C%20ECR%20%7C%20VPC-FF9900?logo=amazonaws&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-GitOps-EF7B4D?logo=argo&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?logo=grafana&logoColor=white)

<p>A microservices voting application wrapped in a full production-grade DevOps stack — CI/CD, GitOps, Kubernetes, autoscaling, and observability — deployed on AWS EKS from scratch.</p>

</div>

---

## 📸 Project Screenshots

| Voting App (Live on EKS) | Grafana — Cluster Memory & Network |
|:---:|:---:|
| ![Voting App](docs/screenshots/voting-app.png) | ![Grafana Dashboard](docs/screenshots/grafana-dashboard.png) |

| Grafana — Container CPU & Memory | ArgoCD — Healthy & Synced |
|:---:|:---:|
| ![Grafana CPU](docs/screenshots/grafana-cpu.png) | ![ArgoCD](docs/screenshots/argocd.png) |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        DEVELOPER MACHINE                        │
│                    git push → GitHub (main)                     │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   GITHUB ACTIONS CI PIPELINE                    │
│                                                                 │
│   checkout → AWS credentials → docker build → trivy scan       │
│                          → push to ECR                         │
│                                                                 │
│   Jobs: build-vote │ build-result │ build-worker (parallel)    │
└────────────────────────────┬────────────────────────────────────┘
                             │ image push
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                       AWS ECR (ap-south-1)                      │
│              vote:latest  │  result:latest  │  worker:latest    │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ARGOCD (GitOps Layer)                        │
│         Watches: github.com/ktotla07/cloudops-platform          │
│         Path: k8s/base  │  Auto-sync: ON  │  Self-heal: ON     │
└────────────────────────────┬────────────────────────────────────┘
                             │ auto-deploy
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   AWS EKS CLUSTER (v1.31)                       │
│              cloudops-cluster │ ap-south-1 │ 3 x t3.small       │
│                                                                 │
│  ┌─── voting namespace ──────────────────────────────────────┐  │
│  │                                                           │  │
│  │  [vote x2] ──► [redis] ──► [worker] ──► [postgres] ──►  │  │
│  │     ▲                                          │         │  │
│  │     └──────────────── [result x2] ◄────────────┘         │  │
│  │                                                           │  │
│  │  HPA: vote (2→10 pods) │ result (2→10 pods) @ 70% CPU   │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                 │
│  ┌─── monitoring namespace ──────────────────────────────────┐  │
│  │  Prometheus Server  │  Grafana  │  Alertmanager           │  │
│  │  metrics-server (HPA CPU readings)                        │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    AWS INFRASTRUCTURE (Terraform)               │
│                                                                 │
│  VPC (10.0.0.0/16)                                             │
│  ├── Public Subnet x2  (ALB, NAT Gateway)                      │
│  ├── Private Subnet x2 (EKS nodes)                             │
│  ├── Internet Gateway                                          │
│  ├── NAT Gateway + Elastic IP                                  │
│  └── IAM Roles (EKS cluster + node group)                      │
│                                                                 │
│  S3: cloudops-tfstate-732822664432 (Terraform remote state)    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| ☁️ Cloud | AWS (EKS, ECR, VPC, IAM, S3, EC2) | Infrastructure platform |
| 🏗️ IaC | Terraform v1.15 | Provision all AWS resources as code |
| 🔄 CI/CD | GitHub Actions | Build, scan, push on every commit |
| 📦 Registry | AWS ECR | Private Docker image storage |
| ☸️ Orchestration | Kubernetes v1.31 (EKS) | Container orchestration |
| 📋 Packaging | Helm v3 | Kubernetes app packaging + HPA templates |
| 🔁 GitOps | ArgoCD v3.5 | Automated deployment from Git |
| 📊 Monitoring | Prometheus + Grafana | Metrics collection + dashboards |
| 🔔 Alerting | Alertmanager | Slack alerts + SLO-based rules |
| 🔒 Security | Trivy | Container vulnerability scanning in CI |
| 📈 Autoscaling | HPA (metrics-server) | CPU-based pod autoscaling |
| 🖥️ App | dockersamples/example-voting-app | Python + Node.js + .NET microservices |

---

## 📁 Repository Structure

```
cloudops-platform/
├── .github/
│   └── workflows/
│       └── ci.yml              # GitHub Actions — build, scan, push
├── terraform/
│   ├── main.tf                 # VPC, EKS cluster, node group, IAM
│   ├── variables.tf            # Region, cluster name, instance type
│   ├── outputs.tf              # Cluster endpoint, VPC ID
│   └── providers.tf            # AWS provider + S3 backend
├── k8s/
│   └── base/
│       ├── namespace.yaml      # voting namespace
│       ├── vote-deployment.yaml
│       ├── result-deployment.yaml
│       ├── worker-deployment.yaml
│       ├── redis-deployment.yaml
│       └── db-deployment.yaml
├── helm/
│   └── voting-app/
│       ├── Chart.yaml
│       ├── values.yaml         # Replica counts, resources, HPA config
│       └── templates/
│           └── hpa.yaml        # HPA for vote and result
├── monitoring/
│   ├── prometheus-values.yaml  # Alert rules: HighCPUUsage, PodDown
│   ├── alertmanager-config.yaml # Slack webhook config
│   └── slo.md                  # SLO definitions
├── docs/
│   └── screenshots/            # Project screenshots
├── vote/                       # Python/Flask voting service
├── result/                     # Node.js results service
├── worker/                     # .NET vote processor
└── docker-compose.yml          # Local development
```

---

## ⚙️ CI/CD Pipeline

Every `git push` to `main` triggers three parallel GitHub Actions jobs:

```
Push to main
     │
     ├── build-vote ──────────────────────────────────────────────┐
     │   checkout → AWS auth → docker build → trivy scan → ECR   │
     │                                                            │
     ├── build-result ───────────────────────────────────────────►│ All parallel
     │   checkout → AWS auth → docker build → trivy scan → ECR   │
     │                                                            │
     └── build-worker ──────────────────────────────────────────►─┘
         checkout → AWS auth → docker build → trivy scan → ECR

Images tagged: :latest + :<git-sha>
Security: Trivy scans for HIGH and CRITICAL CVEs
Registry: AWS ECR (ap-south-1)
```

---

## 🔁 GitOps Flow

```
git push → GitHub repo updated
               │
               ▼
         ArgoCD detects change (polls every 3 min)
               │
               ▼
         ArgoCD syncs k8s/base/ to EKS cluster
               │
               ▼
         Kubernetes applies new manifests
               │
               ▼
         Health check passes → Synced ✅
         Health check fails  → Auto rollback ✅
```

---

## 📈 Autoscaling

HPA configured on `vote` and `result` deployments:

| Setting | Value |
|---|---|
| Min replicas | 2 |
| Max replicas | 10 |
| Scale-up trigger | CPU > 70% |
| Scale-down | Automatic when CPU drops |
| Metrics source | metrics-server (installed on EKS) |

---

## 📊 SLO Definitions

| SLO | Target | Alert |
|---|---|---|
| Availability | 99.9% uptime/month | PodDown fires if any service down > 1 min |
| Latency | p95 < 500ms | LatencyHigh fires if p95 > 500ms for 5 min |
| Error Rate | < 1% HTTP 5xx | ErrorRateHigh fires if rate > 1% for 5 min |

---

## 🚀 How to Rebuild This From Scratch

### Prerequisites
```bash
# Verify tools
aws --version        # AWS CLI 2.x
terraform --version  # Terraform 1.x
kubectl version      # kubectl 1.34+
helm version         # Helm 3.x
git --version
```

### 1. Configure AWS
```bash
aws configure
# Enter: Access Key, Secret Key, region: ap-south-1, format: json
```

### 2. Provision Infrastructure
```bash
cd terraform
terraform init
terraform plan
terraform apply   # Takes ~20 minutes
```

### 3. Connect kubectl
```bash
aws eks update-kubeconfig --name cloudops-cluster --region ap-south-1
kubectl get nodes   # Should show 3 nodes Ready
```

### 4. Deploy Application via ArgoCD
```bash
# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Get admin password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d

# Access UI
kubectl port-forward svc/argocd-server -n argocd 8888:443
# Open: https://localhost:8888
```

### 5. Deploy Monitoring
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

kubectl create namespace monitoring

helm install prometheus prometheus-community/prometheus \
  --namespace monitoring \
  --set alertmanager.enabled=false \
  --set server.persistentVolume.enabled=false

helm install grafana grafana/grafana \
  --namespace monitoring \
  --set adminPassword=admin123

# Access Grafana
kubectl port-forward svc/grafana -n monitoring 3000:80
# Open: http://localhost:3000 (admin/admin123)
# Import dashboard ID: 3119
```

### 6. Destroy Everything (Stop Billing)
```bash
cd terraform
terraform destroy   # Destroys all AWS resources
```

---

## 🐛 Key Issues Solved

| Issue | Root Cause | Fix |
|---|---|---|
| EKS unsupported k8s version | 1.29 deprecated in ap-south-1 | Changed to v1.31 in variables.tf |
| Node launch failure | t3.medium not eligible | Changed to t3.small |
| GitHub push rejected (685MB) | Terraform provider binary committed | git filter-branch to purge + .gitignore |
| HPA shows unknown | metrics-server not installed on EKS | kubectl apply metrics-server manifest |
| Pods stuck Pending | ENI/IP pod limit on t3.small nodes | Scaled node group from 2 → 3 nodes |
| Prometheus PVC unbound | No default StorageClass on EKS | Set persistentVolume.enabled=false |
| ArgoCD SSL error on :8080 | Port conflict with voting app | Port-forwarded ArgoCD to :8888 |

---

## 📝 Build Timeline

| Day | What Was Built |
|---|---|
| Day 1 | Environment setup, forked voting app, ran locally with Docker Compose, configured AWS CLI, created ECR repos |
| Day 2 | GitHub Actions CI pipeline — parallel build, Trivy scan, ECR push for all 3 services |
| Day 3 | Terraform — VPC, EKS cluster (v1.31), node group (t3.small x3), IAM roles, S3 remote state |
| Day 4 | ArgoCD GitOps — installed on EKS, K8s manifests for 5 services, all 7 pods running |
| Day 5 | Helm charts + HPA autoscaling, metrics-server installation |
| Day 6 | Prometheus + Grafana monitoring stack, Grafana dashboard ID 3119 |
| Day 7 | Alertmanager config, SLO definitions, README documentation |

---

## 👤 Author

**Kinshuk Totla**
B.Tech — NIT Durgapur
[GitHub](https://github.com/ktotla07) · [LinkedIn](https://linkedin.com/in/kinshuk-totla)

---

<div align="center">
<sub>Built as a portfolio project demonstrating production-grade DevOps on AWS · August 2026</sub>
</div>
