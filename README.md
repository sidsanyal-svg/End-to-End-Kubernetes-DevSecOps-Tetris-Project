# Tetris on AWS EKS: End-to-End DevSecOps Project

A React Tetris game taken from source code to a running application on Kubernetes, with automated builds, security checks and GitOps deployment.

## Overview

The game is the workload. The focus of this project is the delivery pipeline around it: infrastructure is defined as code, every build is scanned, and deployments are driven by Git.

## Tech Stack

| Area | Tools |
|---|---|
| Application | React |
| Infrastructure | Terraform, AWS (EC2, EKS) |
| CI | Jenkins |
| Code quality and security | SonarQube, OWASP Dependency-Check, Trivy |
| Containers | Docker, Docker Hub |
| CD (GitOps) | Argo CD, Kubernetes |

## How It Works

```mermaid
flowchart LR
    A[GitHub] --> B[Jenkins]
    B --> C[Scans and quality checks]
    C --> D[Docker image]
    D --> E[Docker Hub]
    D --> F[Update manifest in GitHub]
    F --> G[Argo CD]
    G --> H[Amazon EKS]
    E --> H
```

## Project Stages

1. **Provision** the Jenkins server and the EKS cluster with Terraform.
2. **Configure** Jenkins with the required tools, plugins and credentials.
3. **Analyse** the code and its dependencies.
4. **Build** the Docker image, push it to Docker Hub and scan it.
5. **Update** the Kubernetes manifest with the new image tag.
6. **Deploy** automatically through Argo CD.
7. **Release Version 2** of the game through its own pipeline.
8. **Clean up** the AWS resources to avoid ongoing charges.

## Repository Structure

| Folder | Contents |
|---|---|
| `Tetris-V1/`, `Tetris-V2/` | The two versions of the game |
| `Jenkins-Server-TF/` | Terraform for the Jenkins server |
| `EKS-TF/` | Terraform for the EKS cluster |
| `Jenkins-Pipeline-Code/` | Jenkins pipeline definitions |
| `Manifest-file/` | Kubernetes deployment and service |

## Key Learnings

- Building a CI/CD pipeline with security checks included
- Using Git as the source of truth for deployments
- Troubleshooting real issues across Jenkins, Docker, Git and Kubernetes

## Note

This is a learning project and is not hardened for production use.

## Acknowledgement

Based on the [End-to-End Kubernetes DevSecOps Tetris Project](https://github.com/AmanPathak-DevOps/End-to-End-Kubernetes-DevSecOps-Tetris-Project) by Aman Pathak.
