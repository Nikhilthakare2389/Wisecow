# DevOps Deployment Project

## Technology Stack

- **Containerization:** Docker
- **Orchestration:** Kubernetes
- **Cloud Platform:** AWS Elastic Kubernetes Service (EKS)
- **Container Registry:** Amazon Elastic Container Registry (ECR)
- **CI/CD:** GitHub Actions
- **Ingress Controller:** NGINX Ingress
- **Security:** TLS/HTTPS

## Deployment Architecture

The application follows an automated CI/CD workflow for container image creation, publishing, and deployment to a Kubernetes cluster.

**Workflow:**

GitHub → GitHub Actions → AWS OIDC → Amazon ECR → AWS EKS → Kubernetes Service → NGINX Ingress → HTTPS

## CI/CD Pipeline

A GitHub Actions workflow automates the application deployment process whenever changes are pushed to the `main` branch.

The pipeline performs the following steps:

1. Checks out the latest source code.
2. Authenticates with AWS using OpenID Connect (OIDC).
3. Builds the application Docker image.
4. Pushes the image to Amazon ECR.
5. Updates the application deployment on AWS EKS.

## HTTPS Configuration

External application access is configured through the NGINX Ingress Controller with TLS enabled.

A Kubernetes TLS Secret is used to manage the certificate and private key. The current configuration uses a self-signed certificate for testing purposes.

For production environments, a certificate issued by a trusted Certificate Authority is recommended.

## Project Implementation Checklist

- [x] Created a Dockerfile to containerize the application.
- [x] Configured Kubernetes Deployment and Service resources.
- [x] Deployed the application on AWS EKS.
- [x] Implemented an automated CI/CD pipeline using GitHub Actions.
- [x] Configured AWS authentication through OIDC.
- [x] Published container images to Amazon ECR.
- [x] Configured NGINX Ingress for external application access.
- [x] Enabled HTTPS using a Kubernetes TLS Secret.
- [x] Sent a GitHub collaborator invitation to `nyrahul`.

## Notes

The deployment demonstrates containerization, Kubernetes orchestration, cloud infrastructure integration, automated CI/CD, and secure application access over HTTPS.

The TLS certificate is self-signed and intended for testing rather than production use.
