# CI/CD Pipeline with Jenkins, SonarQube & Trivy

A production-grade Jenkins declarative pipeline that tests, scans, builds,
and deploys a multi-service application — with code quality gates and
container security scanning built in.

## Pipeline Stages

```
Checkout → Unit Tests → SonarQube Scan → Quality Gate →
Build & Trivy Scan → Push to ECR → Update GitOps Repo → Slack Notify
```

| Stage | What it does |
|---|---|
| **Unit Tests** | Runs `npm test` in parallel across services using a Jenkins matrix build |
| **SonarQube Scan** | Static code analysis for bugs, code smells, vulnerabilities |
| **Quality Gate** | Pipeline auto-aborts if SonarQube quality gate fails (5 min timeout) |
| **Build & Scan** | Builds Docker image per service, then runs **Trivy** to fail the build on CRITICAL/HIGH CVEs before it ever ships |
| **Push to ECR** | Pushes scanned, passing images to AWS ECR (only for `dev`/`staging`/`main`) |
| **Update GitOps Repo** | Bumps the image tag in Helm values — triggers ArgoCD to deploy |
| **Notify** | Posts build status to Slack via webhook |

## What this covers

- **Jenkins** — declarative pipeline syntax, matrix builds for parallel testing
  across multiple services, credentials management, parameterized builds
- **SonarQube** — automated static code analysis wired into the pipeline as a
  hard quality gate (build fails if code quality drops)
- **Trivy** — container image vulnerability scanning; pipeline fails the build
  if CRITICAL/HIGH severity CVEs are found — security shifted left, before
  deployment
- **GitOps pattern** — CI doesn't deploy directly; it updates a Helm values
  file and lets ArgoCD reconcile the actual deployment (see companion K8s repo)

## Why this matters

A real CI/CD pipeline isn't just "build and deploy" — it's a series of gates
that catch bugs, bad code, and security vulnerabilities *before* they reach
production. This pipeline demonstrates that layered approach: tests must pass,
code quality must meet a bar, and images must be free of known critical
vulnerabilities — all automatically, on every commit.

## Tech Stack
Jenkins · SonarQube · Trivy · Docker · AWS ECR · Helm · GitOps · Slack

---
*Part of a larger DevOps portfolio project — see other repos for Docker,
Kubernetes, and Terraform implementations.*
