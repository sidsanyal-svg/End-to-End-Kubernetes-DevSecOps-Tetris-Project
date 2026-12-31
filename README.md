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

- A pipeline that works in one environment may fail in another, because tool versions and server settings differ.
- Read the log first: the message usually points to the cause.
- Jenkins tool settings and credentials live on the server, not in the repository.

## Challenges and Fixes

| Error | Cause | Fix |
|---|---|---|
| `package.json` not found, then `index.js` not found | Source files missing or in the wrong folders | Restored the expected React folder structure |
| `Could not parse package.json` | Hidden byte order mark (BOM) in the file | Saved it as UTF-8 without BOM |
| `Cannot find file './styles.css'` | File name did not match the import | Renamed `style.css` to `styles.css` |
| `MalformedURLException` in Dependency-Check | No download URL in the tool installer | Corrected the installer settings in Jenkins |
| Permission denied on the Docker socket | `jenkins` user not in the `docker` group | Added the user to the group and restarted Jenkins |
| Docker client version too old | Jenkins downloaded an outdated client | Removed `toolName` and used the server's Docker |
| SonarQube connection timed out | Jenkins could not reach the configured address | Updated the SonarQube server URL |
| SonarQube installation not found | Server name in the pipeline did not match Jenkins | Used the configured name |
| Invalid image tag, or image not found on push | Wrong variable syntax and mismatched username | Used `${BUILD_NUMBER}` and one Docker Hub username |
| `git push` rejected | The pipeline had pushed new commits | Ran `git pull --rebase` before pushing |

## Note

This is a learning project and is not hardened for production use.

## Acknowledgement

Based on the [End-to-End Kubernetes DevSecOps Tetris Project](https://github.com/AmanPathak-DevOps/End-to-End-Kubernetes-DevSecOps-Tetris-Project) by Aman Pathak.
