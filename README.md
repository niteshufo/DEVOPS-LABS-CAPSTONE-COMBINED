# DevOps Labs & Capstone

A collection of four hands-on DevOps labs and a standalone GradeOps capstone. The labs follow a taskboard service as it moves from basic CI through containerization, Kubernetes, observability, security, and advanced deployment strategies.

## Contents

| Project | Focus |
|---|---|
| [Lab 1](Lab-1/README.md) | DevOps foundations, Git, Jenkins CI/CD, testing, Docker packaging, and deployment |
| [Lab 2](Lab-2/README.md) | Docker, Redis, Docker Compose, Kubernetes, storage, networking, and rollout management |
| [Lab 3](Lab-3/README.md) | Ansible, Terraform, Prometheus, Grafana, centralized logging, feature flags, and DevSecOps |
| [Lab 4](Lab-4/README.md) | Kubernetes blue-green and canary deployments, Argo CD GitOps, Vault secrets, and disaster-recovery drills |
| [GradeOps capstone](Capstone/gradeops/README.md) | Go-based SGPA API with CI/CD, Kubernetes blue-green releases, Terraform, Prometheus, and Loki |

Each lab has its own README with its project layout, setup instructions, and runbook. The projects are independent; follow the README for the lab you want to run rather than expecting a single root-level setup command.

## Clone

The GradeOps capstone is maintained in its own GitHub repository and included here as a submodule. Clone with submodules enabled to fetch it:

```bash
git clone --recurse-submodules https://github.com/niteshufo/DEVOPS-LABS-CAPSTONE-COMBINED.git
cd DEVOPS-LABS-CAPSTONE-COMBINED
```

If you already cloned without submodules:

```bash
git submodule update --init --recursive
```

## Prerequisites

Requirements vary by lab. Common tools include:

- Git and Python 3
- Docker and Docker Compose
- For Kubernetes exercises: `kubectl` and Minikube; some exercises also use kind, Argo CD, Argo Rollouts, or Velero
- For infrastructure and automation exercises: Terraform, Ansible, and Bash

On Windows, use WSL2 for the Bash-based scripts and Linux-oriented tooling. Check each lab's README for its exact prerequisites and configuration.

## Suggested order

1. Complete Lab 1 to get familiar with the taskboard app and CI/CD basics.
2. Continue with Lab 2 for containers and Kubernetes.
3. Use Lab 3 for infrastructure automation, observability, and security tooling.
4. Finish with Lab 4 for production-style release strategies, GitOps, secrets, and recovery.
5. Explore GradeOps as a separate capstone project.

## Important

Some deployment exercises require your own local cluster, GitHub configuration, secrets, or cloud/container registry access. Review the relevant runbook before running them, and use your own credentials and environment-specific values.
