# DevOps Deployment

## Technologies
- Docker
- Kubernetes
- AWS EKS
- Amazon ECR
- GitHub Actions
- NGINX Ingress
- TLS/HTTPS

## Architecture
GitHub → GitHub Actions → AWS OIDC → Amazon ECR → AWS EKS → Kubernetes Service → NGINX Ingress → HTTPS

## CI/CD
GitHub Actions builds and pushes a Docker image to Amazon ECR whenever code is pushed to the main branch.

## TLS
HTTPS is configured using NGINX Ingress and a Kubernetes TLS Secret. The current certificate is self-signed for testing.

## Assignment Checklist
- [x] Dockerfile created
- [x] Kubernetes Deployment and Service
- [x] AWS EKS deployment
- [x] GitHub Actions CI/CD
- [x] TLS/HTTPS configured
- [x] Collaborator invitation sent to nyrahul
