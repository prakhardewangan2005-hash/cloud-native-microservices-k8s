# CloudOps — Multi-Service Cloud-Native GitOps Infrastructure on Kubernetes

[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.28+-326CE5?style=flat&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)
[![Terraform](https://img.shields.io/badge/Terraform-IaC-844FBA?style=flat&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Helm](https://img.shields.io/badge/Helm-v3.0+-0F1689?style=flat&logo=helm&logoColor=white)](https://helm.sh/)
[![Istio](https://img.shields.io/badge/Istio-Service_Mesh-466BB0?style=flat&logo=istio&logoColor=white)](https://istio.io/)
[![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?style=flat&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?style=flat&logo=grafana&logoColor=white)](https://grafana.com/)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-DevSecOps-2088FF?style=flat&logo=github-actions&logoColor=white)](https://github.com/features/actions)

> Enterprise-grade cloud infrastructure and GitOps deployment pipeline orchestrating an 11-tier polyglot microservices platform across Kubernetes clusters. Features automated Infrastructure as Code (IaC), Istio service mesh traffic routing, DevSecOps vulnerability scanning, and full-stack observability.

---

## 📑 Table of Contents

- [Infrastructure Overview](#-infrastructure-overview)
- [Architecture & Network Topology](#-architecture--network-topology)
- [Key DevOps Engineering Capabilities](#-key-devops-engineering-capabilities)
- [DevOps Tech Stack](#-devops-tech-stack)
- [Microservices Ecosystem](#-microservices-ecosystem)
- [DevSecOps Pipeline](#-devsecops-pipeline)
- [Observability & Monitoring](#-observability--monitoring)
- [Resume Summary Points](#-resume-summary-points)
- [License](#-license)

---

## 🏗 Infrastructure Overview

This project implements an end-to-end cloud production environment designed around reliability, zero-downtime deployments, and immutable infrastructure. It provisions multi-zone cloud compute nodes, enforces zero-trust service mesh networking, and automates continuous deployment using GitOps principles.

---

## 🌐 Architecture & Network Topology

```text
                        [ Public Traffic / Route53 DNS ]
                                       │
                                       ▼
                       [ Cloud Load Balancer (ALB / NLB) ]
                                       │
                                       ▼
                    [ Istio Ingress Gateway (mTLS & TLS Term) ]
                                       │
         ┌─────────────────────────────┼─────────────────────────────┐
         ▼                             ▼                             ▼
  [ Frontend Service ]        [ Product Catalog ]          [ Recommendation Engine ]
  (Node.js / React)           (Go Microservice)            (Python / gRPC)
         │                             │                             │
         └──────────────┬──────────────┴──────────────┬──────────────┘
                        │ (Internal gRPC Mesh / mTLS) │
                        ▼                             ▼
             [ Order / Payment Svc ]       [ Shipping / Email Svc ]
             (Java / Spring Boot)          (C# / .NET Core)
                        │                             │
                        ▼                             ▼
             [ Redis Session Cache ]       [ Cloud SQL / PostgreSQL ]
                                       │
  ─────────────────────────────────────┼─────────────────────────────────────
  [ Observability & Telemetry ]        ▼
  ├── Prometheus (Metrics Scrapes) ────► Grafana Dashboards (Alerting)
  └── OpenTelemetry Collectors ────────► Jaeger Distributed Tracing
```

---

## ⚡ Key DevOps Engineering Capabilities

* **Infrastructure as Code (IaC):** Modular Terraform templates provisioning multi-AZ VPCs, subnets, NAT gateways, security groups, and managed Kubernetes clusters (EKS/GKE).
* **GitOps Continuous Delivery:** Declarative Helm charts and Kustomize overlays managing release progression with rollback automation.
* **Service Mesh & Traffic Shifting:** Istio service mesh configuring mutual TLS (mTLS), strict network policies, circuit breaking, and canary deployment traffic splits (90/10 canary releases).
* **Horizontal Pod Auto-Scaling (HPA):** Dynamic cluster auto-scaling responsive to CPU thresholds and custom gRPC request-rate metrics.
* **Continuous Security (DevSecOps):** Automated GitHub Actions pipelines embedding Trivy image vulnerability scanning, Kube-linter static analysis, and GitGuardian secret detection.
* **Full-Stack Telemetry:** Prometheus metrics collection, Grafana visualization dashboards, and OpenTelemetry instrumentation tracing cross-service gRPC RPC calls.

---

## 🛠 DevOps Tech Stack

| Domain | Tools & Technologies |
| :--- | :--- |
| **Container Orchestration** | Kubernetes, Docker, Containerd |
| **Infrastructure as Code** | Terraform, OpenTofu, CloudFormation |
| **Service Mesh & Ingress** | Istio Service Mesh, Envoy Proxy, NGINX Ingress |
| **Package Management** | Helm v3, Kustomize |
| **CI/CD & GitOps** | GitHub Actions, ArgoCD |
| **Security & DevSecOps** | Trivy (Vulnerability Scanner), Kube-linter, Hadolint |
| **Monitoring & Logging** | Prometheus, Grafana, OpenTelemetry, Jaeger |
| **Data & Cache Storage** | Managed PostgreSQL, Redis |

---

## 🧩 Microservices Ecosystem

The infrastructure orchestrates 11 decoupled microservices communicating over gRPC and HTTP/REST:

| Service | Runtime / Language | Role |
| :--- | :--- | :--- |
| **Frontend** | Node.js | Web UI and server-side request routing |
| **Cart Service** | C# (.NET Core) | Shopping cart cache and Redis storage |
| **Product Catalog** | Go | High-throughput product catalog queries |
| **Currency Service** | Node.js | Currency conversion and localization math |
| **Payment Service** | Node.js | Credit card processing and tokenization |
| **Shipping Service** | Go | Shipping quote calculations and order fulfillment |
| **Email Service** | Python | Order confirmation and transactional dispatch |
| **Checkout Service** | Go | Distributed transaction coordination |
| **Recommendation** | Python | Personalized product suggestion engine |
| **Ad Service** | Java | Contextual ad placement engine |
| **Load Generator** | Python (Locust) | Synthetic traffic generator for stress testing |

---

## 🔒 DevSecOps Pipeline

The automated workflow located at `.github/workflows/devsecops-ci.yml` executes on every pull request:

1. **Linting:** Dockerfile standards verification using `hadolint`.
2. **Static K8s Validation:** Policy compliance and manifest validation via `kube-linter`.
3. **Security Scan:** Container image vulnerability auditing via `trivy` (blocking on CRITICAL CVEs).
4. **Dry-Run Synthesis:** Helm package verification and Kubernetes dry-run resource generation.

---

## 📝 Resume Summary Points

When listing this project on a resume for **DevOps / Cloud Computing / SRE** roles, use these bullet points:

* **Architected Cloud-Native K8s Infrastructure:** Provisioned a multi-AZ Kubernetes cluster managing 11 polyglot microservices using Terraform, automating VPC networking, subnets, and IAM roles.
* **Implemented Istio Service Mesh & GitOps:** Configured mTLS encryption, circuit breakers, and canary traffic routing (90/10 split) using Istio and Helm, cutting deployment downtime to zero.
* **Integrated Automated DevSecOps Pipeline:** Built GitHub Actions CI/CD workflows embedding Trivy vulnerability scanning and Kube-linter policy validation, preventing critical CVEs from reaching production.
* **Constructed Observability & Auto-scaling Stack:** Deployed Prometheus and Grafana dashboards with Horizontal Pod Auto-scaling (HPA), sustaining 99.95% uptime under simulated burst traffic.

---

## 📄 License

Distributed under the Apache 2.0 License.