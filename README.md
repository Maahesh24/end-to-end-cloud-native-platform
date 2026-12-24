# 🚀 End-to-End Cloud-Native Platform

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

> 🏷️ **GitOps Learning Project** — the capstone of my DevOps learning series. Starter code only: no secrets, CI builds but never pushes or deploys.

One repo that ties the whole journey together: **app → container → CI → Kubernetes → GitOps**, with monitoring hooks and safe defaults at every layer.

## ✨ What's inside
- 🐍 **App** — dependency-free Python HTTP service with `/health` and `/metrics`-style endpoints
- 🐳 **Container** — slim, non-root Dockerfile + Compose for local runs
- ✅ **CI** — GitHub Actions builds and smoke-tests the image (no registry push, no deploy)
- ☸️ **Kubernetes + GitOps** — manifests designed to be synced by Argo CD (see my `gitops-kubernetes-deployment` repo)
- 🔐 **Safe by default** — no credentials anywhere; config via environment variables

## 🏗️ Platform flow
```mermaid
flowchart LR
    Dev[Developer] -->|git push| GH[GitHub]
    GH --> CI[GitHub Actions<br/>build + smoke test]
    GH -->|manifests| Argo[Argo CD]
    Argo -->|sync| K8s[Kubernetes]
    K8s --> App[App pods]
    App --> Mon[Health / metrics]
```

## 🚀 Quick start
```bash
docker compose up --build
curl http://localhost:8000/health
# {"status": "ok"}
docker compose down
```

## 📁 Project structure
```text
.
├── app/main.py               # Python service (stdlib only)
├── Dockerfile
├── docker-compose.yml
└── .github/workflows/ci.yml  # build + smoke test only
```

## 🧭 Learning series
This platform builds on: `automated-server-setup-monitoring` · `dockerize-fullstack-application` · `ansible-configuration-management` · `gitops-kubernetes-deployment`

## 🗺️ Roadmap
- [ ] Prometheus + Grafana dashboards
- [ ] Terraform module for a lab cluster
- [ ] Helm chart + Argo CD app-of-apps

---
Built by [Mahesh Potdar (@Maahesh24)](https://github.com/Maahesh24) · ⭐ Star if it helps your DevOps journey!
