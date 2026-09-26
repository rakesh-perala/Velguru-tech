# 🔷 VELGURU Tech

## Azure DevOps — Enterprise Real-Time Project

**Azure DevOps • Azure Cloud • CI/CD • Docker • ACR • AKS • Terraform • DevSecOps • Monitoring**

> **Learn • Practice • Troubleshoot • Build • Deploy**

---

# 🏥 Project: Hospital Appointment Management System

This project is designed to understand how an **enterprise Azure DevOps project** works from developer code commit to production deployment.

The project is intentionally designed for engineers who already understand:

* Linux
* Git/GitHub
* Jenkins
* Docker
* Kubernetes
* Terraform
* Ansible
* Prometheus
* Grafana
* DevOps CI/CD

The goal is **not to relearn DevOps basics**.

The goal is to understand:

> **How the same enterprise DevOps concepts are implemented using Microsoft Azure and Azure DevOps.**

---

# 📌 1. Enterprise Project Architecture

```text
                         DEVELOPERS
                              |
                              v
                    +-------------------+
                    |   Azure Boards    |
                    | User Stories      |
                    | Tasks / Bugs      |
                    +---------+---------+
                              |
                              v
                    +-------------------+
                    |   Azure Repos     |
                    |       Git         |
                    +---------+---------+
                              |
                         Pull Request
                              |
                              v
                    +-------------------+
                    | Branch Policies   |
                    | Code Review       |
                    | Build Validation  |
                    +---------+---------+
                              |
                              v
                    +-------------------+
                    | Azure Pipelines   |
                    |       CI          |
                    +---------+---------+
                              |
             +----------------+----------------+
             |                |                |
             v                v                v
          Maven            SonarQube        Security
          Build            Code Quality       Scan
             |                |                |
             +----------------+----------------+
                              |
                              v
                         Docker Build
                              |
                              v
                    +-------------------+
                    |       ACR         |
                    | Azure Container    |
                    | Registry           |
                    +---------+---------+
                              |
                              v
                    +-------------------+
                    |       AKS         |
                    | Azure Kubernetes  |
                    | Service           |
                    +---------+---------+
                              |
              +---------------+---------------+
              |               |               |
              v               v               v
             DEV             QA             UAT
                                              |
                                           Approval
                                              |
                                              v
                                            PROD
                                              |
                                              v
                                    Azure Monitor
                                    Log Analytics
                                    App Insights
```

---

# 📌 2. Azure DevOps Organization

Azure DevOps starts with an **Organization**.

Example:

```text
VELGURU-Tech
```

Conceptually:

```text
VELGURU-Tech
     |
     +---- Project 1
     |
     +---- Project 2
     |
     +---- Project 3
```

Our project:

```text
VELGURU-Tech
      |
      └── VELGURU-HOSPITAL
```

---

# 📌 3. Azure DevOps Project

Create:

```text
Project Name:

VELGURU-HOSPITAL
```

Description:

```text
Enterprise Hospital Appointment Management System
```

Visibility:

```text
Private
```

Version control:

```text
Git
```

Process:

```text
Agile
```

The project becomes the main workspace for our application development and DevOps activities.

---

# 📌 4. Azure DevOps Project Structure

```text
VELGURU-HOSPITAL
│
├── Boards
│
├── Repos
│
├── Pipelines
│
├── Test Plans
│
└── Artifacts
```

### Boards

Used for:

```text
Epic
Feature
User Story
Task
Bug
```

Example:

```text
Epic:
Hospital Application

Feature:
Appointment Management

User Story:
Patient should be able to book an appointment

Tasks:
- Create appointment API
- Create database table
- Write unit tests
- Update frontend
```

---

# 📌 5. Azure Repos

Create repository:

```text
hospital-backend
```

Example structure:

```text
hospital-backend/
│
├── src/
│
├── pom.xml
│
├── Dockerfile
│
├── azure-pipelines.yml
│
├── k8s/
│   ├── namespace.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
│
├── terraform/
│   ├── providers.tf
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars
│
└── README.md
```

---

# 📌 6. Git Branching Strategy

We don't allow developers to directly push production code to `main`.

Example:

```text
main
 |
 +-- feature/appointment-booking
 |
 +-- feature/patient-registration
 |
 +-- feature/doctor-management
 |
 +-- bugfix/appointment-timezone
```

Developer workflow:

```text
Developer
    |
    v
Feature Branch
    |
    v
Code Changes
    |
    v
Commit
    |
    v
Push
    |
    v
Pull Request
    |
    v
Code Review
    |
    v
Pipeline Validation
    |
    v
Merge
    |
    v
main
```

---

# 📌 7. Git Commands

Create feature branch:

```bash
git checkout -b feature/appointment-booking
```

Check status:

```bash
git status
```

Add files:

```bash
git add .
```

Commit:

```bash
git commit -m "Added appointment booking feature"
```

Push:

```bash
git push origin feature/appointment-booking
```

Then create Pull Request.

---

# 📌 8. Pull Request

Example:

```text
Source:

feature/appointment-booking

Target:

main
```

PR validation should check:

```text
✓ Code review
✓ Build
✓ Unit tests
✓ Code quality
✓ Security checks
```

Enterprise flow:

```text
Feature Branch
      |
      v
Pull Request
      |
      +---- Reviewer 1
      |
      +---- Reviewer 2
      |
      +---- CI Validation
      |
      v
Approved
      |
      v
Merge to main
```

---

# 📌 9. Branch Policies

Enterprise branch protection can require:

```text
Minimum reviewers
Build validation
Comment resolution
No direct push
Required status checks
```

The objective is:

```text
Developer
   |
Feature Branch
   |
Pull Request
   |
Validation
   |
Approval
   |
main
```

---

# 📌 10. Azure Pipelines

Azure Pipelines is our CI/CD engine.

AWS/Jenkins equivalent:

```text
Jenkins
   |
   v
Jenkinsfile
```

Azure:

```text
Azure Pipelines
   |
   v
azure-pipelines.yml
```

---

# 📌 11. First Azure Pipeline

Basic structure:

```yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:

- script: |
    echo "Starting Azure DevOps Pipeline"
  displayName: "Hello Azure DevOps"
```

Pipeline flow:

```text
Git Push
   |
   v
Azure Pipeline
   |
   v
Agent
   |
   v
Execute Steps
   |
   v
Pipeline Result
```

---

# 📌 12. Azure Pipeline Concepts

Understand these properly:

```text
Pipeline
 |
 +-- Stage
      |
      +-- Job
           |
           +-- Step
                |
                +-- Task
```

Example:

```text
Pipeline
│
├── CI Stage
│   ├── Build Job
│   ├── Test Job
│   └── Security Job
│
└── CD Stage
    ├── DEV Deployment
    ├── QA Deployment
    ├── UAT Deployment
    └── PROD Deployment
```

---

# 📌 13. Build Stage

For our Spring Boot application:

```text
Checkout
   |
Install Java
   |
Maven Build
   |
Unit Tests
   |
Package
```

Example:

```bash
mvn clean package
```

Output:

```text
target/
   |
   └── hospital-backend.jar
```

---

# 📌 14. Code Quality

After the build:

```text
Maven
  |
  v
SonarQube
```

SonarQube checks:

```text
Code Bugs
Vulnerabilities
Code Smells
Duplications
Coverage
```

Enterprise pipeline:

```text
Build
  |
  v
Unit Test
  |
  v
SonarQube
  |
  v
Quality Gate
```

---

# 📌 15. Security Scanning

Add security tools such as:

```text
Trivy
SonarQube
Secret Scanning
Dependency Scanning
```

Example:

```text
Source Code
     |
     v
Dependency Scan
     |
     v
SonarQube
     |
     v
Docker Build
     |
     v
Trivy Image Scan
```

---

# 📌 16. Docker

Build the application image:

```bash
docker build -t hospital-backend:105 .
```

Better enterprise tagging:

```text
hospital-backend:105
```

instead of relying only on:

```text
hospital-backend:latest
```

Pipeline:

```text
Spring Boot
     |
     v
Docker Build
     |
     v
hospital-backend:105
```

---

# 📌 17. Azure Container Registry — ACR

ACR is Azure's private container registry.

AWS equivalent:

```text
Amazon ECR
```

Azure:

```text
Azure Container Registry
```

Flow:

```text
Azure Pipeline
      |
      v
Docker Build
      |
      v
Docker Image
      |
      v
ACR
      |
      └── hospital-backend:105
```

---

# 📌 18. AKS

AKS means:

> Azure Kubernetes Service

AWS equivalent:

```text
EKS
```

Our deployment:

```text
                    AKS Cluster
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
       DEV NS       QA NS          PROD NS
          |             |             |
        Pods           Pods           Pods
```

Application components:

```text
Namespace
   |
   ├── Deployment
   |
   ├── Pods
   |
   ├── Service
   |
   ├── ConfigMap
   |
   ├── Secret
   |
   └── Ingress
```

---

# 📌 19. ACR → AKS

Production flow:

```text
Azure Repos
     |
     v
Azure Pipeline
     |
     v
Docker Build
     |
     v
ACR
     |
     v
AKS
     |
     v
Pods
```

AKS pulls:

```text
ACR/hospital-backend:105
```

and deploys it.

---

# 📌 20. Kubernetes Deployment

Example:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: hospital-backend

spec:
  replicas: 3

  selector:
    matchLabels:
      app: hospital-backend

  template:
    metadata:
      labels:
        app: hospital-backend

    spec:
      containers:
      - name: hospital-backend
        image: ACR_NAME.azurecr.io/hospital-backend:105

        ports:
        - containerPort: 8080
```

---

# 📌 21. Service

```yaml
apiVersion: v1
kind: Service

metadata:
  name: hospital-backend

spec:
  selector:
    app: hospital-backend

  ports:
  - port: 80
    targetPort: 8080

  type: ClusterIP
```

---

# 📌 22. Ingress

External traffic:

```text
Internet
   |
   v
Load Balancer / Application Gateway
   |
   v
Ingress
   |
   v
Service
   |
   v
Pods
```

Example:

```text
https://hospital.example.com/api/appointments
```

---

# 📌 23. CI/CD Environment Strategy

Our enterprise environments:

```text
DEV
 |
 v
QA
 |
 v
UAT
 |
 v
PROD
```

Deployment:

```text
Build 105
   |
   v
DEV
   |
   v
Automated Tests
   |
   v
QA
   |
   v
QA Approval
   |
   v
UAT
   |
   v
Business Approval
   |
   v
PROD
```

---

# 📌 24. Multi-Stage Pipeline

Conceptually:

```yaml
stages:

- stage: Build
  jobs:
  - job: Build

- stage: Deploy_DEV
  dependsOn: Build

- stage: Deploy_QA
  dependsOn: Deploy_DEV

- stage: Deploy_UAT
  dependsOn: Deploy_QA

- stage: Deploy_PROD
  dependsOn: Deploy_UAT
```

Enterprise production deployment should include appropriate approvals/checks and access controls.

---

# 📌 25. Terraform on Azure

We will not manually create the entire environment.

Terraform will manage:

```text
Resource Group
VNet
Subnets
NSGs
ACR
AKS
Key Vault
Azure SQL
Monitoring
```

Architecture:

```text
Terraform
    |
    +---- Network
    |
    +---- ACR
    |
    +---- AKS
    |
    +---- Key Vault
    |
    +---- Database
    |
    └---- Monitoring
```

---

# 📌 26. Terraform Project Structure

```text
terraform/
│
├── providers.tf
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
└── modules/
    ├── network/
    ├── aks/
    ├── acr/
    ├── keyvault/
    └── database/
```

---

# 📌 27. Terraform Pipeline

```text
Developer
    |
    v
Terraform Code
    |
    v
Pull Request
    |
    v
terraform fmt
    |
    v
terraform validate
    |
    v
terraform plan
    |
    v
Approval
    |
    v
terraform apply
```

---

# 📌 28. Terraform State

Enterprise Terraform requires proper state management.

Important concepts:

```text
Terraform State
State Locking
Remote Backend
State Security
State Recovery
Drift Detection
```

Never treat Terraform state as an ordinary local file in a production enterprise setup.

---

# 📌 29. Azure Key Vault

Never store secrets directly in:

```text
Git
YAML
Dockerfile
Terraform variables committed to Git
Application source code
```

Instead:

```text
                 Azure Key Vault
                       |
          +------------+------------+
          |            |            |
       DB Password   API Key     Certificates
```

Application/pipeline retrieves required secrets securely.

---

# 📌 30. Database

Example:

```text
Spring Boot
     |
     v
Azure SQL
```

Application configuration should reference secure secret storage rather than hard-coded credentials.

---

# 📌 31. Monitoring

After production deployment:

```text
AKS
 |
 +---- Container Metrics
 |
 +---- Application Logs
 |
 +---- Kubernetes Logs
 |
 v
Azure Monitor
 |
 +---- Log Analytics
 |
 └---- Application Insights
```

Monitor:

```text
CPU
Memory
Pod Count
Restart Count
HTTP Errors
Response Time
Application Exceptions
Node Health
```

---

# 📌 32. Real-Time Troubleshooting

## Scenario 1 — Pod is CrashLoopBackOff

Check:

```bash
kubectl get pods
```

Then:

```bash
kubectl describe pod <pod-name>
```

Logs:

```bash
kubectl logs <pod-name>
```

Possible causes:

```text
Wrong environment variable
Database connection failure
Application startup failure
Invalid configuration
Missing secret
```

---

# 📌 33. Scenario 2 — ImagePullBackOff

Check:

```bash
kubectl describe pod <pod-name>
```

Possible causes:

```text
Wrong image name
Wrong image tag
ACR authentication problem
Image doesn't exist
Network/access issue
```

Flow:

```text
AKS
 |
 | Pull
 v
ACR
```

We troubleshoot the connection between these components.

---

# 📌 34. Scenario 3 — HTTP 503

Architecture:

```text
User
 |
 v
Ingress
 |
 v
Service
 |
 v
Pods
```

Check:

```bash
kubectl get ingress
kubectl get svc
kubectl get endpoints
kubectl get pods
```

Possible causes:

```text
Pod unavailable
Service selector mismatch
Readiness probe failure
Ingress configuration issue
Application not listening on expected port
```

---

# 📌 35. Deployment Strategies

We will practice:

### Rolling Deployment

```text
Old Pods
  ↓
Gradually replaced
  ↓
New Pods
```

### Blue-Green

```text
Blue
Current Production
     |
     v
Green
New Version
     |
     v
Traffic Switch
```

### Canary

```text
Production
    |
    +---- 95% → Old Version
    |
    └---- 5%  → New Version
```

Then gradually increase traffic.

---

# 📌 36. DevSecOps Flow

Our complete pipeline:

```text
Developer
    |
    v
Azure Repos
    |
    v
Pull Request
    |
    v
Build
    |
    v
Unit Tests
    |
    v
SonarQube
    |
    v
Dependency Scan
    |
    v
Docker Build
    |
    v
Trivy
    |
    v
ACR
    |
    v
AKS
```

Security becomes part of the pipeline instead of being performed only at the end.

---

# 📌 37. Enterprise Governance

We also need to understand:

```text
Azure RBAC
Microsoft Entra ID
Managed Identity
Service Connections
Azure Policy
Resource Locks
Tags
Budgets
Cost Management
Network Security
Private Endpoints
```

Example tags:

```text
Environment=Production
Application=Hospital
Owner=DevOps
Project=VELGURU
CostCenter=Hospital-001
```

---

# 📌 38. AWS → Azure Mapping

| AWS                 | Azure                               |
| ------------------- | ----------------------------------- |
| AWS Account         | Azure Subscription                  |
| IAM                 | Microsoft Entra ID + Azure RBAC     |
| VPC                 | VNet                                |
| Subnet              | Subnet                              |
| Security Group      | NSG                                 |
| EC2                 | Azure VM                            |
| ECR                 | ACR                                 |
| EKS                 | AKS                                 |
| ALB                 | Application Gateway / Load Balancer |
| S3                  | Blob Storage                        |
| RDS                 | Azure Database services             |
| Secrets Manager     | Key Vault                           |
| CloudWatch          | Azure Monitor                       |
| CloudFormation      | ARM/Bicep                           |
| Jenkins             | Azure Pipelines                     |
| Jenkinsfile         | `azure-pipelines.yml`               |
| Jenkins Agent       | Azure Pipeline Agent                |
| Jenkins Credentials | Service Connections / Key Vault     |
| GitHub              | Azure Repos                         |
| CloudTrail          | Azure Activity Log                  |
| CloudWatch Logs     | Log Analytics                       |

---

# 📌 39. Jenkins → Azure Pipelines Mapping

Your Jenkins knowledge will transfer directly.

### Jenkins

```text
Jenkins
   |
   v
Jenkinsfile
   |
   +-- Build
   +-- Test
   +-- Docker
   +-- Deploy
```

### Azure DevOps

```text
Azure Pipelines
   |
   v
azure-pipelines.yml
   |
   +-- Build
   +-- Test
   +-- Docker
   +-- Deploy
```

Important Azure concepts to learn:

```text
Pipeline
Stage
Job
Step
Task
Agent
Variable
Variable Group
Service Connection
Environment
Approval
Artifact
```

---

# 📌 40. Enterprise Repository Strategy

A larger organization may have multiple repositories:

```text
VELGURU-HOSPITAL
│
├── hospital-backend
│
├── hospital-frontend
│
├── hospital-infrastructure
│
├── hospital-kubernetes
│
└── hospital-automation
```

Example:

```text
hospital-backend
       |
       v
Spring Boot
```

```text
hospital-frontend
       |
       v
Angular
```

```text
hospital-infrastructure
       |
       v
Terraform
```

```text
hospital-kubernetes
       |
       v
Helm / Kubernetes manifests
```

---

# 📌 41. Enterprise CI Pipeline

```text
Developer
    |
    v
Azure Repos
    |
    v
PR
    |
    v
Build Validation
    |
    v
Maven
    |
    v
Unit Test
    |
    v
SonarQube
    |
    v
Docker Build
    |
    v
Trivy
    |
    v
Push to ACR
```

---

# 📌 42. Enterprise CD Pipeline

```text
ACR
 |
 v
DEV
 |
 v
Integration Tests
 |
 v
QA
 |
 v
UAT
 |
 v
Approval
 |
 v
PROD
```

---

# 📌 43. Production Architecture

```text
                         INTERNET
                             |
                             v
                   Azure Application Gateway
                             |
                             v
                         AKS Ingress
                             |
                  +----------+----------+
                  |                     |
                  v                     v
             Frontend Service     Backend Service
                  |                     |
                  v                     v
             Frontend Pods         Backend Pods
                                        |
                       +----------------+----------------+
                       |                                 |
                       v                                 v
                  Azure SQL                       Azure Key Vault
                       |
                       v
                  Application
                    Data
```

Monitoring:

```text
AKS
 |
 v
Azure Monitor
 |
 +---- Log Analytics
 |
 └---- Application Insights
```

---

# 📌 44. Real-Time Incident Example

### Problem

Users report:

```text
"Appointment booking is not working."
```

DevOps engineer investigates.

```text
User
 ↓
Ingress
 ↓
Service
 ↓
Pod
 ↓
Spring Boot
 ↓
Database
```

Check:

```bash
kubectl get pods
```

Then:

```bash
kubectl get svc
```

Then:

```bash
kubectl get ingress
```

Then:

```bash
kubectl logs <pod-name>
```

Application logs show:

```text
Database connection timeout
```

Then investigate:

```text
Application
     |
     v
Database Network
     |
     v
NSG / Firewall
     |
     v
Database
```

This is the level of troubleshooting we will practice.

---

# 📌 45. What You Should Be Able to Explain in an Interview

You should be able to explain:

### Azure DevOps

```text
What is Azure DevOps?
Organization vs Project?
Azure Repos?
Azure Pipelines?
Azure Boards?
Azure Artifacts?
Azure Test Plans?
```

### Pipelines

```text
CI vs CD
Stages
Jobs
Steps
Tasks
Agents
Hosted vs Self-hosted agents
Variables
Variable Groups
Service Connections
Environments
Approvals
Artifacts
```

### Azure

```text
Subscription
Resource Group
VNet
Subnet
NSG
RBAC
Entra ID
Managed Identity
Key Vault
ACR
AKS
Azure Monitor
Log Analytics
```

### Kubernetes

```text
Deployment
Service
Ingress
ConfigMap
Secret
Probes
RBAC
HPA
Namespaces
Troubleshooting
```

### Terraform

```text
Providers
Resources
Variables
Outputs
Modules
State
Remote Backend
Plan
Apply
Drift
```

---

# 📌 46. 30-Day Learning Plan

## Week 1 — Azure Foundation

```text
Day 1
Azure Account
Subscription
Resource Groups
Portal
Azure CLI

Day 2
Regions
Availability Zones
VMs
Storage

Day 3
VNet
Subnet
NSG

Day 4
Entra ID
RBAC
Managed Identity

Day 5
Azure CLI Hands-on

Day 6
Networking Lab

Day 7
Revision
```

---

# Week 2 — Azure DevOps

```text
Day 8
Azure DevOps Organization

Day 9
Projects

Day 10
Azure Repos

Day 11
Git Branching

Day 12
Pull Requests

Day 13
Branch Policies

Day 14
Boards + Revision
```

---

# Week 3 — CI/CD

```text
Day 15
Azure Pipelines

Day 16
YAML

Day 17
Agents

Day 18
Maven Build

Day 19
Unit Testing

Day 20
SonarQube

Day 21
Docker + ACR
```

---

# Week 4 — AKS + Enterprise

```text
Day 22
AKS

Day 23
Kubernetes Deployment

Day 24
Service + Ingress

Day 25
ACR → AKS

Day 26
Terraform Azure

Day 27
Key Vault

Day 28
Azure Monitor

Day 29
DevSecOps

Day 30
Complete CI/CD Project
```

---

# 📌 47. Final Enterprise Workflow

This is the most important diagram in this README.

```text
                         DEVELOPER
                             |
                             v
                       Azure Boards
                             |
                             v
                       Azure Repos
                             |
                       Feature Branch
                             |
                             v
                        Pull Request
                             |
                  +----------+----------+
                  |                     |
             Code Review          Build Validation
                  |                     |
                  +----------+----------+
                             |
                             v
                       Azure Pipeline
                             |
                     +-------+-------+
                     |       |       |
                     v       v       v
                   Build   Test   Security
                     |       |       |
                     +-------+-------+
                             |
                             v
                         SonarQube
                             |
                             v
                       Docker Build
                             |
                             v
                            ACR
                             |
                             v
                           AKS
                             |
                +------------+------------+
                |            |            |
                v            v            v
               DEV          QA           UAT
                                          |
                                      Approval
                                          |
                                          v
                                         PROD
                                          |
                                          v
                                   Azure Monitor
                                          |
                                          v
                                   DevOps / SRE
```

---

# 📌 48. Our Learning Method

For every Azure topic, follow this pattern:

```text
1. What is it?
        ↓
2. Why does enterprise use it?
        ↓
3. Architecture
        ↓
4. AWS equivalent
        ↓
5. Azure implementation
        ↓
6. Hands-on lab
        ↓
7. Verification
        ↓
8. Failure scenario
        ↓
9. Troubleshooting
        ↓
10. Interview scenario
```

---

# 🎯 Final Goal

After completing this project, you should be able to explain and demonstrate:

```text
Azure
   +
Azure DevOps
   +
Git
   +
Azure Repos
   +
Azure Pipelines
   +
YAML
   +
Docker
   +
ACR
   +
AKS
   +
Terraform
   +
Key Vault
   +
DevSecOps
   +
Azure Monitor
   +
Enterprise CI/CD
```

The final objective is not simply:

> "I know Azure DevOps."

The objective is:

> **"I can take an enterprise application from source code through CI, security validation, containerization, registry, Kubernetes deployment, environment promotion, infrastructure automation, secrets management, monitoring and production troubleshooting using Azure DevOps and Azure."**

---

# 🔷 VELGURU Tech

### Azure DevOps • Cloud • CI/CD • Kubernetes • Terraform • DevSecOps

**Learn • Practice • Troubleshoot • Build • Deploy**

---

## 🚀 Project Sequence

```text
LESSON 01
Azure DevOps Organization + Project
        ↓
LESSON 02
Azure Repos + Git + Branch Policies
        ↓
LESSON 03
Azure Pipelines + YAML
        ↓
LESSON 04
CI — Maven + Tests + SonarQube
        ↓
LESSON 05
Docker + ACR
        ↓
LESSON 06
AKS
        ↓
LESSON 07
CD — DEV → QA → UAT → PROD
        ↓
LESSON 08
Terraform
        ↓
LESSON 09
Key Vault + Identity
        ↓
LESSON 10
DevSecOps
        ↓
LESSON 11
Azure Monitor
        ↓
LESSON 12
Enterprise Troubleshooting
        ↓
FINAL
Complete Hospital CI/CD Project
```

**This is our Azure DevOps journey.**
