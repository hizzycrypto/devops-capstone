![CI Pipeline](https://github.com/hizzycrypto/devops-capstone/actions/workflows/ci.yml/badge.svg)

# DevOps Capstone Project

End-to-end DevOps project demonstrating:
- Containerized Python Flask app with health and Prometheus metrics
- Docker
- Terraform (IaC)
- Kubernetes (kind / EKS)
- CI/CD (Jenkins / GitHub Actions)
- Monitoring (Prometheus + Grafana)

## App Endpoints
- `/` — home
- `/health` — health check
- `/metrics` — Prometheus metrics

## Local Run
```bash
cd app
docker build -t devops-capstone-app:latest .
docker run -d --name capstone-test -p 5000:5000 devops-capstone-app:latest
curl http://localhost:5000/
curl http://localhost:5000/health
curl http://localhost:5000/metrics

## Monitoring

Prometheus + Grafana stack runs locally via Docker Compose in `monitoring/`.

### Start monitoring stack
```bash
cd monitoring
docker compose up -d
