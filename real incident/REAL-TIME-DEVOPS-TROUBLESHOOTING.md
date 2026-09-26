# VELGURU Tech

## AWS DevOps • Azure DevOps

### Real-Time DevOps Troubleshooting & Learning Journal

> **Purpose:** This document records the real-time errors, troubleshooting steps, root causes, solutions, Git history, and important interview lessons encountered while building and deploying the VELGURU Tech application across AWS and Azure.

---

# 1. Project Overview

## Application Architecture

```text
                         USER / BROWSER
                               |
                               v
                    +---------------------+
                    | Angular Frontend   |
                    | VELGURU Tech       |
                    +---------------------+
                               |
                               | REST API
                               v
                    +---------------------+
                    | Spring Boot Backend |
                    | Java 17             |
                    +---------------------+
                               |
                               | JDBC
                               v
                    +---------------------+
                    | PostgreSQL Database |
                    +---------------------+
```

## Application Components

```text
Frontend  → Angular
Backend   → Spring Boot
Database  → PostgreSQL
```

## Main APIs

```text
GET  /api/health
GET  /api/appointments
POST /api/appointments
```

## Main DevOps Goal

The application itself is intentionally simple.

The primary objective is to practice enterprise-level:

```text
Git
GitHub
CI/CD
Maven
Testing
SonarQube
Trivy
OWASP
Docker
ECR / ACR
Kubernetes
EKS / AKS
Terraform
AWS
Azure
Monitoring
Logging
Security
Deployment Strategies
Rollback
Production Troubleshooting
```

---

# 2. AWS and Azure Target Architecture

## AWS

```text
GitHub
   |
   v
Jenkins / CI-CD
   |
   v
Docker Build
   |
   v
Amazon ECR
   |
   v
Amazon EKS
   |
   +------------------+
   |                  |
   v                  v
Frontend           Backend
                      |
                      v
                Amazon RDS
                PostgreSQL
```

## Azure

```text
Azure Repos / GitHub
        |
        v
Azure Pipelines
        |
        v
Docker Build
        |
        v
Azure Container Registry
        |
        v
Azure Kubernetes Service
        |
        +------------------+
        |                  |
        v                  v
    Frontend            Backend
                            |
                            v
                  Azure Database
                  for PostgreSQL
```

---

# 3. Git Repository Information

## Repository

```text
https://github.com/rakesh-perala/velguru-project.git
```

## Local Project

```text
~/Azure/velguru-project
```

## Main Branch

```text
main
```

---

# 4. Git Repository Structure

```text
velguru-project/
│
├── frontend/
│
├── backend/
│
├── database/
│
├── docker/
│
├── k8s/
│
├── terraform/
│   ├── aws/
│   └── azure/
│
├── docs/
│
├── .gitignore
├── README.md
└── LICENSE
```

---

# 5. REAL-TIME ISSUE #1

## README.md Created Directly on GitHub

### Situation

The local project already had Git history.

However, README.md was created directly from the GitHub website.

This created a separate commit on the remote repository.

### Local History

```text
f35f9cb
Initial VELGURU Tech application
        |
        v
4316798
Remove build artifacts and add gitignore
```

### GitHub History

```text
932ced2
Create README.md
```

### Problem

The local repository and GitHub repository did not have the same history.

```text
LOCAL                         GITHUB

f35f9cb                       932ced2
   |                              |
4316798                     Create README.md
   |
main
```

Git therefore detected that the remote contained commits that were not present locally.

### Root Cause

README.md was committed directly on GitHub after the local repository had already been initialized and committed.

### Real-Time Lesson

When creating a new GitHub repository for an existing local project, preferably create the GitHub repository without adding an initial README, `.gitignore`, or license if those files already exist locally.

### General Solution

If the remote already contains the README:

```bash
git pull origin main --allow-unrelated-histories
```

Then resolve conflicts if Git reports any.

### Interview Question

**What happens if we create README.md directly on GitHub while the local repository already has commits?**

### Interview Answer

The local and remote repositories can have different Git histories. Git may reject a normal push because the remote contains commits that are not present locally. We can merge the histories using:

```bash
git pull origin main --allow-unrelated-histories
```

---

# 6. REAL-TIME ISSUE #2

## Build Artifacts Accidentally Committed

### Problem

The first Git commit accidentally included:

```text
backend/target/
```

The Maven build generated a JAR file of approximately:

```text
52.78 MB
```

### Why This Is a Problem

Build artifacts should normally be generated by the CI/CD pipeline rather than stored in source control.

```text
Source Code
    |
    v
Git
    |
    v
CI/CD Pipeline
    |
    v
Maven Build
    |
    v
JAR
    |
    v
Docker Image
```

We should not normally do:

```text
Source Code
    +
JAR
    +
target/
    |
    v
Git Repository
```

### Root Cause

The `.gitignore` file was initially empty.

### Solution

Added:

```gitignore
**/target/
```

along with other common exclusions:

```gitignore
# Maven build files
**/target/

# Java
*.class

# Node / Angular
**/node_modules/
**/dist/

# Angular cache
.angular/

# Environment files
.env
.env.*

# IDE files
.idea/
*.iml

# VS Code
.vscode/

# OS files
.DS_Store
Thumbs.db

# Logs
*.log
```

### Important Git Lesson

`.gitignore` does NOT remove a file that has already been committed.

It only prevents Git from tracking it in future.

---

# 7. REAL-TIME ISSUE #3

## Removing Already-Committed Build Artifacts

Because `backend/target/` had already been committed, simply adding:

```text
**/target/
```

to `.gitignore` was not enough.

The unwanted files still existed in Git history.

### Required Action

We used:

```bash
git filter-repo --path backend/target --invert-paths --force
```

### Meaning

```text
--path backend/target
        |
        v
Identify the unwanted path

--invert-paths
        |
        v
Remove that path from Git history
```

### Before

```text
Git History
    |
    +-- backend/
    |     |
    |     +-- target/
    |           |
    |           +-- large JAR
    |
    +-- frontend/
    +-- database/
```

### After

```text
Git History
    |
    +-- backend/
    +-- frontend/
    +-- database/
    +-- docker/
    +-- k8s/
    +-- terraform/
```

### Interview Question

**Why doesn't `.gitignore` remove an already committed file?**

### Interview Answer

`.gitignore` controls whether Git should track files that are not already tracked. If a file was previously committed, we must remove it from tracking and, if necessary, rewrite the Git history to completely remove it from previous commits.

---

# 8. REAL-TIME ISSUE #4

## Why Did We Create a Backup Branch?

Before rewriting Git history, we created:

```bash
git branch backup-before-cleanup
```

### Purpose

`git filter-repo` rewrites Git history.

History rewriting is a potentially destructive operation.

Therefore, we created a safety reference before cleanup.

### Concept

```text
                  main
                   |
                   v
              Git History
                   |
                   |
          +--------+--------+
          |                 |
          v                 v
        main       backup-before-cleanup
          |                 |
          |                 |
          +-----------------+
```

### DevOps Lesson

Before performing destructive Git operations:

```text
1. Check current status
2. Check branches
3. Create backup/reference
4. Perform operation
5. Verify history
6. Verify remote
7. Push carefully
```

### Useful Commands

```bash
git status
git branch
git log --oneline --all --decorate
git remote -v
```

---

# 9. REAL-TIME ISSUE #5

## git-filter-repo Removed origin

After running:

```bash
git filter-repo --path backend/target --invert-paths --force
```

the Git remote named:

```text
origin
```

was removed.

### Why?

`git-filter-repo` can remove the remote as a safety measure after history rewriting, particularly to prevent accidental pushes of rewritten history.

### Error / Symptom

Checking:

```bash
git remote -v
```

did not show the expected GitHub origin.

### Solution

Added the remote again:

```bash
git remote add origin https://github.com/rakesh-perala/velguru-project.git
```

### Interview Lesson

After using `git filter-repo`, always verify:

```bash
git remote -v
```

before attempting to push.

---

# 10. REAL-TIME ISSUE #6

## `stale info` During Force Push

After rewriting Git history, we initially attempted:

```bash
git push --force-with-lease -u origin main
```

Git reported:

```text
stale info
```

### Root Cause

The local remote-tracking information was not current after the history rewrite.

### Solution

First updated the remote information:

```bash
git fetch origin
```

Then pushed again:

```bash
git push --force-with-lease -u origin main
```

### Final Result

```text
+ 6de8ff3...15dc4c6 main -> main (forced update)
branch 'main' set up to track 'origin/main'.
```

### Flow

```text
History Rewrite
      |
      v
Remote Tracking Information Outdated
      |
      v
git push --force-with-lease
      |
      v
stale info
      |
      v
git fetch origin
      |
      v
Updated Remote Information
      |
      v
git push --force-with-lease
      |
      v
SUCCESS
```

---

# 11. REAL-TIME ISSUE #7

## Why `--force-with-lease` Instead of `--force`?

### `--force`

```bash
git push --force
```

Can overwrite the remote branch even when somebody else has pushed new work.

### `--force-with-lease`

```bash
git push --force-with-lease
```

Adds a safety check based on the expected remote state.

### Enterprise Lesson

When history rewriting is genuinely required, prefer:

```bash
git push --force-with-lease
```

rather than blindly using:

```bash
git push --force
```

---

# 12. Git Commit History — Project Milestone

Important Git references from the initial project setup:

```text
f35f9cb
Initial VELGURU Tech application

        |
        v

4316798
Remove build artifacts and add gitignore

        |
        v

932ced2
Create README.md
(Commit created directly on GitHub)

        |
        v

15dc4c6
Merge branch 'main' of GitHub
```

### History Cleanup

```text
backup-before-cleanup
        |
        v
git filter-repo
        |
        v
Remove backend/target
        |
        v
git fetch origin
        |
        v
git push --force-with-lease
```

### Important Note

Git history rewriting can change commit IDs. Therefore, commit IDs should always be verified with:

```bash
git log --oneline --all --decorate
```

rather than assuming old IDs remain unchanged.

---

# 13. Current Git Best Practice

Before committing:

```bash
git status
```

Check changed files:

```bash
git status
```

Review changes:

```bash
git diff
```

Stage:

```bash
git add .
```

Commit:

```bash
git commit -m "Meaningful commit message"
```

Push:

```bash
git push origin main
```

Verify:

```bash
git status
git log --oneline --decorate -5
```

Expected:

```text
working tree clean
```

---

# 14. Git Real-Time Troubleshooting Checklist

```text
Git Problem
    |
    +-- git status
    |
    +-- git branch
    |
    +-- git remote -v
    |
    +-- git log --oneline --all --decorate
    |
    +-- git diff
    |
    +-- Check remote history
    |
    +-- Identify root cause
    |
    +-- Fix
    |
    +-- Verify
    |
    +-- Commit
    |
    +-- Push
```

---

# 15. Application Development Environment

## Operating Environment

```text
Windows 11
      |
      v
WSL2
      |
      v
Ubuntu
```

## Development Tools

```text
Java       → 17
Maven      → 3.9.12
Node.js    → 24.21.0
npm        → 11.19.0
Angular CLI → 22.2.0
Docker     → 29.1.3
Git        → 2.53.0
```

---

# 16. REAL-TIME ISSUE #8

## Java / Maven Environment

### Problem

The backend requires Java 17.

We explicitly configured:

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
```

### Verification

```bash
java -version
mvn -version
```

### Lesson

Always verify the runtime before troubleshooting application build failures.

```text
Code
 |
 v
Java Version
 |
 v
Maven Version
 |
 v
Dependencies
 |
 v
Build
```

---

# 17. REAL-TIME ISSUE #9

## Backend Port 8080 Already in Use

Spring Boot uses:

```text
8080
```

Another Java process was already using the port.

### Symptom

The Spring Boot application could not start because port 8080 was already occupied.

### Diagnosis

Find the process:

```bash
sudo lsof -i :8080
```

or:

```bash
ss -ltnp | grep 8080
```

### Resolution

The old Java process was identified and stopped.

```bash
kill <PID>
```

### Verification

```bash
curl --max-time 5 http://localhost:8080/api/health
```

Result:

```text
VELGURU Backend is UP
```

### Interview Lesson

When an application cannot bind to a port:

```text
Check port
   |
   v
Identify process
   |
   v
Stop old process
   |
   v
Restart application
   |
   v
Verify endpoint
```

---

# 18. PostgreSQL Development Environment

PostgreSQL runs using Docker.

```text
Container:
velguru-postgres

Image:
postgres:17

Database:
velgurudb

Username:
velguru

Port:
5432
```

### Container Architecture

```text
Spring Boot
    |
    | JDBC :5432
    v
PostgreSQL Container
    |
    v
velgurudb
```

---

# 19. REAL-TIME ISSUE #10

## Backend → PostgreSQL Connection

Spring Boot configuration:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME:velgurudb}
    username: ${DB_USERNAME:velguru}
    password: ${DB_PASSWORD:velguru123}
```

### Local Development

```text
DB_HOST=localhost
DB_PORT=5432
```

### Containerized Environment

Later this becomes:

```text
DB_HOST=postgres
```

because Docker Compose services communicate using service names.

### Important Lesson

Inside Docker:

```text
localhost
```

means:

> The current container.

It does NOT automatically mean another container.

Therefore:

```text
Backend Container
      |
      | DB_HOST=postgres
      v
PostgreSQL Container
```

---

# 20. Database Verification

PostgreSQL successfully created:

```sql
appointments
```

Table structure:

```text
id
patient_name
doctor_name
appointment_date
status
```

Test data successfully created:

```json
{
  "id": 1,
  "patientName": "Rakesh",
  "doctorName": "Dr. Kumar",
  "appointmentDate": "2026-09-27",
  "status": "BOOKED"
}
```

### Verified Flow

```text
Angular
   |
   v
Spring Boot
   |
   v
JPA / Hibernate
   |
   v
PostgreSQL
   |
   v
appointments table
```

---

# 21. Frontend → Backend Architecture

Current local development:

```text
Browser
   |
   v
Angular :4200
   |
   v
Spring Boot :8080
   |
   v
PostgreSQL :5432
```

### Important Docker Lesson

The browser's:

```text
localhost
```

and a Docker container's:

```text
localhost
```

are not the same environment.

For Docker deployment, the intended architecture is:

```text
Browser
   |
   v
Nginx / Frontend Container :80
   |
   | /api
   v
Backend Container :8080
   |
   v
PostgreSQL Container :5432
```

This will be implemented during Dockerization.

---

# 22. Future Docker Troubleshooting

Expected Docker troubleshooting areas:

```text
Docker build failure
Dockerfile errors
Wrong build context
Missing files
Large Docker image
Container exits
Port already allocated
Container networking
Frontend → Backend connectivity
Backend → PostgreSQL connectivity
Environment variables
Docker Compose dependency issues
Volume problems
Healthcheck failures
```

---

# 23. Future Kubernetes Troubleshooting

Expected Kubernetes issues:

```text
Pending
CrashLoopBackOff
ImagePullBackOff
ErrImagePull
CreateContainerConfigError
CreateContainerError
OOMKilled
Readiness probe failure
Liveness probe failure
Service connectivity
Ingress 404
Ingress 503
ConfigMap problems
Secret problems
PVC Pending
StorageClass issues
RBAC permission denied
Node taints
Scheduling failures
HPA problems
```

### Kubernetes Troubleshooting Flow

```text
User reports application problem
             |
             v
       kubectl get pods
             |
             v
       kubectl describe pod
             |
             v
       kubectl logs
             |
             v
       Check Service
             |
             v
       Check Ingress
             |
             v
       Check ConfigMap / Secret
             |
             v
       Check Node / Network
             |
             v
          Fix
             |
             v
          Verify
```

---

# 24. Future AWS Troubleshooting

```text
IAM
VPC
Subnet
Route Table
Internet Gateway
NAT Gateway
Security Groups
ECR
EKS
Load Balancer
RDS
CloudWatch
Secrets Manager
```

### AWS Troubleshooting Pattern

```text
Application
    |
    v
Kubernetes
    |
    v
AWS Service
    |
    v
IAM / Network / Security
    |
    v
Logs
    |
    v
Root Cause
    |
    v
Fix
```

---

# 25. Future Azure Troubleshooting

```text
Resource Group
VNet
Subnet
NSG
ACR
AKS
Load Balancer
Azure Database for PostgreSQL
Key Vault
Azure Monitor
Log Analytics
```

---

# 26. Future Terraform Troubleshooting

Expected issues:

```text
terraform init failure
Provider version problems
Authentication errors
State lock
State corruption
Resource already exists
Dependency issues
Variable errors
Output errors
Module issues
Plan failure
Apply failure
Destroy issues
AWS provider errors
Azure provider errors
```

### Terraform Flow

```text
Terraform Code
      |
      v
terraform init
      |
      v
terraform validate
      |
      v
terraform plan
      |
      v
Review
      |
      v
terraform apply
      |
      v
Cloud Infrastructure
```

---

# 27. Future CI/CD Troubleshooting

## Jenkins

```text
Git Checkout
     |
     v
Maven Build
     |
     v
Unit Tests
     |
     v
SonarQube
     |
     v
Security Scan
     |
     v
Docker Build
     |
     v
ECR Push
     |
     v
EKS Deployment
     |
     v
Smoke Test
```

## Azure Pipelines

```text
Checkout
   |
   v
Build
   |
   v
Test
   |
   v
Sonar / Security
   |
   v
Docker Build
   |
   v
ACR Push
   |
   v
AKS Deployment
   |
   v
Validation
```

---

# 28. Future DevSecOps Troubleshooting

Tools planned:

```text
SonarQube
Trivy
OWASP Dependency Check
OWASP ZAP
```

### Security Pipeline

```text
Developer
    |
    v
Git
    |
    v
Build
    |
    v
Unit Test
    |
    v
SonarQube
    |
    v
Dependency Scan
    |
    v
Trivy
    |
    v
Docker Image
    |
    v
Registry
    |
    v
Kubernetes
```

---

# 29. Future Monitoring Troubleshooting

## AWS

```text
Application
    |
    v
Prometheus
    |
    v
Grafana

AWS Infrastructure
    |
    v
CloudWatch
```

## Azure

```text
Application
    |
    v
Prometheus
    |
    v
Grafana

Azure Infrastructure
    |
    v
Azure Monitor
    |
    v
Log Analytics
```

## Logging

```text
Applications
     |
     v
Loki
     |
     v
Grafana
```

---

# 30. Standard Troubleshooting Method

Every future real-time issue should be documented using this format.

```text
## ISSUE #XX — <Problem Name>

### Date
<date>

### Environment
AWS / Azure / Local / Docker / Kubernetes / Jenkins

### Error / Symptom

<exact error>

### Impact

<what stopped working>

### Root Cause

<actual reason>

### Diagnosis

<commands used>

### Solution

<commands/actions used>

### Verification

<how we confirmed the fix>

### Before

<architecture/state before fix>

### After

<architecture/state after fix>

### Git Commit

<commit ID>

### Interview Question

<question>

### Interview Answer

<simple professional answer>

### Key Lesson

<important takeaway>
```

---

# 31. Golden DevOps Troubleshooting Rule

```text
Don't Guess
    |
    v
Observe
    |
    v
Collect Evidence
    |
    v
Check Logs
    |
    v
Check Configuration
    |
    v
Identify Root Cause
    |
    v
Apply Minimal Fix
    |
    v
Verify
    |
    v
Document
```

---

# 32. Project DevOps Journey

```text
                    VELGURU TECH
                         |
                         v
                  Application Code
                         |
                         v
                    Git / GitHub
                         |
                         v
                    Maven Build
                         |
                         v
                       Test
                         |
                         v
                    SonarQube
                         |
                         v
                Security Scanning
                         |
                         v
                       Docker
                         |
              +----------+----------+
              |                     |
              v                     v
             AWS                  Azure
              |                     |
              v                     v
             ECR                   ACR
              |                     |
              v                     v
             EKS                   AKS
              |                     |
              v                     v
             RDS            Azure PostgreSQL
              |                     |
              +----------+----------+
                         |
                         v
                  Monitoring
                         |
                         v
               Production Support
```

---

# 33. Current Status

```text
[✓] Project repository created
[✓] Git initialized
[✓] Angular frontend created
[✓] Spring Boot backend created
[✓] PostgreSQL configured
[✓] REST APIs created
[✓] Application tested locally
[✓] GitHub repository connected
[✓] README/history issue documented
[✓] .gitignore added
[✓] Build artifacts identified
[✓] Git history cleaned
[✓] Remote reconnected
[✓] git fetch completed
[✓] force-with-lease push completed
[✓] GitHub history cleaned

[ ] Dockerization
[ ] Docker Compose
[ ] Container networking
[ ] Jenkins CI/CD
[ ] SonarQube
[ ] Trivy
[ ] OWASP
[ ] ECR
[ ] ACR
[ ] Kubernetes
[ ] EKS
[ ] AKS
[ ] Terraform AWS
[ ] Terraform Azure
[ ] RDS
[ ] Azure PostgreSQL
[ ] Ingress
[ ] Secrets Management
[ ] HPA
[ ] Monitoring
[ ] Logging
[ ] Blue-Green
[ ] Canary
[ ] Rollback
[ ] Production Troubleshooting
```

---

# 34. Final Goal

The final project should demonstrate that a simple application can be operated using enterprise DevOps practices across both AWS and Azure.

```text
                    SIMPLE APPLICATION
                           |
                           v
                    ENTERPRISE DEVOPS
                           |
        +------------------+------------------+
        |                  |                  |
        v                  v                  v
       AWS               AZURE             LOCAL
        |                  |                  |
       EKS                AKS              Docker
        |                  |                  |
       ECR                ACR              Compose
        |                  |                  |
       RDS              PostgreSQL        PostgreSQL
        |                  |                  |
        +------------------+------------------+
                           |
                           v
                    DEVSECOPS + SRE
                           |
                           v
              Monitor • Troubleshoot
              Secure • Deploy • Rollback
```

> **Core interview statement:**
>
> "My primary responsibility was DevOps automation and deployment. I worked closely with developers during build and deployment issues. I worked on CI/CD, Docker, Kubernetes, Terraform, cloud infrastructure, security scanning, monitoring, logging, deployment strategies and production troubleshooting."

---

# 35. Continuous Update Rule

From this point forward, every genuine error we encounter during the VELGURU Tech project should be added to this **same file**.

For every issue we will capture:

```text
Actual Error
     +
Root Cause
     +
Commands Used
     +
Troubleshooting Process
     +
Solution
     +
Verification
     +
Architecture Flow
     +
Git Commit ID
     +
Interview Question
     +
Interview Answer
```

This document is therefore both:

1. **Real-time project troubleshooting history**
2. **AWS + Azure DevOps interview preparation**
