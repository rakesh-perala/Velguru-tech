# 🔷 Azure DevOps — Complete Learning Roadmap

### VELGURU Tech

**Azure DevOps • Cloud • CI/CD • Containers • Kubernetes • Terraform • DevSecOps**

> **Learn • Practice • Troubleshoot • Build • Deploy**

---

## 🎯 About This Roadmap

This roadmap is designed for learners who already have knowledge of DevOps tools and want to move into **Azure DevOps**.

### Existing DevOps Knowledge

The learner is already familiar with:

* Linux
* DevOps concepts
* Git
* Docker
* Kubernetes
* Terraform
* Jenkins
* Ansible
* Prometheus
* Grafana

Therefore, we will **not learn DevOps again from zero**.

Instead, we will map existing DevOps knowledge to the **Microsoft Azure ecosystem** and focus strongly on Azure DevOps, Azure Pipelines, AKS, ACR, Terraform and DevSecOps.

---

# 🗺️ Complete Learning Path

```text
Azure Fundamentals
        ↓
Microsoft Entra ID + RBAC
        ↓
Azure Networking
        ↓
Azure DevOps Organization & Projects
        ↓
Azure Repos
        ↓
Azure Pipelines
        ↓
YAML Pipelines
        ↓
CI/CD
        ↓
Azure Artifacts
        ↓
Azure Container Registry
        ↓
Azure Kubernetes Service
        ↓
Terraform on Azure
        ↓
Azure DevSecOps
        ↓
Azure Monitoring
        ↓
Real-Time Azure DevOps Project
```

---

# 📚 PART 1 — Azure Cloud Fundamentals

## Objective

Understand the Azure platform and map Azure services with AWS services.

### Learn

* Azure Account
* Azure Subscription
* Resource Groups
* Azure Regions
* Availability Zones
* Azure Portal
* Azure CLI
* Azure Cloud Shell
* Azure Resource Manager

### Compute

* Azure Virtual Machines
* VM Sizes
* Disks
* Images
* SSH
* VM networking

### Storage

* Storage Account
* Blob Storage
* File Storage
* Storage Tiers
* Access Keys
* SAS

### Networking

* Virtual Network
* Subnet
* Public IP
* Private IP
* Network Security Group
* Route Tables
* Load Balancer
* Application Gateway
* Private Endpoints

### AWS → Azure Mapping

| AWS            | Azure                           |
| -------------- | ------------------------------- |
| AWS Account    | Azure Subscription              |
| IAM            | Microsoft Entra ID + Azure RBAC |
| VPC            | Virtual Network                 |
| Subnet         | Subnet                          |
| EC2            | Virtual Machine                 |
| Security Group | Network Security Group          |
| ALB            | Application Gateway             |
| Load Balancer  | Azure Load Balancer             |
| EKS            | AKS                             |
| ECR            | Azure Container Registry        |
| S3             | Azure Blob Storage              |
| CloudWatch     | Azure Monitor                   |
| CloudFormation | ARM / Bicep                     |
| AWS CLI        | Azure CLI                       |

### Hands-On Labs

* Create Resource Group
* Create VNet
* Create Subnet
* Create NSG
* Create Linux VM
* Connect using SSH
* Install Nginx
* Configure inbound access
* Delete resources safely

---

# 🔐 PART 2 — Microsoft Entra ID & RBAC

## Objective

Understand authentication and authorization in Azure.

### Learn

* Microsoft Entra ID
* Users
* Groups
* Service Principals
* Managed Identities
* Azure RBAC
* Roles
* Scope
* Resource-level permissions

### Understand

```text
User
  ↓
Authentication
  ↓
Microsoft Entra ID
  ↓
Authorization
  ↓
Azure RBAC
  ↓
Azure Resource
```

### Hands-On Labs

* Create user
* Create group
* Assign user to group
* Assign Reader role
* Assign Contributor role
* Understand scope
* Create Service Principal
* Understand Managed Identity

---

# 🌐 PART 3 — Azure Networking

## Objective

Understand how applications communicate inside Azure.

### Learn

* VNet
* Subnets
* CIDR
* Public IP
* Private IP
* NSG
* Route Tables
* DNS
* Load Balancer
* Application Gateway
* Private Endpoint

### Hands-On Architecture

```text
Internet
   ↓
Public IP
   ↓
Load Balancer
   ↓
Application
   ↓
Private Subnet
```

### Practice

* Create VNet
* Create public subnet
* Create private subnet
* Configure NSG
* Deploy VM
* Test connectivity
* Troubleshoot blocked traffic

---

# 🔷 PART 4 — Azure DevOps Fundamentals

## Objective

Understand the Azure DevOps platform.

### Azure DevOps Services

| Service          | Purpose            |
| ---------------- | ------------------ |
| Azure Boards     | Work tracking      |
| Azure Repos      | Source code        |
| Azure Pipelines  | CI/CD              |
| Azure Test Plans | Testing            |
| Azure Artifacts  | Package management |

### Focus

```text
Azure Repos
     ↓
Azure Pipelines
     ↓
CI/CD
```

These are the primary areas for our DevOps practical work.

---

# 📁 PART 5 — Azure Repos

## Objective

Use Git repositories inside Azure DevOps.

### Learn

* Repository
* Branch
* Commit
* Push
* Pull
* Clone
* Pull Request
* Branch Policies
* Code Review
* Merge
* Tags

### Git Workflow

```text
Developer
    ↓
Feature Branch
    ↓
Commit
    ↓
Push
    ↓
Pull Request
    ↓
Code Review
    ↓
Merge
    ↓
Main Branch
```

### Hands-On Labs

* Create repository
* Clone repository
* Create branch
* Make changes
* Commit
* Push
* Create Pull Request
* Review changes
* Merge branch
* Configure branch policy

---

# ⚙️ PART 6 — Azure Pipelines

## ⭐ Main Focus Area

Azure Pipelines is one of the most important areas of this roadmap.

## Understand

```text
Pipeline
   ↓
Stage
   ↓
Job
   ↓
Step
   ↓
Task
```

### Learn

* CI
* CD
* YAML Pipelines
* Pipeline Triggers
* Manual Triggers
* Scheduled Triggers
* Variables
* Variable Groups
* Secrets
* Parameters
* Agents
* Agent Pools
* Tasks
* Stages
* Jobs
* Steps
* Artifacts
* Environments
* Approvals

---

# 📝 PART 7 — YAML Pipelines

## First Pipeline

```yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- script: echo "Hello Azure DevOps"
  displayName: "First Pipeline"
```

### Understand

### Trigger

```yaml
trigger:
- main
```

Runs the pipeline when changes are pushed to `main`.

### Agent

```yaml
pool:
  vmImage: ubuntu-latest
```

Defines the environment where the pipeline executes.

### Step

```yaml
steps:
- script: echo "Hello Azure DevOps"
```

Executes a command.

---

# 🔄 PART 8 — CI Pipeline

## Goal

Build a real application automatically.

### Example

Spring Boot Application

```text
Developer
    ↓
Azure Repos
    ↓
Pipeline Trigger
    ↓
Azure Agent
    ↓
Checkout Code
    ↓
Maven Build
    ↓
Unit Test
    ↓
Package
    ↓
Publish Artifact
```

### Learn

* Maven task
* Java setup
* Build
* Unit testing
* Test results
* Pipeline artifacts
* Build logs

---

# 🚀 PART 9 — CD Pipeline

## Goal

Deploy the application automatically.

```text
CI
 ↓
Build
 ↓
Test
 ↓
Artifact
 ↓
CD
 ↓
Deployment
```

### Environments

```text
DEV
 ↓
QA
 ↓
UAT
 ↓
PROD
```

### Learn

* Environments
* Deployment jobs
* Approvals
* Deployment strategies
* Variables
* Secrets
* Service Connections

---

# 📦 PART 10 — Azure Artifacts

## Learn

* Azure Artifacts
* Feeds
* Packages
* Package versions
* Maven packages
* npm packages
* NuGet packages

### Understand

```text
Build
 ↓
Package
 ↓
Azure Artifacts
 ↓
Application / Pipeline
```

---

# 🐳 PART 11 — Azure Container Registry

## ACR

Azure Container Registry is Microsoft's managed container registry.

### Existing Knowledge

You already know:

```text
Docker
 ↓
Docker Image
 ↓
Registry
```

Now learn the Azure implementation:

```text
Docker
 ↓
Azure Container Registry
 ↓
AKS
```

### Learn

* Create ACR
* Login
* Repository
* Image tags
* Push image
* Pull image
* Authentication
* Pipeline integration

### Hands-On

```bash
docker build -t myapp:1.0 .
```

```bash
docker tag myapp:1.0 <acr-name>.azurecr.io/myapp:1.0
```

```bash
docker push <acr-name>.azurecr.io/myapp:1.0
```

---

# ☸️ PART 12 — Azure Kubernetes Service

## ⭐ Major Focus Area

AKS = Azure Kubernetes Service

Since Kubernetes is already known, focus on **Azure-specific Kubernetes architecture and integration**.

### Learn

* AKS Cluster
* Node Pools
* Nodes
* Pods
* Deployments
* Services
* Ingress
* ConfigMaps
* Secrets
* RBAC
* Storage
* Autoscaling
* Azure networking integration
* ACR integration

### Architecture

```text
Azure
  |
  +--- AKS
        |
        +--- Node Pool
        |      |
        |      +--- Node
        |             |
        |             +--- Pod
        |
        +--- Service
        |
        +--- Ingress
```

---

# 🔗 PART 13 — Azure DevOps + ACR + AKS

## Complete Deployment Flow

```text
Developer
    ↓
Azure Repos
    ↓
Azure Pipeline
    ↓
Build
    ↓
Test
    ↓
Docker Build
    ↓
Security Scan
    ↓
Push Image
    ↓
Azure Container Registry
    ↓
AKS
    ↓
Deployment
    ↓
Service
    ↓
Ingress
    ↓
Application
```

This becomes our primary real-time project architecture.

---

# 🏗️ PART 14 — Terraform on Azure

## Objective

Use Infrastructure as Code to provision Azure resources.

### Learn

* AzureRM Provider
* Resource Group
* VNet
* Subnet
* NSG
* Public IP
* VM
* ACR
* AKS
* Variables
* Outputs
* Modules
* State
* Remote Backend

### Provider

```hcl
provider "azurerm" {
  features {}
}
```

### Terraform Architecture

```text
Terraform
    ↓
Azure Provider
    ↓
Resource Group
    ↓
Networking
    ↓
ACR
    ↓
AKS
```

---

# 🔒 PART 15 — Azure DevSecOps

## Integrate Security into CI/CD

### Pipeline

```text
Git
 ↓
Build
 ↓
Unit Test
 ↓
SonarQube
 ↓
Trivy
 ↓
Docker Build
 ↓
ACR
 ↓
AKS
```

### Learn

* Secret management
* Azure Key Vault
* RBAC
* Service Connections
* Managed Identity
* Code scanning
* Container scanning
* Dependency scanning
* Pipeline security
* Environment approvals

---

# 📊 PART 16 — Azure Monitoring

Since Prometheus and Grafana are already known, focus on Azure monitoring concepts.

### Learn

* Azure Monitor
* Log Analytics
* Application Insights
* Metrics
* Logs
* Alerts
* AKS monitoring

### Architecture

```text
Application
     ↓
Azure Monitor
     ↓
Log Analytics
     ↓
Metrics + Logs
     ↓
Alerts
```

Also understand how Azure monitoring compares with:

```text
Prometheus
Grafana
Loki
```

---

# 🧪 PART 17 — Troubleshooting

## Real DevOps Troubleshooting

Don't only learn successful pipelines.

Practice failures.

### Scenario 1

Pipeline fails during build.

```text
Pipeline
   ↓
Maven
   ↓
FAILED
```

Investigate:

* Logs
* Dependency
* Java version
* Maven configuration
* Source code

---

### Scenario 2

Docker build fails.

Check:

* Dockerfile
* Build context
* Base image
* Dependencies
* Permissions

---

### Scenario 3

Image cannot be pushed to ACR.

Check:

* Authentication
* Service Connection
* Registry name
* Repository
* Permissions
* Image tag

---

### Scenario 4

AKS deployment fails.

Check:

* Kubernetes YAML
* Image name
* Image tag
* ACR access
* Pods
* Events
* Logs
* Service
* Ingress

---

# 🏆 PART 18 — REAL-TIME PROJECT

## Azure DevSecOps — Spring Boot Application

### Application

```text
Spring Boot
   +
MySQL
```

### Infrastructure

```text
Terraform
     ↓
Azure
 ├── Resource Group
 ├── VNet
 ├── Subnets
 ├── NSG
 ├── ACR
 └── AKS
```

### CI/CD

```text
Azure Repos
     ↓
Azure Pipeline
     ↓
Maven Build
     ↓
Unit Tests
     ↓
SonarQube
     ↓
Trivy
     ↓
Docker Build
     ↓
ACR
     ↓
AKS
     ↓
Ingress
     ↓
Application
```

### Monitoring

```text
AKS
 ↓
Azure Monitor
 ↓
Log Analytics
 ↓
Metrics / Logs / Alerts
```

---

# 🔥 PART 19 — Enterprise-Level Concepts

After completing the project, learn:

* Multi-stage YAML
* Templates
* Reusable pipelines
* Pipeline parameters
* Variable groups
* Secure files
* Service connections
* Environments
* Approvals
* Deployment gates
* Branch policies
* Pull Request validation
* Self-hosted agents
* Agent pools
* Parallel jobs
* Deployment strategies
* Blue-Green deployment
* Canary deployment
* Rollback
* Infrastructure as Code
* DevSecOps

---

# 🧠 AWS → Azure DevOps Mapping

| Existing Knowledge     | Azure Equivalent / Integration          |
| ---------------------- | --------------------------------------- |
| Jenkins                | Azure Pipelines                         |
| Jenkinsfile            | Azure Pipelines YAML                    |
| Jenkins Agent          | Azure Pipeline Agent                    |
| Jenkins Credentials    | Service Connections / secure mechanisms |
| ECR                    | Azure Container Registry                |
| EKS                    | AKS                                     |
| VPC                    | VNet                                    |
| Security Group         | NSG                                     |
| IAM                    | Entra ID + Azure RBAC                   |
| CloudWatch             | Azure Monitor                           |
| S3                     | Blob Storage                            |
| Terraform AWS Provider | Terraform AzureRM Provider              |

---

# 📅 Recommended Learning Schedule

## Week 1 — Azure Foundation

### Day 1

* Azure Portal
* Subscription
* Resource Groups
* Regions
* Azure CLI

### Day 2

* VM
* Storage
* Disks

### Day 3

* VNet
* Subnets
* NSG
* Public/Private IP

### Day 4

* Load Balancer
* Application Gateway
* DNS

### Day 5

* Entra ID
* Users
* Groups
* RBAC

### Day 6

* Service Principal
* Managed Identity

### Day 7

* Revision + Labs

---

# 📅 Week 2 — Azure DevOps

### Day 8

* Azure DevOps Organization
* Project
* Boards

### Day 9

* Azure Repos
* Branches
* Pull Requests
* Policies

### Day 10

* Pipelines
* Agents
* Agent Pools

### Day 11

* YAML basics
* Triggers
* Variables

### Day 12

* Stages
* Jobs
* Steps
* Tasks

### Day 13

* CI Pipeline

### Day 14

* Troubleshooting + Revision

---

# 📅 Week 3 — Containers + Kubernetes

### Day 15

* Docker + ACR

### Day 16

* ACR + Pipeline

### Day 17

* AKS Fundamentals

### Day 18

* AKS Networking

### Day 19

* AKS + ACR

### Day 20

* Azure Pipeline + AKS

### Day 21

* Troubleshooting

---

# 📅 Week 4 — Terraform + DevSecOps

### Day 22

* Terraform AzureRM

### Day 23

* Terraform Networking

### Day 24

* Terraform ACR + AKS

### Day 25

* SonarQube

### Day 26

* Trivy
* Key Vault
* Secrets

### Day 27

* Azure Monitor

### Day 28

* Complete Project

---

# 🎯 Final Skill Set

After completing this roadmap, your target skillset should look like:

```text
Linux
  +
Git
  +
Azure
  +
Azure DevOps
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
Kubernetes
  +
AKS
  +
Terraform
  +
DevSecOps
  +
Monitoring
```

---

# 🏁 Final Project Goal

The final goal is not:

> "I know Azure DevOps."

The goal is to be able to explain and demonstrate:

> **"I can take application code from Azure Repos, build and test it through Azure Pipelines, perform security checks, build a Docker image, push it to Azure Container Registry, and deploy it to AKS. I can provision the infrastructure using Terraform and troubleshoot failures across the pipeline and Kubernetes environment."**

---

# 🧑‍💻 Daily Learning Method

For every topic follow:

```text
1. What is it?
       ↓
2. Why do we need it?
       ↓
3. How does it work?
       ↓
4. Hands-On Lab
       ↓
5. Verify
       ↓
6. Troubleshoot
       ↓
7. Real-Time Scenario
       ↓
8. Interview Questions
```

### Golden Rule

**Don't just watch videos.**

For every Azure service:

```text
Learn
 ↓
Create
 ↓
Configure
 ↓
Break
 ↓
Troubleshoot
 ↓
Rebuild
 ↓
Document
```

---

# 🚀 START HERE

## Lesson 1

### Azure Fundamentals for an Existing DevOps Engineer

Start with:

```text
Azure Account
     ↓
Subscription
     ↓
Resource Group
     ↓
Region
     ↓
VNet
     ↓
Subnet
     ↓
NSG
     ↓
Linux VM
```

### Do NOT start with:

❌ Azure Pipelines immediately
❌ AKS immediately
❌ Memorizing YAML
❌ Memorizing Azure CLI commands

First understand the Azure foundation.

Then we move to:

**Entra ID → Azure DevOps → Repos → Pipelines → ACR → AKS → Terraform → DevSecOps → Real-Time Project.**

---

# 🔷 VELGURU Tech

### Azure DevOps Learning Philosophy

**Learn • Practice • Troubleshoot • Build • Deploy**

> **From Azure Fundamentals to Enterprise Azure DevOps CI/CD**
