# 🔷 VELGURU Tech

# Azure DevOps — Enterprise-Level Learning Guide

### Azure Cloud • Azure DevOps • CI/CD • Containers • Kubernetes • Terraform • DevSecOps

> **Learn • Practice • Troubleshoot • Build • Deploy**

---

# 🎯 Purpose of This Guide

This guide is designed for a DevOps engineer who already understands:

* Linux
* Git
* Docker
* Kubernetes
* Terraform
* Jenkins
* Ansible
* Prometheus
* Grafana
* CI/CD concepts

The objective is **not to relearn DevOps**.

The objective is to understand:

> **How enterprise organizations implement DevOps using Microsoft Azure and Azure DevOps.**

---

# 🗺️ Enterprise Azure DevOps Learning Path

```text
                    AZURE CLOUD
                         │
        ┌────────────────┼────────────────┐
        │                │                │
     Identity        Networking       Compute
        │                │                │
        └────────────────┼────────────────┘
                         │
                  AZURE DEVOPS
                         │
        ┌────────────────┼────────────────┐
        │                │                │
      Boards           Repos          Pipelines
                                         │
                                         ↓
                                       CI/CD
                                         │
                 ┌───────────────────────┼───────────────────────┐
                 │                       │                       │
               Maven                  Docker                  Security
                 │                       │                       │
                 │                       ↓                       │
                 │                      ACR                      │
                 │                       │                       │
                 └───────────────────────┼───────────────────────┘
                                         ↓
                                        AKS
                                         │
                                         ↓
                                  Azure Monitoring
                                         │
                                         ↓
                                  Enterprise Project
```

---

# PART 1 — AZURE CLOUD FOUNDATION

---

# 1. Azure Account, Tenant and Subscription

## What is Azure?

Microsoft Azure is Microsoft's cloud computing platform.

Organizations use Azure for:

* Compute
* Networking
* Storage
* Databases
* Containers
* Kubernetes
* Security
* Monitoring
* AI
* DevOps

---

## Important Azure Hierarchy

```text
Microsoft Entra Tenant
        │
        └── Subscription
                │
                ├── Resource Group
                │       ├── VM
                │       ├── VNet
                │       └── Storage
                │
                └── Resource Group
                        ├── AKS
                        └── ACR
```

### Enterprise Example

A company may have:

```text
Company Azure Tenant
        │
        ├── Production Subscription
        │
        ├── Non-Production Subscription
        │
        └── Security Subscription
```

This provides better isolation and governance.

---

# 2. Azure Resource Groups

## What is a Resource Group?

A Resource Group is a logical container for Azure resources.

Example:

```text
RG-PROD-APP
    │
    ├── AKS
    ├── ACR
    ├── Key Vault
    ├── Storage Account
    └── Application Insights
```

## Why do enterprises use Resource Groups?

For:

* Organization
* Access control
* Cost tracking
* Lifecycle management
* Environment separation

### Example

```text
rg-dev-app
rg-qa-app
rg-prod-app
```

---

# 3. Azure Regions and Availability Zones

## Region

A geographic Azure location.

Example:

```text
Central India
South India
East US
West Europe
```

## Availability Zone

An isolated datacenter location within a supported Azure region.

Enterprise architecture may use:

```text
Region
 │
 ├── Zone 1
 ├── Zone 2
 └── Zone 3
```

### Why?

To improve availability and reduce the impact of a datacenter failure.

---

# PART 2 — IDENTITY AND ACCESS MANAGEMENT

# 4. Microsoft Entra ID

Microsoft Entra ID is Microsoft's identity and access management service.

Previously known as:

**Azure Active Directory (Azure AD)**

---

## Authentication vs Authorization

### Authentication

> Who are you?

### Authorization

> What are you allowed to do?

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

---

# 5. Azure RBAC

RBAC = Role-Based Access Control.

Example:

```text
Developer
   ↓
Reader

DevOps Engineer
   ↓
Contributor

Security Team
   ↓
Security-specific permissions
```

RBAC can be assigned at different scopes.

```text
Management Group
       ↓
Subscription
       ↓
Resource Group
       ↓
Resource
```

### Enterprise Example

Developers may have access to:

```text
DEV Resource Group
```

but not:

```text
PROD Resource Group
```

Production deployments may require an approval process.

---

# 6. Service Principals

A Service Principal represents an application/service identity.

Example:

```text
Azure DevOps Pipeline
        ↓
Service Connection
        ↓
Service Principal / Managed Identity
        ↓
Azure Resource
```

This allows a pipeline to authenticate to Azure without using a personal username/password.

---

# 7. Managed Identity

Managed Identity allows Azure resources to authenticate to other Azure services without storing credentials in application configuration.

Example:

```text
AKS
 ↓
Managed Identity
 ↓
Azure Key Vault
```

or:

```text
VM
 ↓
Managed Identity
 ↓
Azure Storage
```

### Enterprise Benefit

Avoid hardcoding credentials such as:

```text
USERNAME
PASSWORD
ACCESS_KEY
```

---

# PART 3 — AZURE NETWORKING

# 8. Virtual Network

Azure VNet is the private network boundary for Azure resources.

```text
VNet
 │
 ├── Web Subnet
 │
 ├── Application Subnet
 │
 └── Database Subnet
```

---

# 9. Subnets

Subnets divide the VNet into logical network segments.

Example:

```text
10.10.0.0/16

Web
10.10.1.0/24

Application
10.10.2.0/24

Database
10.10.3.0/24
```

---

# 10. Network Security Group

NSG controls network traffic.

Example:

```text
Internet
   ↓
Port 443
   ↓
Application Gateway
   ↓
Application Subnet
```

You should understand:

* Inbound rules
* Outbound rules
* Source
* Destination
* Port
* Protocol
* Priority

---

# 11. Enterprise Network Architecture

A common enterprise pattern:

```text
                    INTERNET
                       │
                       ↓
                Application Gateway
                       │
                 ┌─────┴─────┐
                 │            │
              Web Tier     Web Tier
                 │            │
                 └─────┬──────┘
                       ↓
                 Application Tier
                       │
                       ↓
                  Database Tier
```

The important concept is **network segmentation**.

---

# PART 4 — AZURE DEVOPS

# 12. Azure DevOps Organization

An Azure DevOps organization is the top-level boundary for DevOps resources.

```text
Organization
     │
     ├── Project A
     ├── Project B
     └── Project C
```

---

# 13. Azure DevOps Project

A project contains resources such as:

* Boards
* Repos
* Pipelines
* Test Plans
* Artifacts

Enterprise organizations may structure projects around:

* Applications
* Business units
* Products
* Teams

The exact structure depends on organizational governance.

---

# PART 5 — AZURE BOARDS

# 14. Azure Boards

Azure Boards is used for work tracking.

Common concepts:

```text
Epic
 ↓
Feature
 ↓
User Story
 ↓
Task
 ↓
Bug
```

Example:

```text
Epic:
Hospital Application

Feature:
Appointment Management

User Story:
Patient can book appointment

Tasks:
Frontend
Backend
Testing
Deployment
```

---

# 15. Agile Workflow

```text
Backlog
   ↓
Sprint Planning
   ↓
Development
   ↓
Testing
   ↓
Deployment
   ↓
Feedback
```

For DevOps engineers, Boards are useful because pipeline and development work can be connected to work items.

---

# PART 6 — AZURE REPOS

# 16. Azure Repos

Azure Repos provides Git repositories.

Since you already know Git, focus on the Azure DevOps implementation.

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
Main
```

---

# 17. Branch Policies

Enterprise repositories normally protect important branches.

Example:

```text
main
 │
 ├── Require Pull Request
 ├── Require Review
 ├── Build Validation
 └── Prevent Direct Push
```

This prevents developers from directly pushing unreviewed changes to protected branches.

---

# 18. Pull Request Validation

A PR can automatically trigger:

```text
Pull Request
     ↓
CI Pipeline
     ↓
Build
     ↓
Unit Test
     ↓
Code Quality
     ↓
Security Scan
     ↓
PR Validation
```

Only after successful validation can the PR be merged, depending on branch policy.

---

# PART 7 — AZURE PIPELINES

# 19. Azure Pipelines

This is one of the most important Azure DevOps components.

Azure Pipelines automates:

* Build
* Test
* Package
* Release
* Deployment

---

# 20. Pipeline Structure

Understand this hierarchy:

```text
Pipeline
   │
   ├── Stage
   │     │
   │     └── Job
   │            │
   │            └── Step
   │
   └── Stage
```

A task is typically executed within a step/job context.

---

# 21. Azure Pipeline Agent

The agent executes pipeline instructions.

Example:

```text
Azure Pipeline
      ↓
Agent
      ↓
Checkout Code
      ↓
Maven
      ↓
Docker
      ↓
Tests
```

---

# 22. Microsoft-Hosted Agent

Microsoft provides the build environment.

Example:

```yaml
pool:
  vmImage: ubuntu-latest
```

Useful when you want a disposable managed build environment.

---

# 23. Self-Hosted Agent

Organizations can run their own agent.

Example:

```text
Enterprise Network
       │
       ↓
Self-Hosted Agent
       │
       ↓
Azure DevOps
```

Useful when pipelines require:

* Internal network access
* Custom software
* Private resources
* Special security controls

---

# PART 8 — YAML PIPELINES

# 24. Pipeline as Code

Instead of manually configuring every pipeline through the UI, define it in YAML.

Example:

```yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- script: echo "Hello Azure DevOps"
  displayName: "First Pipeline"
```

---

# 25. Triggers

Triggers determine when a pipeline runs.

Examples:

```text
Code Push
Pull Request
Schedule
Manual Trigger
```

Enterprise example:

```text
Developer Push
      ↓
Main Branch
      ↓
CI Pipeline
```

---

# 26. Variables

Variables allow configuration to be separated from pipeline logic.

Example:

```yaml
variables:
  environment: dev
  imageName: myapp
```

Use variables for configuration, not as a place to casually store secrets.

---

# 27. Secrets

Sensitive values should not be hardcoded.

Bad:

```yaml
password: MyPassword123
```

Better enterprise approaches include:

```text
Azure Key Vault
        ↓
Pipeline
        ↓
Application
```

and secure pipeline/service-connection mechanisms.

---

# PART 9 — CI PIPELINE

# 28. Enterprise CI Workflow

```text
Developer
    ↓
Azure Repos
    ↓
Pipeline Trigger
    ↓
Checkout
    ↓
Compile
    ↓
Unit Test
    ↓
Code Quality
    ↓
Security Scan
    ↓
Package
    ↓
Artifact
```

---

# 29. Spring Boot CI Example

For a Java application:

```text
Git
 ↓
Checkout
 ↓
Java Setup
 ↓
Maven Clean
 ↓
Compile
 ↓
Unit Test
 ↓
Package
 ↓
Publish Artifact
```

Example:

```yaml
steps:
- script: mvn clean test
  displayName: "Build and Test"

- script: mvn package
  displayName: "Package Application"
```

---

# PART 10 — ARTIFACTS

# 30. Pipeline Artifacts

An artifact is output produced by a build.

Example:

```text
Source Code
    ↓
Maven Build
    ↓
app.jar
    ↓
Pipeline Artifact
    ↓
CD Pipeline
```

---

# 31. Azure Artifacts

Azure Artifacts provides package feeds.

It can be used for package types such as:

* Maven
* npm
* NuGet
* Python

Example:

```text
Developer
   ↓
Package
   ↓
Azure Artifacts Feed
   ↓
Application
```

---

# PART 11 — DOCKER + ACR

# 32. Azure Container Registry

ACR is Azure's managed container registry.

Equivalent concept:

```text
AWS ECR
   ≈
Azure Container Registry
```

---

# 33. Enterprise Container Flow

```text
Azure Repos
     ↓
Azure Pipeline
     ↓
Docker Build
     ↓
Security Scan
     ↓
ACR
     ↓
AKS
```

---

# 34. Image Tagging

Avoid relying only on:

```text
latest
```

A better enterprise approach is immutable or traceable versioning.

Example:

```text
myapp:1.0.15
myapp:2026.09.26.15
myapp:<commit-sha>
```

This makes rollback and troubleshooting easier.

---

# PART 12 — AKS

# 35. Azure Kubernetes Service

AKS is Azure's managed Kubernetes service.

Since you already know Kubernetes, focus on Azure-specific areas.

```text
Azure
  ↓
AKS Cluster
  ↓
Node Pool
  ↓
Nodes
  ↓
Pods
```

---

# 36. AKS Architecture

```text
                    AKS
                     │
             ┌───────┴───────┐
             │               │
         Node Pool 1      Node Pool 2
             │               │
          Nodes            Nodes
             │               │
           Pods             Pods
```

Learn:

* Node Pools
* Networking
* Identity
* ACR integration
* Storage
* Ingress
* Autoscaling
* RBAC
* Monitoring

---

# 37. Enterprise AKS Deployment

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
Security Scan
    ↓
Docker Build
    ↓
ACR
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

---

# 38. ACR → AKS Authentication

The AKS workload must be able to pull the image from ACR.

Conceptually:

```text
AKS
 ↓
Identity / Authorization
 ↓
ACR
 ↓
Docker Image
 ↓
Pod
```

Troubleshooting should include:

* Image name
* Image tag
* Registry availability
* Authentication
* RBAC permissions
* Pod events
* Kubernetes events

---

# PART 13 — AZURE PIPELINES + AKS

# 39. Deployment Pipeline

A production-oriented pipeline may look like:

```text
                Azure Repos
                     ↓
                  Build
                     ↓
                   Test
                     ↓
                SonarQube
                     ↓
                  Trivy
                     ↓
                Docker Build
                     ↓
                    ACR
                     ↓
                  DEV AKS
                     ↓
                   Tests
                     ↓
                  Approval
                     ↓
                  PROD AKS
```

---

# 40. Multi-Stage YAML

Conceptually:

```yaml
stages:

- stage: Build
  jobs:
  - job: Build

- stage: Deploy_Dev
  dependsOn: Build
  jobs:
  - job: Deploy

- stage: Deploy_Prod
  dependsOn: Deploy_Dev
  jobs:
  - job: Deploy
```

The actual enterprise pipeline should include appropriate environments, approvals, security controls and deployment validation.

---

# PART 14 — SERVICE CONNECTIONS

# 41. What is a Service Connection?

A Service Connection allows Azure DevOps pipelines to connect to external services securely.

Example:

```text
Azure DevOps
      ↓
Service Connection
      ↓
Azure
```

Possible integrations include:

* Azure
* Container registries
* Kubernetes
* Git repositories
* Other supported services

---

# 42. Enterprise Security Principle

Do not use personal credentials for production automation.

Prefer:

```text
Pipeline
   ↓
Managed / Federated Identity or controlled Service Connection
   ↓
Azure RBAC
   ↓
Required Resource
```

Use least privilege.

---

# PART 15 — TERRAFORM ON AZURE

# 43. Terraform + Azure

Since you already know Terraform, focus on Azure resource implementation.

Provider:

```hcl
provider "azurerm" {
  features {}
}
```

---

# 44. Terraform Enterprise Architecture

```text
Terraform
    ↓
AzureRM Provider
    ↓
Resource Group
    ↓
VNet
    ↓
Subnets
    ↓
NSG
    ↓
ACR
    ↓
AKS
```

---

# 45. Terraform Project Structure

Example:

```text
terraform/
│
├── providers.tf
├── variables.tf
├── outputs.tf
├── main.tf
├── terraform.tfvars
│
└── modules/
    ├── network/
    ├── acr/
    └── aks/
```

---

# 46. Terraform State

Understand:

* State file
* State locking
* Remote backend
* State security
* Drift
* Import
* Plan
* Apply
* Destroy

Enterprise teams normally avoid storing sensitive production state only on a developer laptop.

---

# PART 16 — AZURE KEY VAULT

# 47. Azure Key Vault

Used to securely manage:

* Secrets
* Keys
* Certificates

Example:

```text
Application
     ↓
Managed Identity
     ↓
Key Vault
     ↓
Database Password
```

Instead of:

```text
application.yml

password=mypassword
```

---

# 48. Enterprise Secret Flow

```text
Developer
     ↓
Azure Repos
     ↓
Pipeline
     ↓
Key Vault
     ↓
Secret
     ↓
Application
```

Secrets should not be committed to Git.

---

# PART 17 — DEVSECOPS

# 49. Security in CI/CD

Enterprise CI/CD should not treat security as a final manual step.

Example:

```text
Git
 ↓
Build
 ↓
Unit Test
 ↓
SAST / Code Quality
 ↓
Dependency Scan
 ↓
Container Scan
 ↓
Package
 ↓
Deploy
```

---

# 50. Example Security Tools

Possible integrations:

* SonarQube
* Trivy
* Microsoft Defender for Cloud
* Dependency scanners
* Secret scanning
* Container scanning

Tool selection depends on the organization's security standards.

---

# PART 18 — AZURE MONITORING

# 51. Azure Monitor

Azure Monitor provides monitoring capabilities for Azure resources and applications.

Conceptually:

```text
Application
     ↓
Metrics
     ↓
Logs
     ↓
Azure Monitor
     ↓
Alerts
```

---

# 52. Log Analytics

Log Analytics workspaces are commonly used for collecting and querying logs.

Example:

```text
AKS
 ↓
Container Logs
 ↓
Log Analytics
 ↓
Query
 ↓
Troubleshooting
```

---

# 53. Application Insights

Application Insights focuses on application-level observability.

Useful information includes:

* Requests
* Failures
* Dependencies
* Response times
* Exceptions
* Application telemetry

---

# PART 19 — ENTERPRISE CI/CD PROJECT

# 54. Real-Time Project

## Project: Enterprise Hospital Application

### Application

```text
Frontend
Angular

Backend
Spring Boot

Database
Azure Database / Managed Database
```

---

# 55. Infrastructure

Provision using Terraform:

```text
Terraform
    ↓
Azure
    │
    ├── Resource Groups
    ├── VNet
    ├── Subnets
    ├── NSGs
    ├── ACR
    ├── AKS
    ├── Key Vault
    └── Monitoring
```

---

# 56. Source Code

```text
Azure Repos
     │
     ├── frontend
     │
     └── backend
```

Developers use:

```text
feature/*
    ↓
Pull Request
    ↓
Validation
    ↓
Review
    ↓
main
```

---

# 57. CI Pipeline

```text
Azure Repos
     ↓
Trigger
     ↓
Checkout
     ↓
Build
     ↓
Unit Test
     ↓
SonarQube
     ↓
Dependency Scan
     ↓
Docker Build
     ↓
Trivy
     ↓
Push to ACR
```

---

# 58. CD Pipeline

```text
ACR
 ↓
DEV AKS
 ↓
Smoke Test
 ↓
Approval
 ↓
QA
 ↓
Approval
 ↓
PROD AKS
```

---

# 59. Production Architecture

```text
                         INTERNET
                            │
                            ↓
                  Application Gateway
                            │
                            ↓
                         AKS
                ┌───────────┴───────────┐
                │                       │
             Frontend                Backend
                │                       │
                └───────────┬───────────┘
                            ↓
                       Database
```

Security and operations:

```text
AKS
 │
 ├── Key Vault
 ├── Azure Monitor
 ├── Log Analytics
 └── Defender / Security Controls
```

---

# PART 20 — REAL-TIME TROUBLESHOOTING

# 60. Pipeline Failure

### Scenario

Developer pushes code.

```text
Pipeline
   ↓
Build
   ↓
FAILED
```

### Engineer checks:

```text
Failed Stage
     ↓
Job
     ↓
Task
     ↓
Logs
     ↓
Error
```

Possible causes:

* Compilation failure
* Dependency failure
* Authentication
* Permission
* Agent issue
* Network issue
* Configuration issue

---

# 61. Docker Failure

```text
Docker Build
     ↓
FAILED
```

Check:

* Dockerfile
* Build context
* Base image
* Dependencies
* Registry connectivity
* Build arguments

---

# 62. ACR Push Failure

Check:

```text
Pipeline
   ↓
Authentication
   ↓
Service Connection
   ↓
ACR Permission
   ↓
Repository
   ↓
Image Tag
```

---

# 63. AKS Pod Failure

Start with:

```bash
kubectl get pods
```

Then:

```bash
kubectl describe pod <pod-name>
```

Then:

```bash
kubectl logs <pod-name>
```

Check:

* ImagePullBackOff
* CrashLoopBackOff
* Pending
* Readiness
* Liveness
* Resources
* Secrets
* ConfigMaps
* Networking

---

# 64. Kubernetes Application Not Reachable

Troubleshoot layer by layer:

```text
Internet
   ↓
Ingress / Gateway
   ↓
Service
   ↓
Endpoints
   ↓
Pod
   ↓
Application
```

Never troubleshoot randomly.

---

# PART 21 — ENTERPRISE DEPLOYMENT STRATEGIES

# 65. Rolling Deployment

Replace application instances gradually.

```text
Old Pods
   ↓
New Pods
   ↓
Old Pods Removed
```

---

# 66. Blue-Green Deployment

```text
              Load Balancer
                    │
             ┌──────┴──────┐
             ↓             ↓
          Blue            Green
        Current           New
```

Traffic can be switched after validating the new environment.

---

# 67. Canary Deployment

Release to a small percentage first.

```text
Users
  │
  ├── 95% → Stable
  │
  └── 5%  → New Version
```

Monitor before increasing traffic.

---

# PART 22 — ENTERPRISE GOVERNANCE

# 68. Why Governance Matters

Large organizations must control:

* Access
* Cost
* Security
* Deployments
* Resources
* Compliance
* Auditing

---

# 69. Enterprise Environment Model

```text
DEV
 ↓
QA
 ↓
UAT
 ↓
PRODUCTION
```

Production may require:

```text
Pull Request
 ↓
CI Validation
 ↓
Security
 ↓
Approval
 ↓
Deployment
 ↓
Smoke Test
 ↓
Monitoring
```

---

# PART 23 — INTERVIEW-LEVEL SCENARIOS

## Scenario 1

### Developer says:

> "My pipeline is failing."

Your approach:

```text
Identify failed stage
      ↓
Check logs
      ↓
Identify root cause
      ↓
Check recent change
      ↓
Fix
      ↓
Validate
```

---

## Scenario 2

### Pod says:

```text
ImagePullBackOff
```

Investigate:

```text
Image name
Image tag
ACR
Authentication
RBAC
Network
Pod events
```

---

## Scenario 3

### Production deployment succeeds but application returns 503.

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
   ↓
Application
```

---

## Scenario 4

### Developer asks for production secret.

Do not place the secret in Git.

Use:

```text
Azure Key Vault
       ↓
Controlled Identity
       ↓
Application / Pipeline
```

---

# PART 24 — WHAT YOU SHOULD MASTER

## Azure

* Subscription
* Resource Group
* VNet
* Subnet
* NSG
* Load Balancer
* Application Gateway
* VM
* Storage

## Identity

* Entra ID
* RBAC
* Service Principal
* Managed Identity
* Least Privilege

## Azure DevOps

* Organization
* Project
* Boards
* Repos
* Pipelines
* Artifacts
* Test Plans

## CI/CD

* YAML
* Agents
* Agent Pools
* Variables
* Secrets
* Stages
* Jobs
* Tasks
* Environments
* Approvals
* Artifacts

## Containers

* Docker
* ACR
* Image tagging
* Registry authentication

## Kubernetes

* AKS
* Node Pools
* Networking
* ACR Integration
* Ingress
* Storage
* RBAC
* Autoscaling

## Infrastructure

* Terraform
* AzureRM
* Modules
* Remote State
* Drift
* Import

## Security

* Key Vault
* RBAC
* Managed Identity
* Security Scanning
* Container Scanning

## Monitoring

* Azure Monitor
* Log Analytics
* Application Insights
* Alerts
* AKS Monitoring

---

# 🏆 FINAL ENTERPRISE ARCHITECTURE

```text
                           DEVELOPER
                               │
                               ↓
                         Azure Repos
                               │
                         Pull Request
                               │
                               ↓
                       CI VALIDATION
                               │
              ┌────────────────┼────────────────┐
              ↓                ↓                ↓
            Build            Test          Security
              │                │                │
              └────────────────┼────────────────┘
                               ↓
                         Docker Build
                               │
                            Trivy
                               │
                               ↓
                              ACR
                               │
                               ↓
                         DEV → AKS
                               │
                         Smoke Tests
                               │
                           Approval
                               │
                               ↓
                         QA → AKS
                               │
                           Approval
                               │
                               ↓
                        PROD → AKS
                               │
                    ┌──────────┴──────────┐
                    ↓                     ↓
              Azure Monitor          Key Vault
                    │
                    ↓
              Log Analytics
```

Infrastructure:

```text
                         Terraform
                             │
                             ↓
                           Azure
                             │
       ┌─────────────────────┼─────────────────────┐
       ↓                     ↓                     ↓
   Networking             Security              Compute
       │                     │                     │
      VNet                Key Vault               AKS
   Subnets                  RBAC                 Node Pools
      NSG               Managed Identity
                             │
                             ↓
                            ACR
```

---

# 🧭 YOUR LEARNING ORDER

Because you already know DevOps, follow this order:

```text
1. Azure Fundamentals
        ↓
2. Entra ID + RBAC
        ↓
3. Azure Networking
        ↓
4. Azure DevOps Organization + Projects
        ↓
5. Azure Repos
        ↓
6. Azure Pipelines
        ↓
7. YAML
        ↓
8. CI
        ↓
9. CD
        ↓
10. Service Connections
        ↓
11. ACR
        ↓
12. AKS
        ↓
13. Terraform Azure
        ↓
14. Key Vault
        ↓
15. DevSecOps
        ↓
16. Azure Monitor
        ↓
17. Enterprise Project
        ↓
18. Troubleshooting
```

---

# 📅 30-DAY PRACTICAL PLAN

## WEEK 1 — AZURE FOUNDATION

### Day 1

Azure Portal, Subscription, Resource Groups

### Day 2

VM, Storage, Disks

### Day 3

VNet, Subnets, CIDR

### Day 4

NSG, Public/Private IP, Routing

### Day 5

Load Balancer, Application Gateway

### Day 6

Entra ID + RBAC

### Day 7

Service Principal + Managed Identity

---

# WEEK 2 — AZURE DEVOPS

### Day 8

Azure DevOps Organization + Projects

### Day 9

Azure Boards

### Day 10

Azure Repos + Git

### Day 11

Pull Requests + Branch Policies

### Day 12

Azure Pipelines

### Day 13

Agents + Agent Pools

### Day 14

YAML + Variables + Triggers

---

# WEEK 3 — CI/CD + CONTAINERS

### Day 15

Build Pipeline

### Day 16

Maven + Testing

### Day 17

Artifacts

### Day 18

Service Connections

### Day 19

Docker + ACR

### Day 20

Pipeline → Docker → ACR

### Day 21

Multi-stage CI/CD

---

# WEEK 4 — AKS + TERRAFORM + DEVSECOPS

### Day 22

AKS Architecture

### Day 23

AKS + ACR

### Day 24

AKS Networking + Ingress

### Day 25

Terraform AzureRM

### Day 26

Terraform → ACR + AKS

### Day 27

Key Vault + Security

### Day 28

DevSecOps

### Day 29

Azure Monitor

### Day 30

Complete Enterprise Project

---

# 🔥 DAILY LEARNING METHOD

For every topic, follow:

```text
WHAT?
 ↓
WHY?
 ↓
ARCHITECTURE
 ↓
HOW?
 ↓
HANDS-ON
 ↓
VERIFY
 ↓
BREAK IT
 ↓
TROUBLESHOOT
 ↓
REAL-TIME SCENARIO
 ↓
INTERVIEW QUESTIONS
```

---

# 💡 GOLDEN RULE

Do not learn Azure by memorizing commands.

For every service, ask:

### 1. What is it?

### 2. Why does the organization need it?

### 3. Where does it fit in the architecture?

### 4. How does it communicate with other services?

### 5. How do I configure it?

### 6. How do I secure it?

### 7. How do I monitor it?

### 8. How do I troubleshoot it?

### 9. How would I automate it using Terraform?

### 10. How would I integrate it into CI/CD?

---

# 🏁 FINAL TARGET

At the end of this roadmap, you should be able to confidently explain:

> **"I can design and implement an enterprise Azure DevOps workflow where application code is managed in Azure Repos, validated through CI, scanned for security issues, packaged into Docker images, pushed to Azure Container Registry and deployed to AKS through controlled multi-stage pipelines. I can provision the Azure infrastructure using Terraform, manage secrets through Key Vault, apply RBAC and managed identities, monitor the platform using Azure Monitor and troubleshoot failures across Git, pipelines, containers, networking and Kubernetes."**

---

# 🔷 VELGURU Tech

## Azure DevOps

### Learn • Practice • Troubleshoot • Build • Deploy

**From Azure Fundamentals → Enterprise Azure DevOps**
