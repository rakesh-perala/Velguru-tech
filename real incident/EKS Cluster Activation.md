# EKS Cluster Activation, Authentication Troubleshooting & Jenkins Deployment

## 1. Project Overview

This project demonstrates an enterprise-style deployment of a Spring Boot / Hotstar application on Amazon EKS using:

* Terraform
* Amazon EKS
* AWS IAM
* EC2
* Kubernetes
* Docker
* Jenkins
* GitHub
* Amazon S3 Terraform Backend
* AWS LoadBalancer

The project was originally created and tested directly from Ubuntu using:

```text
Ubuntu
  |
  +-- AWS CLI
  +-- Terraform
  +-- kubectl
  |
  v
Amazon EKS
```

Later Jenkins was introduced to automate application deployment.

The major issue occurred after replacing the Jenkins EC2 instance. The EKS cluster remained healthy, but the new Jenkins server could not initially authenticate to Kubernetes.

This README documents the complete incident, root cause, recovery, validation, and permanent enterprise solution.

---

# 2. Project Goal

The final goal is:

```text
GitHub
   |
   v
Jenkins
   |
   +-- AWS authentication
   |
   +-- EKS kubeconfig
   |
   +-- kubectl
   |
   v
Amazon EKS
   |
   +-- Deployment
   +-- Pods
   +-- Service
   |
   v
AWS LoadBalancer
   |
   v
Application Users
```

Terraform remains responsible for infrastructure.

Jenkins remains responsible for application deployment.

---

# 3. Important Architecture Principle

The original project worked successfully without Jenkins.

Therefore, Jenkins should not replace the original Terraform/EKS architecture.

Instead:

```text
Terraform
    |
    +-- EKS Infrastructure
    +-- IAM
    +-- Node Group
    +-- Authentication Configuration
    |
    v
AWS
```

and:

```text
Jenkins
    |
    +-- Git Checkout
    +-- Kubernetes Deployment
    +-- Deployment Verification
    |
    v
EKS
```

This keeps infrastructure and application lifecycle responsibilities separate.

---

# 4. Repository Structure

Repository:

```text
hotstar-deployment
```

Structure:

```text
hotstar-deployment/
│
├── EKS_Terraform/
│   ├── backend.tf
│   ├── main.tf
│   └── provider.tf
│
├── Jenkinsfile
├── deployment.yaml
└── service.yaml
```

The Terraform directory name in GitHub is:

```text
EKS_Terraform
```

The capitalization must be preserved.

---

# 5. AWS Environment

Region:

```text
ap-south-1
```

AWS Account:

```text
652310866649
```

EKS Cluster:

```text
devops-eks-cluster
```

Kubernetes Version:

```text
1.35
```

EKS Status:

```text
ACTIVE
```

Node Group:

```text
devops-node-group
```

Terraform Backend Bucket:

```text
devopsfactory-demo
```

Terraform State Key:

```text
hotstar/eks/terraform.tfstate
```

---

# 6. Terraform Backend

Terraform state is stored remotely in Amazon S3.

```hcl
terraform {
  backend "s3" {
    bucket = "devopsfactory-demo"
    key    = "hotstar/eks/terraform.tfstate"
    region = "ap-south-1"
  }
}
```

## Why Remote State?

Enterprise Terraform environments should use centralized remote state instead of depending only on local state.

Benefits:

* Centralized state
* Team collaboration
* CI/CD compatibility
* Persistent state
* Reduced risk of losing local state
* Easier infrastructure automation

Architecture:

```text
Developer / Jenkins
        |
        v
    Terraform
        |
        v
       S3
        |
        v
terraform.tfstate
```

---

# 7. EKS Infrastructure

The Terraform configuration creates:

```text
EKS Cluster
EKS Cluster IAM Role
EKS Cluster IAM Policy
Worker Node IAM Role
Worker Node Policy
AWS VPC CNI Policy
ECR Pull Policy
Managed Node Group
```

The cluster uses the default VPC and its subnets.

The worker node group uses:

```hcl
instance_types = [
  "t3.medium"
]
```

Scaling:

```hcl
scaling_config {
  desired_size = 2
  min_size     = 1
  max_size     = 3
}
```

---

# 8. EKS Cluster Validation

After Terraform provisioning, the cluster was successfully created.

Cluster:

```text
devops-eks-cluster
```

Status:

```text
ACTIVE
```

Worker nodes:

```text
ip-172-31-25-79.ap-south-1.compute.internal
ip-172-31-44-69.ap-south-1.compute.internal
```

Both nodes were:

```text
Ready
```

Validation command:

```bash
kubectl get nodes
```

Expected:

```text
NAME                                          STATUS   ROLES    VERSION
ip-172-31-25-79.ap-south-1.compute.internal   Ready    <none>   v1.35.8
ip-172-31-44-69.ap-south-1.compute.internal   Ready    <none>   v1.35.8
```

---

# 9. Original Working Architecture

Before Jenkins was introduced, the project worked directly from Ubuntu.

The workflow was:

```text
Ubuntu
  |
  +-- AWS CLI
  |
  +-- Terraform
  |
  +-- kubectl
  |
  v
Amazon EKS
```

This is important because the EKS infrastructure itself was not the original problem.

The later problem was related to Jenkins EC2 identity and EKS authentication.

---

# 10. Jenkins EC2 Replacement

The Jenkins server was replaced.

New Jenkins EC2 private IP:

```text
172.31.7.75
```

After replacement, the following command worked:

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name devops-eks-cluster
```

However:

```bash
kubectl get nodes
```

initially failed.

Error:

```text
the server has asked the client to provide credentials
```

---

# 11. Root Cause Investigation

The first question was:

> Which AWS identity is Jenkins using?

Command:

```bash
aws sts get-caller-identity
```

returned:

```text
arn:aws:iam::652310866649:user/terraform-eks
```

Therefore Jenkins was using an IAM user rather than an EC2 IAM role.

---

# 12. Checking EC2 IAM Role

We checked the EC2 instance metadata:

```bash
curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/
```

The command returned nothing.

This means the Jenkins EC2 did not have an IAM instance profile / IAM role available through EC2 metadata.

Therefore the authentication path was:

```text
Jenkins EC2
    |
    v
Static AWS Credentials
    |
    v
IAM User
terraform-eks
```

instead of the preferred:

```text
Jenkins EC2
    |
    v
IAM Instance Profile
    |
    v
IAM Role
    |
    v
Temporary AWS Credentials
```

---

# 13. Important AWS IAM Concept

There are two different questions:

### Question 1 — Who are you?

AWS IAM answers this.

Example:

```bash
aws sts get-caller-identity
```

### Question 2 — What can you access?

IAM policies and EKS authorization determine this.

Therefore:

```text
aws sts get-caller-identity
```

working does not automatically mean:

```text
kubectl get nodes
```

will work.

---

# 14. EKS Authentication Problem

The EKS cluster was originally using:

```text
CONFIG_MAP
```

authentication mode.

The current IAM identity was not properly authorized for Kubernetes access through the EKS authentication configuration.

Therefore:

```bash
kubectl get nodes
```

failed with:

```text
the server has asked the client to provide credentials
```

The EKS control plane was healthy.

The worker nodes were healthy.

The issue was identity-to-EKS authorization.

---

# 15. Changing EKS Authentication Mode

We changed the EKS authentication mode to:

```text
API_AND_CONFIG_MAP
```

Command:

```bash
aws eks update-cluster-config \
  --region ap-south-1 \
  --name devops-eks-cluster \
  --access-config authenticationMode=API_AND_CONFIG_MAP
```

Then waited for the cluster:

```bash
aws eks wait cluster-active \
  --region ap-south-1 \
  --name devops-eks-cluster
```

After the change:

```text
EKS Cluster
    |
    +-- API authentication
    |
    +-- ConfigMap compatibility
```

was available.

---

# 16. EKS Access Entry

We then created an EKS Access Entry for the current IAM user.

```bash
aws eks create-access-entry \
  --region ap-south-1 \
  --cluster-name devops-eks-cluster \
  --principal-arn arn:aws:iam::652310866649:user/terraform-eks
```

Then associated the EKS access policy:

```bash
aws eks associate-access-policy \
  --region ap-south-1 \
  --cluster-name devops-eks-cluster \
  --principal-arn arn:aws:iam::652310866649:user/terraform-eks \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy \
  --access-scope type=cluster
```

---

# 17. Result of Manual EKS Authentication Fix

After creating the access entry:

```bash
kubectl get nodes
```

worked successfully.

Result:

```text
ip-172-31-25-79.ap-south-1.compute.internal   Ready
ip-172-31-44-69.ap-south-1.compute.internal   Ready
```

This proved:

```text
EKS Control Plane       ✅
EKS API                 ✅
IAM Authentication      ✅
EKS Authorization       ✅
Worker Nodes            ✅
kubectl                 ✅
```

---

# 18. Why Manual Configuration Is Not the Final Solution

The manual access-entry configuration fixed the immediate incident.

However, enterprise infrastructure should not depend on manually repairing access after every infrastructure replacement.

Current model:

```text
Replace Jenkins EC2
        |
        v
New server
        |
        v
Authentication changes
        |
        v
Manual EKS access repair
```

This creates operational risk.

The desired model is:

```text
Terraform
    |
    +-- IAM Role
    +-- EKS Authentication
    +-- EKS Access Entry
    +-- EKS Access Policy
    |
    v
AWS
```

Then replacing Jenkins should only require attaching the same IAM role.

---

# 19. Permanent Enterprise Authentication Architecture

Target architecture:

```text
                    AWS
                     |
          +----------+----------+
          |                     |
          v                     v
     Jenkins EC2            EKS Cluster
          |                     |
          | IAM Role            | Access Entry
          |                     |
          v                     v
 Temporary AWS             EKS Access
 Credentials                 Policy
          |                     |
          +----------+----------+
                     |
                     v
                  kubectl
```

The Jenkins EC2 should use an IAM role instead of long-lived access keys.

---

# 20. Why EC2 IAM Role Is Preferred

Current approach:

```text
Jenkins EC2
     |
     +-- Access Key
     +-- Secret Key
     |
     v
IAM User
```

Problems:

* Long-lived credentials
* Credential rotation required
* Risk of accidental exposure
* Difficult credential lifecycle management
* Credentials may accidentally appear in files or logs

Preferred:

```text
Jenkins EC2
     |
     v
IAM Instance Profile
     |
     v
IAM Role
     |
     v
Temporary Credentials
```

AWS automatically provides temporary credentials to the EC2 instance.

---

# 21. Permanent Terraform Configuration

The EKS cluster should manage its authentication mode in Terraform.

Example:

```hcl
resource "aws_eks_cluster" "eks_cluster" {

  name = "devops-eks-cluster"

  role_arn = aws_iam_role.eks_cluster_role.arn

  version = "1.35"

  access_config {
    authentication_mode = "API_AND_CONFIG_MAP"
  }

  vpc_config {

    subnet_ids = data.aws_subnets.default.ids

    endpoint_public_access  = true
    endpoint_private_access = false
  }

  ...
}
```

This makes the authentication mode part of infrastructure-as-code.

---

# 22. Permanent Jenkins EKS Access

The long-term Terraform design will contain:

```text
Jenkins IAM Role
       |
       v
EKS Access Entry
       |
       v
EKS Access Policy
```

Conceptually:

```hcl
resource "aws_eks_access_entry" "jenkins" {

  cluster_name  = aws_eks_cluster.eks_cluster.name

  principal_arn = aws_iam_role.jenkins_eks_role.arn

  type = "STANDARD"
}
```

and:

```hcl
resource "aws_eks_access_policy_association" "jenkins" {

  cluster_name = aws_eks_cluster.eks_cluster.name

  principal_arn = aws_iam_role.jenkins_eks_role.arn

  policy_arn = "arn:aws:eks::aws:cluster-access-policy/AmazonEKSClusterAdminPolicy"

  access_scope {
    type = "cluster"
  }
}
```

For a production implementation, Jenkins should receive only the permissions required for its workload rather than broad cluster-admin access.

---

# 23. Important Current State

The Jenkins EC2 currently does not have an IAM role.

Therefore we must not invent a role name or ARN.

Current identity:

```text
terraform-eks IAM User
```

Target identity:

```text
Jenkins EC2 IAM Role
```

The permanent implementation therefore requires:

```text
1. Create/identify Jenkins IAM Role
2. Attach role to Jenkins EC2
3. Add EKS Access Entry
4. Add EKS Access Policy
5. Remove static AWS credentials
6. Test AWS identity
7. Test kubectl
```

---

# 24. Kubernetes Application Deployment

After EKS authentication was fixed, Kubernetes application deployment was tested.

Current deployment:

```text
springboot-app
```

The deployment contained three replicas.

Validation:

```bash
kubectl get pods -o wide
```

Result:

```text
springboot-app-784c7b5dcb-97whv   1/1 Running
springboot-app-784c7b5dcb-d8qz2   1/1 Running
springboot-app-784c7b5dcb-ss2dx   1/1 Running
```

All pods were healthy.

---

# 25. Pod Health Validation

The pod description showed:

```text
State: Running
Ready: True
Restart Count: 0
```

The container image at that point was:

```text
dockerperala/springboot1:latest
```

The EKS nodes successfully pulled the image and started the containers.

This proved that:

```text
EKS
  |
  v
Node
  |
  v
Container Runtime
  |
  v
Docker Hub
  |
  v
Container
```

was functioning correctly.

---

# 26. Kubernetes Deployment Rollout

The deployment was:

```text
springboot-app
```

We verified it using:

```bash
kubectl rollout status deployment/springboot-app
```

Result:

```text
deployment "springboot-app" successfully rolled out
```

Therefore Kubernetes deployment and rollout were working correctly.

---

# 27. Kubernetes Service

The application service was:

```text
springboot-app-service
```

Type:

```text
LoadBalancer
```

The AWS LoadBalancer received an external DNS name.

Example:

```text
a8db3757b36394ccc875b744ace1abf9-1009432434.ap-south-1.elb.amazonaws.com
```

Service output:

```text
NAME                     TYPE           EXTERNAL-IP
springboot-app-service   LoadBalancer   <AWS LoadBalancer DNS>
```

---

# 28. LoadBalancer Testing

We tested:

```bash
curl -I http://<load-balancer>/hotstar/
```

The result was:

```text
HTTP/1.1 404
```

This was an important troubleshooting lesson.

A `404` response proves that the HTTP request reached an application endpoint.

The network path was working:

```text
Client
   |
   v
AWS LoadBalancer
   |
   v
Kubernetes Service
   |
   v
Pod
   |
   v
Spring Boot Application
```

The problem was the requested application path, not EKS connectivity.

---

# 29. Application Image Mismatch

During testing we identified that the running application was:

```text
dockerperala/springboot1:latest
```

while the intended Hotstar application image was:

```text
dockerperala/hotstar
```

The deployment YAML in GitHub was subsequently corrected.

Therefore the Jenkins pipeline must always:

```text
Checkout latest GitHub code
        |
        v
Use deployment.yaml from Git
        |
        v
kubectl apply
```

rather than relying on an old local copy.

---

# 30. Important Deployment Lesson

When `kubectl rollout status` returned:

```text
deployments.apps "hotstar-deployment" not found
```

the reason was that the existing deployment was actually:

```text
springboot-app
```

Therefore never assume Kubernetes resource names.

Always inspect:

```bash
kubectl get deployment
```

or read:

```yaml
metadata:
  name: ...
```

from the deployment manifest.

---

# 31. Jenkins Application Deployment Pipeline

The Jenkins pipeline should deploy the application only.

It should not run Terraform.

Pipeline:

```text
GitHub
   |
   v
Jenkins
   |
   +-- Checkout main
   |
   +-- Configure EKS kubeconfig
   |
   +-- kubectl apply deployment.yaml
   |
   +-- kubectl apply service.yaml
   |
   +-- Verify rollout
   |
   +-- Verify pods
   |
   +-- Verify service
```

---

# 32. Jenkinsfile

Recommended deployment pipeline:

```groovy
pipeline {

    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        EKS_CLUSTER_NAME = 'devops-eks-cluster'
    }

    stages {

        stage('Checkout') {
            steps {
                git(
                    branch: 'main',
                    url: 'https://github.com/rakesh-perala/hotstar-deployment.git'
                )
            }
        }

        stage('Configure EKS Access') {
            steps {
                sh '''
                    aws eks update-kubeconfig \
                      --region ${AWS_REGION} \
                      --name ${EKS_CLUSTER_NAME}

                    kubectl get nodes
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    kubectl apply -f deployment.yaml
                    kubectl apply -f service.yaml
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl get deployment
                    kubectl get pods -o wide
                    kubectl get service
                '''
            }
        }
    }

    post {

        success {
            echo 'Hotstar application deployed successfully to EKS.'
        }

        failure {
            echo 'Hotstar application deployment failed.'
        }
    }
}
```

---

# 33. Why No Terraform in Application Pipeline?

Infrastructure and application deployment have different lifecycles.

## Terraform Pipeline

```text
Terraform
    |
    +-- IAM
    +-- EKS
    +-- Node Group
    +-- Networking
    +-- Authentication
```

## Application Pipeline

```text
Jenkins
    |
    +-- Git Checkout
    +-- Kubernetes Deployment
    +-- Service
    +-- Rollout Verification
```

This avoids unnecessarily changing infrastructure every time an application image changes.

---

# 34. Deployment Validation Commands

After Jenkins deploys:

### Check deployment

```bash
kubectl get deployment
```

### Check pods

```bash
kubectl get pods -o wide
```

### Check services

```bash
kubectl get svc
```

### Check rollout

```bash
kubectl rollout status deployment/<deployment-name>
```

### Check pod details

```bash
kubectl describe pod <pod-name>
```

### Check application logs

```bash
kubectl logs <pod-name>
```

---

# 35. EKS Troubleshooting Commands

Check cluster status:

```bash
aws eks describe-cluster \
  --region ap-south-1 \
  --name devops-eks-cluster \
  --query 'cluster.status'
```

Expected:

```text
ACTIVE
```

Check AWS identity:

```bash
aws sts get-caller-identity
```

Check nodes:

```bash
kubectl get nodes
```

Check pods:

```bash
kubectl get pods -o wide
```

Check deployments:

```bash
kubectl get deployment
```

Check services:

```bash
kubectl get svc
```

Check pod events:

```bash
kubectl describe pod <pod-name>
```

Check logs:

```bash
kubectl logs <pod-name>
```

---

# 36. Error → Root Cause → Solution

| Error / Observation                                       | Root Cause                                                                   | Solution                                              |
| --------------------------------------------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------- |
| `server has asked the client to provide credentials`      | Current AWS identity was not authorized for EKS                              | Created EKS Access Entry and associated access policy |
| EKS authentication mode was `CONFIG_MAP`                  | API-based EKS Access Entries were unavailable                                | Changed to `API_AND_CONFIG_MAP`                       |
| `aws eks list-access-entries` failed                      | Cluster authentication mode did not support Access Entries                   | Enabled API authentication                            |
| EC2 metadata IAM credentials returned nothing             | Jenkins EC2 had no IAM role                                                  | Permanent solution is an EC2 IAM Role                 |
| `aws sts get-caller-identity` showed `terraform-eks` user | Static credentials were configured                                           | Move Jenkins to IAM Role authentication               |
| `/hotstar/` returned `404`                                | Requested application path was not available                                 | Verify application context path                       |
| `hotstar-deployment not found`                            | Actual deployment was named `springboot-app`                                 | Check actual Kubernetes resource name                 |
| AWS CLI `--output table` returned row error               | Nested `IamInstanceProfile` object was incompatible with the table formatter | Query individual fields or use JSON                   |
| Pods were `Running`                                       | Container deployment was successful                                          | Continue with application endpoint validation         |

---

# 37. Current System Status

At this checkpoint:

```text
EKS Cluster
    ✅ ACTIVE

EKS Control Plane
    ✅ Healthy

Worker Node 1
    ✅ Ready

Worker Node 2
    ✅ Ready

kubectl
    ✅ Working

EKS Access Entry
    ✅ Manual recovery completed

Kubernetes Deployment
    ✅ Running

Pods
    ✅ Running

Pod Restarts
    ✅ 0

AWS LoadBalancer
    ✅ Created

LoadBalancer Connectivity
    ✅ Reachable

Terraform S3 Backend
    ✅ Configured

Jenkins EC2
    ✅ Running

Jenkins EC2 IAM Role
    ❌ Not yet configured

Permanent Terraform EKS Authentication
    ⏳ Next infrastructure task

Jenkins Application Deployment Pipeline
    ⏳ Current automation task
```

---

# 38. Current Authentication vs Permanent Authentication

## Current temporary/recovery model

```text
Jenkins EC2
     |
     v
Static AWS Credentials
     |
     v
terraform-eks IAM User
     |
     v
EKS Access Entry
     |
     v
kubectl
```

This is currently working.

---

## Permanent target model

```text
Jenkins EC2
     |
     v
IAM Instance Profile
     |
     v
Jenkins IAM Role
     |
     v
Temporary AWS Credentials
     |
     v
EKS Access Entry
     |
     v
EKS Access Policy
     |
     v
kubectl
```

---

# 39. Future Jenkins EC2 Replacement

## Current approach

```text
Replace Jenkins EC2
        |
        v
New EC2
        |
        v
Configure credentials
        |
        v
Possible EKS authentication issue
        |
        v
Manual troubleshooting
```

## Permanent approach

```text
Replace Jenkins EC2
        |
        v
Attach same IAM Instance Profile
        |
        v
Temporary AWS credentials
        |
        v
Same IAM Role
        |
        v
Same EKS Access Entry
        |
        v
kubectl access
```

This is the main reason for moving authentication configuration into Terraform.

---

# 40. Terraform Change Validation

Before applying the permanent Terraform changes:

```bash
cd ~/k8s-labs/hotstar-deployment/EKS_Terraform
```

Initialize:

```bash
terraform init
```

Format:

```bash
terraform fmt
```

Validate:

```bash
terraform validate
```

Review:

```bash
terraform plan
```

Only after carefully reviewing the plan:

```bash
terraform apply
```

Do not blindly apply a plan that proposes unexpected replacement or destruction of:

```text
EKS Cluster
Node Group
IAM Roles
Networking
```

The existing EKS cluster must remain intact.

---

# 41. Git Workflow

After implementing and validating the Terraform authentication changes:

```bash
cd ~/k8s-labs/hotstar-deployment
```

Check:

```bash
git status
```

Format:

```bash
terraform fmt
```

Validate:

```bash
terraform validate
```

Review:

```bash
terraform plan
```

After successful testing:

```bash
git add EKS_Terraform/
```

Commit:

```bash
git commit -m "fix: manage EKS authentication through Terraform"
```

Push:

```bash
git push origin main
```

---

# 42. Enterprise Ownership Model

## Terraform owns infrastructure

```text
Terraform
   |
   +-- AWS IAM
   +-- EKS
   +-- Node Groups
   +-- Networking
   +-- EKS Authentication
   +-- EKS Access Entries
```

## Jenkins owns application deployment

```text
Jenkins
   |
   +-- Git Checkout
   +-- kubectl
   +-- Deployment
   +-- Service
   +-- Rollout Validation
```

## Kubernetes owns application runtime

```text
Kubernetes
   |
   +-- Pods
   +-- Deployments
   +-- ReplicaSets
   +-- Services
   +-- Scheduling
   +-- Application Runtime
```

---

# 43. Enterprise Deployment Flow

The complete target workflow is:

```text
Developer
    |
    v
GitHub
    |
    +------------------------------+
    |                              |
    v                              v
Terraform Code                Application Code
    |                              |
    v                              v
AWS Infrastructure             Jenkins
    |                              |
    |                              v
    |                         kubectl
    |                              |
    +--------------+---------------+
                   |
                   v
                EKS
                   |
             +-----+-----+
             |           |
             v           v
          Node 1       Node 2
             |           |
             +-----+-----+
                   |
                   v
              Hotstar Pods
                   |
                   v
          Kubernetes Service
                   |
                   v
           AWS LoadBalancer
                   |
                   v
                Users
```

---

# 44. Incident Timeline

```text
1. Terraform created EKS
        |
        v
2. EKS became ACTIVE
        |
        v
3. Worker nodes became Ready
        |
        v
4. Original Ubuntu workflow worked
        |
        v
5. Jenkins EC2 was replaced
        |
        v
6. New Jenkins used terraform-eks IAM user
        |
        v
7. kubectl authentication failed
        |
        v
8. EKS authentication mode investigated
        |
        v
9. CONFIG_MAP identified
        |
        v
10. Authentication changed to API_AND_CONFIG_MAP
        |
        v
11. EKS Access Entry created
        |
        v
12. EKS Access Policy associated
        |
        v
13. kubectl get nodes worked
        |
        v
14. Kubernetes application tested
        |
        v
15. Pods became Running
        |
        v
16. LoadBalancer created
        |
        v
17. Application endpoint tested
        |
        v
18. Image/configuration mismatch identified
        |
        v
19. GitHub deployment.yaml corrected
        |
        v
20. Jenkins deployment pipeline prepared
        |
        v
21. Permanent Terraform IAM/EKS authentication
    implementation remains next
```

---

# 45. Root Cause Summary

The root cause was not:

```text
EKS cluster failure
```

The root cause was:

```text
Jenkins EC2 identity
        +
EKS access authorization
```

More specifically:

```text
New Jenkins EC2
      |
      v
No EC2 IAM Role
      |
      v
Static IAM User Credentials
      |
      v
terraform-eks
      |
      v
No initial EKS Kubernetes authorization
      |
      v
kubectl authentication error
```

The manual recovery established:

```text
IAM Identity
      |
      v
EKS Access Entry
      |
      v
EKS Access Policy
      |
      v
kubectl
```

---

# 46. Permanent Solution Summary

The permanent solution is:

```text
Terraform
   |
   +-- EKS authentication mode
   |
   +-- Jenkins IAM Role
   |
   +-- EKS Access Entry
   |
   +-- EKS Access Policy
   |
   v
AWS
```

Jenkins:

```text
Jenkins EC2
   |
   v
IAM Instance Profile
   |
   v
Temporary AWS Credentials
   |
   v
aws eks update-kubeconfig
   |
   v
kubectl
```

This removes the dependency on long-lived static credentials for Jenkins.

---

# 47. Security Note

Long-lived AWS access keys should not be stored in:

```text
Jenkinsfile
GitHub
deployment.yaml
Terraform source code
Shell scripts
Docker images
```

The preferred EC2 authentication model is:

```text
EC2
 |
 v
IAM Instance Profile
 |
 v
IAM Role
 |
 v
Temporary Credentials
```

Any previously exposed AWS access keys should be rotated or deactivated.

Jenkins administrative credentials should also be treated as sensitive and changed if they were exposed.

---

# 48. Final Project State

The project has successfully demonstrated:

```text
Terraform EKS Provisioning       ✅
EKS Cluster                      ✅
Managed Node Group               ✅
Worker Nodes                     ✅
AWS CLI                          ✅
kubectl                          ✅
EKS Authentication Recovery      ✅
EKS Access Entry                 ✅
Kubernetes Deployment            ✅
Pod Scheduling                   ✅
Docker Image Pull                ✅
Kubernetes Service               ✅
AWS LoadBalancer                 ✅
Application Connectivity         ✅
GitHub Deployment Manifest       ✅
Jenkins Pipeline Design          ✅
```

Remaining enterprise hardening:

```text
Jenkins EC2 IAM Role             ⏳
Terraform-managed EKS Access     ⏳
Remove static Jenkins AWS keys   ⏳
Run Jenkins deployment pipeline  ⏳
Final end-to-end validation      ⏳
```

---

# 49. Final Enterprise Architecture

```text
                         GitHub
                           |
             +-------------+-------------+
             |                           |
             v                           v
      Terraform Code              Application Code
             |                           |
             v                           v
      AWS Infrastructure            Jenkins
             |                           |
       +-----+------+                    |
       |            |                    |
       v            v                    v
      IAM          EKS              kubectl apply
       |            |                    |
       |      Access Entry                |
       |            |                    |
       +------------+--------------------+
                    |
                    v
               EKS Cluster
                    |
             +------+------+
             |             |
             v             v
          Node 1         Node 2
             |             |
             +------+------+
                    |
                    v
              Hotstar Pods
                    |
                    v
            Kubernetes Service
                    |
                    v
             AWS LoadBalancer
                    |
                    v
                  Users
```

---

# 50. Key DevOps Lessons Learned

### Lesson 1 — EKS health and EKS access are different

A cluster can be:

```text
ACTIVE
```

while:

```text
kubectl
```

still fails for a particular identity.

---

### Lesson 2 — AWS authentication and Kubernetes authorization are different

```text
AWS IAM
   |
   +-- Who are you?

EKS Access
   |
   +-- What can you do?
```

Both must be configured correctly.

---

### Lesson 3 — EC2 replacement can expose authentication design problems

If Jenkins depends on static credentials or server-specific configuration, replacing the server can cause access problems.

IAM roles provide a more resilient architecture.

---

### Lesson 4 — Terraform should be the source of truth

Manual AWS configuration can be useful for incident recovery.

But permanent configuration should eventually be represented in:

```text
Terraform
```

so the environment can be reproduced consistently.

---

### Lesson 5 — Separate infrastructure and application pipelines

Infrastructure:

```text
Terraform
```

Application:

```text
Jenkins + kubectl
```

This makes troubleshooting, rollback, ownership, and lifecycle management clearer.

---

### Lesson 6 — A 404 does not necessarily mean infrastructure failure

When:

```text
LoadBalancer → Service → Pod → Application
```

is working, an application can still return:

```text
404
```

because the requested application route does not exist.

Always identify which layer is failing before troubleshooting.

---

# 51. Next Action

The next implementation should **not change the working EKS infrastructure unnecessarily**.

The next controlled step is:

```text
Identify/Create Jenkins IAM Role
        |
        v
Attach role to Jenkins EC2
        |
        v
Add EKS Access Entry to Terraform
        |
        v
Add EKS Access Policy to Terraform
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
Remove static AWS credentials
        |
        v
aws sts get-caller-identity
        |
        v
kubectl get nodes
        |
        v
Run Jenkins Application Deployment Pipeline
```

The original Ubuntu-based Terraform/EKS workflow remains preserved throughout this implementation.
