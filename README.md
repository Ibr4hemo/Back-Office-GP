# Intelligent Traffic Management Dashboard 
[![CI](https://github.com/Ibr4hemo/Back-Office-GP/actions/workflows/CI.yaml/badge.svg)](https://github.com/Ibr4hemo/Back-Office-GP/actions/workflows/CI.yaml)
> Project for Digital Egypt Pioneers Initiative (DEPI)

* **Instructor:** Eng. Mohamed Rahim
* **Group:** GIZ5_SWD1_S1

## Problem Addressed

Cities struggle to monitor traffic congestion and provide insights for traffic control.

## Description

Develop a traffic monitoring system that collects simulated traffic data from IoT sensors or CSV logs and displays it in real-time dashboards. Automate deployment, scaling, and monitoring with DevOps tools. Students focus on data collection, automation, CI/CD, containerization, and monitoring, without AI prediction.

## Deliverables

- **Traffic Data Collection Service:** Dockerized service ingesting CSV logs or simulated IoT sensor streams
- **Traffic Monitoring Web Dashboard:** Real-time UI displaying congestion metrics, peak traffic windows, and active alerts
- **Automated CI/CD Pipeline:** GitHub Actions workflows for linting, schema validation, integration testing, and container image publishing
- **Containerized Microservices:** Production-ready Docker images for backend, frontend, database, and monitoring components
- **Kubernetes Orchestration:** Scalable k3s cluster deployments, services, and isolated namespaces
- **Observability & Alerting:** Prometheus metric scraping and Grafana dashboards for cluster and application health
- **Infrastructure as Code (IaC):** Terraform modules provisioning AWS networking and compute resources

## Team

| Name | Role | GitHub |
|:------:|:------:|:--------:|
| Ibrahim Ahmed | CI/CD pipelins | [@ibr4hemo](https://github.com/Ibr4hemo) |
| youssef elageal | Monitoring | [@youssefos4ma](https://github.com/youssefos4ma) |
| Ahmed Bahaa Mazen | AWS and Terraform | [@Ahmed-Mazen](https://github.com/Ahmed-Mazen) |
| Ahmed ELwakeel | Dockerization of app | [@ahmedelwakeel8](https://github.com/ahmedelwakeel8) |
| Mohamed Tamer | Kubernetes | [@Mohamed393652](https://github.com/Mohamed393652) |

## Project Overview

This project delivers a fully automated DevOps and cloud-native pipeline for an Intelligent Traffic Management Dashboard that helps cities monitor traffic congestion, track peak hours, and respond to live traffic alerts. The team owns the entire engineering layer beneath the application — cloud infrastructure provisioning, containerization, CI/CD automation, Kubernetes orchestration, and observability — demonstrating end-to-end modern DevOps practices.

The system is built as a multi-service architecture designed for real-time telemetry ingestion and visualization:

- **Backend:** Python REST API and traffic ingestion service (with Alembic migrations) that processes simulated IoT sensor feeds and CSV traffic logs
- **Frontend:** Interactive web dashboard displaying live congestion levels, peak traffic patterns, and real-time alerts
- **Database:** PostgreSQL 16 for persistent storage of traffic events and telemetry metrics

Everything lives in this monorepo: application source code, Dockerfiles, Terraform AWS infrastructure modules, Kubernetes manifests (targeting k3s), monitoring configurations, and GitHub Actions CI/CD workflows.

## Infographic
![infographic](docs/infographic.jpg)

## Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Application & Data** | Python, PostgreSQL 16 |
| **Containers & Orchestration** | Docker, Kubernetes (k3s), GitHub Container Registry (GHCR) |
| **Infrastructure & Config** | AWS, Terraform |
| **CI/CD & Version Control** | Git, GitHub Actions |
| **Monitoring & Observability** | Prometheus, Grafana |

## Repository Structure

```bash
.
├── backend
│   ├── app/
│   └── Dockerfile
├── frontend
│   ├── static/
│   ├── Dockerfile
│   ├── index.html
│   └── nginx.conf
├── kubernetes
│   ├── deployments/
│   ├── namespace/
│   ├── secrets/
│   ├── services/
│   └── storage/
├── monitoring
│   └── dockerfile
├── terraform
│   ├── main.tf
│   ├── vm.tf
│   └── vpc.tf
└── .github
    └── workflows
        └── CI.yaml
```

## CI/CD

CI runs on GitHub Actions ([`.github/workflows/CI.yaml`](.github/workflows/CI.yaml)) for every pull request to `main` and every push to `main`.

| Job | What it checks |
|:----|:---------------|
| Terraform | `terraform fmt -check`, `terraform validate`, `tflint` |
| Kubernetes manifests | `kubeconform` schema validation of `kubernetes/` |
| Backend (Python) | Installs `requirements.txt`, lints with `ruff` (syntax errors and undefined names), runs the Alembic migrations against a throwaway Postgres 16, then starts the app and checks that `/api/events` answers |
| Docker (backend / frontend / database / monitoring) | Builds each image. On `main` it also pushes to GHCR as `ghcr.io/ibr4hemo/back-office-gp/<service>:sha-<commit>` and `:latest`. A service is skipped until its `Dockerfile` has a `FROM` line. |
| CI passed | Summary check that fails if any job above failed. Branch protection requires it. |

Before pushing Terraform changes, run `terraform fmt -recursive` inside `terraform/` so the format check passes.

CD (deploying new images to the k3s cluster) will be added once the services and Kubernetes manifests exist.

## Getting Started

_Setup instructions will be added once we have something to run._

## Roadmap

- [x] Decide on the project idea
- [x] Define architecture
- [x] Set up repo workflow (branches, PR rules)
- [ ] Build CI/CD pipeline
- [ ] Containerize and deploy
- [ ] Add monitoring
- [ ] Final documentation and presentation

## Contributing

- Create a branch per task: `feature/<short-name>`
- Open a pull request; at least one teammate reviews before merging
- The `CI passed` check must be green before merging
- Never commit directly to `main` (`main` is protected, so direct pushes are rejected)
