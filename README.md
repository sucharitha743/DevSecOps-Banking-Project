DevSecOps Banking Application

Project Overview:

This project demonstrates an end-to-end DevSecOps implementation for a Python Flask-based Banking Application.

The project integrates application containerization, automated CI/CD, security scanning, Kubernetes deployment, horizontal pod autoscaling, and monitoring using Prometheus and Grafana.

The objective is to implement security throughout the software delivery lifecycle while automating application build, validation, deployment, and monitoring.

Key Features:

Python Flask Banking Application
Docker containerization
GitHub Actions CI/CD automation
Gitleaks secret detection
Trivy container vulnerability scanning
GitHub Container Registry (GHCR) image publishing
Kubernetes deployment using Kind
Readiness and liveness probes
CPU and memory resource requests and limits
Horizontal Pod Autoscaling (HPA)
Prometheus metrics collection
Grafana monitoring dashboards


## Architecture

```text
Developer
   |
   v
GitHub Repository
   |
   v
GitHub Actions CI/CD
   |
   +---- Gitleaks (Secret Scanning)
   |
   +---- Docker Build
   |
   +---- Trivy (Image Vulnerability Scanning)
   |
   v
GitHub Container Registry (GHCR)
   |
   v
Kubernetes (Kind Cluster)
   |
   +---- Banking Application
   |
   +---- Service (NodePort)
   |
   +---- Readiness and Liveness Probes
   |
   +---- Horizontal Pod Autoscaler
   |
   v
Prometheus
   |
   v
Grafana Dashboards
```

### Application Flow

1. Developer pushes code to GitHub.
2. GitHub Actions triggers the CI/CD workflow.
3. Gitleaks scans the repository for exposed secrets.
4. Docker builds the application image.
5. Trivy scans the image for vulnerabilities.
6. The image is published to GHCR.
7. Kubernetes deploys the application using the published image.
8. HPA automatically scales replicas based on CPU utilization.
9. Prometheus collects metrics and Grafana visualizes them.

## Technologies Used

| Category | Tools |
|---|---|
| Application | Python, Flask |
| Version Control | Git, GitHub |
| CI/CD | GitHub Actions |
| Containerization | Docker |
| Container Registry | GitHub Container Registry (GHCR) |
| Secret Scanning | Gitleaks |
| Vulnerability Scanning | Trivy |
| Container Orchestration | Kubernetes, Kind |
| Package Management | Helm |
| Autoscaling | Kubernetes HPA |
| Metrics Collection | Prometheus |
| Monitoring & Visualization | Grafana |
| Local Environment | Windows, PowerShell, Docker Desktop, VS Code |

## Project Environment

- Local Kubernetes cluster: Kind
- Application namespace: default
- Monitoring namespace: monitoring
- Application port: 5000
- Prometheus port: 9090
- Grafana port: 3000

## CI/CD Pipeline

The project uses GitHub Actions with a self-hosted Windows runner to automate the application delivery process.

### Pipeline Stages

1. **Source Checkout:** Retrieves the latest application code from GitHub.
2. **Secret Scanning:** Gitleaks scans the repository for accidentally committed secrets.
3. **Docker Build:** Builds the Banking Application container image.
4. **Vulnerability Scanning:** Trivy scans the Docker image for HIGH and CRITICAL vulnerabilities, ignoring unfixed vulnerabilities.
5. **Image Publishing:** Pushes the validated image to GitHub Container Registry (GHCR).
6. **Kubernetes Deployment:** Updates the application deployment with the new image.
7. **Rollout Verification:** Checks whether the Kubernetes deployment completes successfully.
8. **HPA Configuration:** Applies the Horizontal Pod Autoscaler configuration.

### CI/CD Trigger

- Push events to the main branch.
- Pull requests targeting the main branch.

Image publishing and deployment are performed for push events, not pull requests.

### Security Gates

- Gitleaks: Detects exposed credentials and secrets.
- Trivy: Blocks the pipeline when matching HIGH or CRITICAL vulnerabilities are found under the configured `--ignore-unfixed` policy.

## Docker Containerization:

The Flask Banking Application is packaged into a Docker image to provide a consistent runtime environment.

Base image: Python 3.12 Slim
Application port: 5000
Dependencies installed using requirements.txt
Docker image published to GHCR using the Git commit SHA as its tag.
Kubernetes Deployment
The application is deployed on a local Kubernetes cluster created using Kind.
Kubernetes Features Implemented
Deployment with one initial replica.
NodePort service for application access.
Readiness probe using /health.
Liveness probe using /health.
CPU and memory resource requests and limits.
Resource Configuration:

Resource: CPU,Memory
Request:100m,128Mi
Limit:500m,256Mi

## Horizontal Pod Autoscaling (HPA)

HPA automatically adjusts the number of application replicas based on CPU utilization.

Minimum replicas: 1
Maximum replicas: 5
Target CPU utilization: 50%

Autoscaling was tested using a load generator, successfully scaling the application from 1 to 5 replicas.

## Monitoring and Observability

The project uses Prometheus and Grafana to monitor Kubernetes and application resource utilization.

### Prometheus

- Installed using Helm.
- Collects Kubernetes and container metrics.
- Metrics verified using PromQL.
- Target health verified using the `up` query.

### Grafana

- Installed using Helm.
- Configured Prometheus as its data source.
- Imported a Kubernetes monitoring dashboard.
- Created custom panels for Banking Application CPU and memory usage.

### Monitoring Metrics

- Container CPU utilization.
- Container memory usage.
- Kubernetes node CPU and memory.
- Pod and deployment health.

### Monitoring Access

| Component | Local URL |
| Banking Application | http://localhost:5000 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

Local access is provided through Kubernetes port-forwarding.

## Setup and Deployment

### Prerequisites

Install the following tools:

- Git
- Python
- Docker Desktop
- kubectl
- Kind
- Helm
- Trivy
- Gitleaks

### Step 1: Clone the Repository

```powershell
git clone https://github.com/sucharitha743/DevSecOps-Banking-Project.git
cd DevSecOps-Banking-Project
```

### Step 2: Build the Docker Image

```powershell
docker build -t banking-app:latest .
```

### Step 3: Create a Kind Cluster

```powershell
kind create cluster --name devsecops-lab
```

### Step 4: Deploy the Application

```powershell
kubectl apply -f k8s/deployment.yml
```

### Step 5: Verify Deployment

```powershell
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get hpa
```

### Step 6: Access the Application

```powershell
kubectl port-forward service/banking-app 5000:5000
```

Open http://localhost:5000 in your browser.

### Step 7: Access Monitoring

Use Kubernetes port-forwarding to access Prometheus and Grafana locally.

### Project Repository

GitHub: https://github.com/sucharitha743/DevSecOps-Banking-Project

## Project Screenshots

### GitHub Actions CI/CD Pipeline
![GitHub Actions Pipeline](screenshots/github-actions-pipeline.png)

### Kubernetes Deployment and HPA
![Kubernetes Status](screenshots/kubernetes-status.png)

### Grafana Monitoring Dashboard
![Grafana Dashboard](screenshots/grafana-dashboard.png)