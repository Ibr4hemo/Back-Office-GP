# Intelligent Traffic Management Dashboard 
[![CI](https://github.com/Ibr4hemo/Back-Office-GP/actions/workflows/CI.yaml/badge.svg)](https://github.com/Ibr4hemo/Back-Office-GP/actions/workflows/CI.yaml)
> Project for Digital Egypt Pioneers Initiative (DEPI)

* **Instructor:** Eng. Mohamed Rahim
* **Group:** GIZ5_SWD1_S1

## Project Overview

Since cities sometimes struggle to monitor traffic congestion and provide insights for traffic control.

This project delivers a fully automated DevOps and cloud-native pipeline for an Intelligent Traffic Management Dashboard that helps cities monitor traffic congestion, track peak hours, and respond to live traffic alerts. The team owns the entire engineering layer beneath the application — cloud infrastructure provisioning, containerization, CI/CD automation, Kubernetes orchestration, and observability — demonstrating end-to-end modern DevOps practices.

The system is built as a multi-service architecture designed for real-time telemetry ingestion and visualization:

- **Backend:** Python REST API and traffic ingestion service (with Alembic migrations) that processes simulated IoT sensor feeds and CSV traffic logs
- **Frontend:** Interactive web dashboard displaying live congestion levels, peak traffic patterns, and real-time alerts
- **Database:** PostgreSQL 16 for persistent storage of traffic events and telemetry metrics

Everything lives in this monorepo: application source code, Dockerfiles, Terraform AWS infrastructure modules, Kubernetes manifests (targeting k3s), monitoring configurations, and GitHub Actions CI/CD workflows.

## Infographic

![infographic](docs/infographic.jpg)

## Team

| Name | Role | GitHub |
|:------:|:------:|:--------:|
| Ibrahim Ahmed | CI/CD Pipelines | [@ibr4hemo](https://github.com/Ibr4hemo) |
| Youssef Elageal | Monitoring | [@youssefos4ma](https://github.com/youssefos4ma) |
| Ahmed Bahaa | AWS and Terraform | [@Ahmed-Mazen](https://github.com/Ahmed-Mazen) |
| Ahmed Elwakeel | Dockerization of app | [@ahmedelwakeel8](https://github.com/ahmedelwakeel8) |
| Mohamed Tamer | Kubernetes | [@Mohamed393652](https://github.com/Mohamed393652) |

## Deliverables

- **Traffic Data Collection Service:** Dockerized service ingesting CSV logs or simulated IoT sensor streams
- **Traffic Monitoring Web Dashboard:** Real-time UI displaying congestion metrics, peak traffic windows, and active alerts
- **Automated CI/CD Pipeline:** GitHub Actions workflows for linting, schema validation, integration testing, and container image publishing
- **Containerized Microservices:** Production-ready Docker images for backend, frontend, database, and monitoring components
- **Kubernetes Orchestration:** Scalable k3s cluster deployments, services, and isolated namespaces
- **Observability & Alerting:** Prometheus metric scraping and Grafana dashboards for cluster and application health
- **Infrastructure as Code (IaC):** Terraform modules provisioning AWS networking and compute resources

## Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Application & Data** | Python, PostgreSQL 16 |
| **Containers & Orchestration** | Docker, Kubernetes (k3s), GitHub Container Registry (GHCR) |
| **Infrastructure & Config** | AWS, Terraform |
| **CI/CD & Version Control** | Git, GitHub Actions |
| **Monitoring & Observability** | Prometheus, Grafana |

## Architecture
![architecture](docs/architecture.png)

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
├── terraform
│   ├── main.tf
│   ├── vm.tf
│   └── vpc.tf
├── docs
│   ├── app1.png
│   ├── app2.png
│   └── infographic.jpg
└── .github
    └── workflows
        └── CI.yaml
```

## CI/CD

The whole pipeline is one GitHub Actions workflow: [`.github/workflows/CI.yaml`](.github/workflows/CI.yaml).

- **Every pull request to `main`:** CI checks the change. The `CI passed` check must be green (plus one approval) before the PR can be merged.
- **Every push to `main`** (a merged PR): CI runs again, pushes the new images to GHCR, then CD deploys them to the k3s cluster automatically.
- **Re-deploy by hand:** Actions tab → CI/CD → Run workflow (branch `main`).

### Jobs

| Job | What it does |
|:----|:-------------|
| Terraform | `terraform fmt -check` (warning only for now), `terraform validate`, `tflint` |
| Kubernetes manifests | `kubeconform` schema validation of `kubernetes/` and `monitoring/k8s/` |
| Backend (Python) | Installs `requirements.txt`, lints with `ruff` (syntax errors and undefined names), runs the Alembic migrations against a throwaway PostgreSQL 16, then starts the app and checks that `/api/events` answers |
| Docker (backend / frontend / monitoring) | Builds each image. On `main` it also pushes to GHCR as `ghcr.io/ibr4hemo/back-office-gp/<service>:sha-<commit>` and `:latest`. A service is skipped until its `Dockerfile` has a `FROM` line. |
| CI passed | Summary check that fails if any job above failed. Branch protection on `main` requires it. |
| Deploy to k3s | `main` only, runs in the `production` environment. SSHes through the admin EC2 (jump host) to the k3s master, creates the Kubernetes Secrets from GitHub secrets, deploys Postgres, runs the `backend-migrations` Job, then rolls out the backend and frontend with the new `sha-<commit>` image tag. Finally applies the monitoring stack in `monitoring/k8s/` (Prometheus, Grafana, node-exporter, kube-state-metrics) to the `monitoring` namespace. |

After a successful deploy the app is served on the worker node at `http://<worker Elastic IP>:30080`, and the link is shown on the run page. Grafana is on the same IP at port `30300` (user `admin`).

### Deploy settings

Stored in Settings → Secrets and variables → Actions (repository level or the `production` environment). Secrets are hidden after saving; variables are plain values.

| Name | Kind | What it is |
|:-----|:-----|:-----------|
| `SSH_PRIVATE_KEY` | Secret | Private key of the `traffic-managment` EC2 key pair |
| `SSH_KNOWN_HOSTS` | Secret (optional) | Host keys of the admin and master servers (lines must start with their IPs). Without it the deploy trusts the servers on first connect and prints a warning. |
| `POSTGRES_PASSWORD` | Secret | Database password |
| `SECRET_KEY` | Secret | Flask secret key |
| `SYS_MAIL`, `SYS_MAIL_PWD` | Secret (optional) | Gmail address and App Password for email alerts |
| `GRAFANA_ADMIN_PASSWORD` | Secret | Grafana `admin` password; the monitoring step fails without it |
| `ADMIN_HOST` | Variable | Public (Elastic) IP of the admin EC2 |
| `MASTER_HOST` | Variable | Private IP of the k3s master |
| `SSH_USER` | Variable | `ec2-user` (Amazon Linux) |
| `POSTGRES_DB`, `POSTGRES_USER` | Variable | `traffic_db`, `traffic_user` |
| `APP_URL` | Variable (optional) | `http://<worker Elastic IP>:30080`, shown as a link on each deploy |

Passwords are never stored in the repo: the pipeline creates `postgres-secret`, `backend-secret` and `grafana-admin` in the cluster on every deploy. If a server is rebuilt, update `ADMIN_HOST` / `MASTER_HOST` / `SSH_KNOWN_HOSTS`.

Before pushing Terraform changes, run `terraform fmt -recursive` inside `terraform/` so the format check passes.

## Screenshots Gallery

### Application
![app1](docs/app1.png)
![app2](docs/app2.png)

## Contributing

- Create a branch per task: `feature/<short-name>`
- Open a pull request; at least one teammate reviews before merging
- The `CI passed` check must be green before merging
- Never commit directly to `main` (`main` is protected, so direct pushes are rejected)
