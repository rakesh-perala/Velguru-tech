# 🔷 VELGURU Tech

# AWS & Azure DevOps — Enterprise Real-Time Project

### One Application • Two Cloud Platforms • DevOps-Focused

**AWS DevOps • Azure DevOps • CI/CD • Docker • Kubernetes • Terraform • DevSecOps • Monitoring**

> **Learn • Practice • Troubleshoot • Build • Deploy**

---

# 🎯 Project Philosophy

This project is specifically designed for **DevOps engineers**, not Java developers.

We will use a small but realistic application:

```text
Frontend
   ↓
Backend API
   ↓
Database
```

We will NOT build a large Java application with many microservices.

The application code will remain simple.

The complexity will be in:

```text
Git
CI/CD
Docker
Security
Container Registry
Kubernetes
Terraform
Secrets
Networking
Deployment Strategies
Environment Promotion
Monitoring
Troubleshooting
Rollback
```

---

# 🏥 Project: Hospital Appointment Application

## Application Components

Only three major application components:

```text
+----------------------+
|      FRONTEND        |
|      Angular         |
+----------+-----------+
           |
           | REST API
           v
+----------------------+
|       BACKEND        |
|     Spring Boot      |
+----------+-----------+
           |
           | JDBC
           v
+----------------------+
|      DATABASE        |
|   PostgreSQL/MySQL   |
+----------------------+
```

That's enough for our DevOps project.

---

# 🚫 What We Are NOT Going To Build

We don't need:

```text
❌ 10 microservices
❌ Payment Service
❌ Notification Service
❌ Authentication Service
❌ Doctor Service
❌ Patient Service
❌ Appointment Service
❌ Kafka
❌ Redis
❌ Complex Java business logic
❌ Huge database schema
```

Those technologies can be introduced later as **optional enterprise extensions**.

The main project remains simple.

---

# 🎯 What We ARE Going To Build

The application will have only enough functionality to prove that our DevOps pipeline works.

## Frontend

Simple UI:

```text
Hospital Appointment

Patient Name:  __________

Doctor:        __________

Date:          __________

[ Book Appointment ]

Appointments
----------------------------
John   | Doctor A | 10:00
Ravi   | Doctor B | 11:00
```

---

# Backend

Spring Boot REST API.

Example endpoints:

```text
GET  /api/appointments

POST /api/appointments

GET  /api/health
```

Example:

```text
GET /api/health
```

Response:

```json
{
  "status": "UP",
  "application": "hospital-backend",
  "version": "1.0.0"
}
```

This `/health` endpoint becomes very useful for:

```text
Kubernetes
Readiness Probe
Liveness Probe
Load Balancer
Monitoring
Troubleshooting
```

---

# Database

We only need one database.

Example table:

```text
appointments
--------------------------------
id
patient_name
doctor_name
appointment_date
appointment_time
status
```

That's enough.

---

# 🏗️ Complete Application Architecture

```text
                         USER
                           |
                           v
                  +----------------+
                  |    FRONTEND    |
                  |    Angular     |
                  +-------+--------+
                          |
                       HTTP/HTTPS
                          |
                          v
                  +----------------+
                  |    BACKEND     |
                  |  Spring Boot   |
                  +-------+--------+
                          |
                         JDBC
                          |
                          v
                  +----------------+
                  |    DATABASE    |
                  |   PostgreSQL   |
                  +----------------+
```

---

# 🔥 Why This Architecture?

Because we want to spend our time on DevOps.

For example:

```text
Frontend
   ↓
Docker
   ↓
Registry
   ↓
Kubernetes
   ↓
Ingress
   ↓
Service
```

and:

```text
Backend
   ↓
Maven
   ↓
Unit Tests
   ↓
SonarQube
   ↓
Docker
   ↓
Registry
   ↓
Kubernetes
```

and:

```text
Database
   ↓
Persistent Storage
   ↓
Backup
   ↓
Connectivity
   ↓
Secrets
```

The application is simple.

**The DevOps implementation is enterprise-level.**

---

# 📁 Repository Strategy

We can use three repositories.

```text
VELGURU-HOSPITAL
│
├── hospital-frontend
│
├── hospital-backend
│
└── hospital-infrastructure
```

This is enough to demonstrate an enterprise-style separation.

---

# 📁 Repository 1 — Frontend

```text
hospital-frontend/
│
├── src/
│
├── public/
│
├── package.json
│
├── Dockerfile
│
├── nginx.conf
│
└── README.md
```

Frontend technology:

```text
Angular
Node.js
Nginx
Docker
```

The application itself remains very small.

---

# 📁 Repository 2 — Backend

```text
hospital-backend/
│
├── src/
│
├── pom.xml
│
├── Dockerfile
│
├── README.md
└── .gitignore
```

Backend:

```text
Java
Spring Boot
Maven
REST API
```

Again:

> We are not trying to become Java developers.

We need enough code to test:

```text
Build
Test
Package
Docker
Deploy
Scale
Monitor
Rollback
```

---

# 📁 Repository 3 — Infrastructure

```text
hospital-infrastructure/
│
├── terraform/
│   ├── aws/
│   │   ├── providers.tf
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   └── azure/
│       ├── providers.tf
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
├── kubernetes/
│
└── README.md
```

Same application.

Different infrastructure.

---

# ☁️ TWO CLOUD IMPLEMENTATIONS

This is one of the most important parts of this project.

## AWS

```text
GitHub
   ↓
Jenkins / AWS CI-CD
   ↓
Docker
   ↓
ECR
   ↓
EKS
   ↓
AWS Database
```

## Azure

```text
Azure Repos
   ↓
Azure Pipelines
   ↓
Docker
   ↓
ACR
   ↓
AKS
   ↓
Azure Database
```

The application code does NOT change.

---

# 🔥 One Application — AWS + Azure

```text
                  APPLICATION CODE
                         |
             +-----------+-----------+
             |                       |
             v                       v
          AWS CLOUD              AZURE CLOUD
             |                       |
             v                       v
            ECR                     ACR
             |                       |
             v                       v
            EKS                     AKS
             |                       |
             v                       v
        AWS Database          Azure Database
```

This gives you a very strong interview story:

> "I worked with the same containerized application across AWS and Azure environments. The application code remained consistent while the CI/CD pipelines and cloud infrastructure were implemented according to each platform."

---

# 🚀 AWS DEVOPS PIPELINE

```text
Developer
    |
    v
GitHub
    |
    v
Pull Request
    |
    v
CI Pipeline
    |
    +---- Maven
    |
    +---- Unit Tests
    |
    +---- SonarQube
    |
    +---- Docker Build
    |
    +---- Trivy
    |
    v
ECR
    |
    v
EKS
    |
    +---- DEV
    |
    +---- QA
    |
    +---- PROD
```

---

# ☁️ AZURE DEVOPS PIPELINE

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
Azure Pipeline
    |
    +---- Maven
    |
    +---- Unit Tests
    |
    +---- SonarQube
    |
    +---- Docker Build
    |
    +---- Trivy
    |
    v
ACR
    |
    v
AKS
    |
    +---- DEV
    |
    +---- QA
    |
    +---- PROD
```

---

# 🧠 DEVOPS IS THE MAIN PROJECT

The application is approximately:

```text
20% Application
80% DevOps
```

Our learning focus:

```text
             DEVOPS
                |
   +------------+-------------+
   |            |             |
   v            v             v
   CI           CD        Infrastructure
   |            |             |
   v            v             v
 Build       Deploy       Terraform
 Test        Promote      Networking
 Scan        Rollback     Security
 Docker      Scale        IAM/RBAC
```

---

# 📌 PHASE 1 — Application Development

We first create:

```text
Frontend
Backend
Database
```

We verify locally:

```text
Frontend
   ↓
Backend
   ↓
Database
```

That's all.

Then we freeze the application code.

From that point forward, most of our work is DevOps.

---

# 📌 PHASE 2 — Git

Git workflow:

```text
main
 |
 +---- feature/frontend
 |
 +---- feature/backend
 |
 +---- bugfix/database
```

Developer:

```bash
git checkout -b feature/appointment
```

Then:

```bash
git add .
git commit -m "Added appointment functionality"
git push origin feature/appointment
```

Then:

```text
Feature Branch
      ↓
Pull Request
      ↓
Code Review
      ↓
Pipeline Validation
      ↓
Merge
```

---

# 📌 PHASE 3 — CI

Backend CI:

```text
Checkout
   ↓
Java Setup
   ↓
Maven
   ↓
Unit Tests
   ↓
SonarQube
   ↓
Package
```

Frontend CI:

```text
Checkout
   ↓
Node Setup
   ↓
npm install
   ↓
npm test
   ↓
npm build
```

---

# 📌 PHASE 4 — Docker

Frontend:

```text
Angular
   ↓
npm build
   ↓
Nginx
   ↓
Docker Image
```

Backend:

```text
Spring Boot
   ↓
Maven
   ↓
JAR
   ↓
Docker Image
```

---

# 📌 PHASE 5 — Container Security

Before pushing production images:

```text
Docker Image
     |
     v
Trivy
     |
     +---- Vulnerabilities
     +---- OS packages
     +---- Dependencies
     +---- Misconfigurations
```

Pipeline can enforce security thresholds according to the organization's policy.

---

# 📌 PHASE 6 — Container Registry

AWS:

```text
Docker
  ↓
ECR
```

Azure:

```text
Docker
  ↓
ACR
```

Example:

```text
hospital-backend:105
hospital-frontend:105
```

Avoid depending only on:

```text
latest
```

---

# 📌 PHASE 7 — Kubernetes

We deploy both application containers to Kubernetes.

```text
                    AKS / EKS
                       |
          +------------+------------+
          |                         |
          v                         v
      Frontend                  Backend
       Pods                       Pods
          |                         |
          |                         |
          +------------+------------+
                       |
                       v
                    Database
```

---

# 📌 PHASE 8 — Kubernetes Resources

Frontend:

```text
Deployment
Service
Ingress
ConfigMap
```

Backend:

```text
Deployment
Service
ConfigMap
Secret
```

Database:

```text
Managed Database
```

For the training project, the preferred enterprise pattern is to use a **managed cloud database** rather than running the production database inside Kubernetes.

---

# 📌 PHASE 9 — Database Architecture

AWS:

```text
EKS
 |
 v
Backend
 |
 v
Amazon RDS
```

Azure:

```text
AKS
 |
 v
Backend
 |
 v
Azure Database
```

The database is outside Kubernetes.

Why?

```text
Database
   |
   +-- Backup
   +-- High Availability
   +-- Patch Management
   +-- Monitoring
   +-- Recovery
```

We let the cloud platform handle the database infrastructure while DevOps focuses on application delivery.

---

# 📌 PHASE 10 — Terraform

Terraform creates infrastructure.

## AWS

```text
Terraform
   |
   +-- VPC
   +-- Subnets
   +-- Security
   +-- EKS
   +-- ECR
   +-- RDS
```

## Azure

```text
Terraform
   |
   +-- Resource Group
   +-- VNet
   +-- Subnets
   +-- NSG
   +-- AKS
   +-- ACR
   +-- Azure Database
```

---

# 📌 PHASE 11 — Secrets

Application must never contain:

```text
DB_PASSWORD=password123
```

Instead:

AWS:

```text
AWS Secrets Manager
```

Azure:

```text
Azure Key Vault
```

Application:

```text
Backend
   |
   v
Secret Store
   |
   v
Database Credentials
```

---

# 📌 PHASE 12 — CI/CD Environments

We'll use:

```text
DEV
 ↓
QA
 ↓
UAT
 ↓
PROD
```

Example:

```text
Build 105
   |
   v
DEV
   |
   v
Automated Testing
   |
   v
QA
   |
   v
Approval
   |
   v
UAT
   |
   v
Production Approval
   |
   v
PROD
```

---

# 📌 PHASE 13 — Deployment Strategy

We will practice:

## Rolling Deployment

```text
Old Pod
   ↓
New Pod
   ↓
Old Pod
   ↓
New Pod
```

## Blue-Green

```text
BLUE
Current Version

GREEN
New Version

       ↓

Traffic Switch
```

## Canary

```text
Users
  |
  +---- 95% → Version 1
  |
  +---- 5%  → Version 2
```

---

# 📌 PHASE 14 — Kubernetes Health Checks

Our backend has:

```text
/api/health
```

Kubernetes:

```text
Liveness Probe
       +
Readiness Probe
```

Example:

```yaml
livenessProbe:
  httpGet:
    path: /api/health
    port: 8080

readinessProbe:
  httpGet:
    path: /api/health
    port: 8080
```

This gives us realistic troubleshooting scenarios.

---

# 📌 PHASE 15 — Real-Time Troubleshooting

We deliberately create failures.

### Scenario 1

```text
Pod → CrashLoopBackOff
```

Investigate:

```bash
kubectl get pods
kubectl describe pod <pod>
kubectl logs <pod>
```

---

### Scenario 2

```text
ImagePullBackOff
```

Investigate:

```text
Image Name
Image Tag
Registry Authentication
Registry Permissions
Network Connectivity
```

---

### Scenario 3

```text
HTTP 503
```

Investigate:

```text
Ingress
   ↓
Service
   ↓
Endpoints
   ↓
Pods
   ↓
Readiness Probe
```

---

### Scenario 4

```text
Backend cannot connect to database
```

Investigate:

```text
DNS
Network
Firewall / NSG
Credentials
Secret
Database Availability
Connection String
```

---

# 📌 PHASE 16 — Monitoring

AWS:

```text
EKS
 |
 v
CloudWatch
```

Azure:

```text
AKS
 |
 v
Azure Monitor
 |
 +-- Log Analytics
 |
 +-- Application Insights
```

We monitor:

```text
CPU
Memory
Pod Restarts
Application Errors
HTTP 4xx
HTTP 5xx
Response Time
Database Connectivity
```

---

# 📌 PHASE 17 — Rollback

Suppose:

```text
Version 104
     ↓
Production
```

We deploy:

```text
Version 105
```

Application fails.

Rollback:

```text
105
 ↓
Failure
 ↓
Rollback
 ↓
104
```

Kubernetes:

```bash
kubectl rollout history deployment/hospital-backend
```

```bash
kubectl rollout undo deployment/hospital-backend
```

This becomes a real interview scenario.

---

# 📌 PHASE 18 — Pipeline Failure Scenarios

We will intentionally troubleshoot:

```text
Maven Build Failure
Unit Test Failure
SonarQube Failure
Docker Build Failure
Trivy Failure
Registry Authentication Failure
Kubernetes Deployment Failure
Ingress Failure
Secret Failure
Database Connectivity Failure
```

---

# 📌 PHASE 19 — AWS vs Azure

## Application

Same:

```text
Angular
Spring Boot
Database
Docker
Kubernetes
```

## Cloud

Different:

```text
AWS                         Azure
---                         -----

ECR                         ACR

EKS                         AKS

RDS                         Azure Database

Secrets Manager             Key Vault

CloudWatch                  Azure Monitor

VPC                         VNet

IAM                         Entra ID / RBAC
```

---

# 📌 PHASE 20 — CI/CD Comparison

## AWS/Jenkins

```text
GitHub
   ↓
Jenkins
   ↓
Jenkinsfile
   ↓
Maven
   ↓
Docker
   ↓
ECR
   ↓
EKS
```

## Azure DevOps

```text
Azure Repos
   ↓
Azure Pipelines
   ↓
azure-pipelines.yml
   ↓
Maven
   ↓
Docker
   ↓
ACR
   ↓
AKS
```

---

# 📌 PHASE 21 — Important Enterprise Concepts

The project will teach:

```text
Git
Branching
Pull Requests
Branch Policies

CI/CD
YAML
Pipeline Stages
Jobs
Steps
Tasks
Agents
Variables
Service Connections
Environments
Approvals

Docker
Image Optimization
Image Tagging
Registry

Kubernetes
Deployment
Service
Ingress
ConfigMap
Secret
Probes
HPA
Namespaces
RBAC

Terraform
Providers
Resources
Variables
Outputs
Modules
State
Remote Backend
Drift

Security
SonarQube
Trivy
Secrets
RBAC
Identity

Monitoring
Logs
Metrics
Alerts
Application Monitoring

Operations
Troubleshooting
Rollback
Scaling
Blue-Green
Canary
```

---

# 📌 22. Final AWS Architecture

```text
                         INTERNET
                            |
                            v
                     Load Balancer
                            |
                            v
                           EKS
                            |
              +-------------+-------------+
              |                           |
              v                           v
         Frontend Pods              Backend Pods
                                          |
                                          v
                                         RDS
```

Supporting services:

```text
GitHub
Jenkins
ECR
Secrets Manager
CloudWatch
Terraform
SonarQube
Trivy
```

---

# 📌 23. Final Azure Architecture

```text
                         INTERNET
                            |
                            v
                  Application Gateway
                            |
                            v
                           AKS
                            |
              +-------------+-------------+
              |                           |
              v                           v
         Frontend Pods              Backend Pods
                                          |
                                          v
                                  Azure Database
```

Supporting services:

```text
Azure Repos
Azure Pipelines
ACR
Key Vault
Azure Monitor
Terraform
SonarQube
Trivy
```

---

# 📌 24. Final Enterprise Flow

```text
                         DEVELOPER
                             |
                             v
                       Git Repository
                             |
                             v
                       Feature Branch
                             |
                             v
                       Pull Request
                             |
                  +----------+----------+
                  |                     |
             Code Review          CI Validation
                                        |
                              +---------+---------+
                              |         |         |
                              v         v         v
                            Build     Test      Security
                              |         |         |
                              +---------+---------+
                                        |
                                        v
                                  Docker Build
                                        |
                                        v
                                    Trivy Scan
                                        |
                                        v
                                Container Registry
                                  /            \
                                 /              \
                                v                v
                              ECR              ACR
                               |                 |
                               v                 v
                              EKS               AKS
                               |                 |
                         DEV → QA → PROD   DEV → QA → PROD
                               |                 |
                               v                 v
                         Monitoring         Monitoring
```

---

# 📌 25. Training Sequence

## PART 1 — Application

```text
Frontend
Backend
Database
Local Testing
Docker
```

## PART 2 — Git

```text
Repository
Branching
Pull Request
Branch Policies
```

## PART 3 — AWS DevOps

```text
Jenkins
ECR
EKS
Terraform
Secrets
Monitoring
```

## PART 4 — Azure DevOps

```text
Azure DevOps Organization
Project
Azure Repos
Azure Pipelines
ACR
AKS
Terraform
Key Vault
Azure Monitor
```

## PART 5 — Enterprise CI/CD

```text
DEV
 ↓
QA
 ↓
UAT
 ↓
PROD
```

## PART 6 — DevSecOps

```text
SonarQube
Trivy
Dependency Security
Secret Management
RBAC
```

## PART 7 — Operations

```text
Troubleshooting
Logs
Metrics
Alerts
Rollback
Scaling
Blue-Green
Canary
```

---

# 🎯 FINAL PROJECT GOAL

At the end of this project, you should be able to take the **same simple enterprise application** and explain:

```text
Developer
   ↓
Git
   ↓
PR
   ↓
CI
   ↓
Testing
   ↓
Security
   ↓
Docker
   ↓
Container Registry
   ↓
Kubernetes
   ↓
DEV
   ↓
QA
   ↓
UAT
   ↓
PROD
   ↓
Monitoring
   ↓
Troubleshooting
   ↓
Rollback
```

on both:

```text
AWS
```

and:

```text
Azure
```

---

# 🏆 The Interview-Level Outcome

You should eventually be able to say:

> "I worked on a containerized three-tier application consisting of an Angular frontend, Spring Boot backend and managed relational database. My primary responsibility was DevOps automation and deployment. I implemented CI/CD pipelines, containerized the applications, pushed images to ECR/ACR, deployed workloads to EKS/AKS, automated infrastructure using Terraform, managed secrets securely, implemented deployment strategies and handled production troubleshooting, monitoring and rollback."

---

# 🔷 VELGURU Tech

### AWS DevOps • Azure DevOps • Cloud • CI/CD • Kubernetes • Terraform • DevSecOps

**Learn • Practice • Troubleshoot • Build • Deploy**

---

# 🚀 PROJECT RULE

> **Keep the application simple. Make the DevOps implementation real.**

```text
Application Complexity     → LOW
DevOps Complexity          → HIGH
Cloud Coverage             → AWS + Azure
Kubernetes                 → EKS + AKS
Infrastructure             → Terraform
CI/CD                      → Jenkins + Azure Pipelines
Security                   → SonarQube + Trivy
Monitoring                 → CloudWatch + Azure Monitor
```

**This project is built to teach DevOps — not Java.**
