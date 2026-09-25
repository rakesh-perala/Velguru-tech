# Kubernetes Teaching Methodology

## Beginner → Practical → Enterprise

> **Purpose:** This README is a trainer's guide for teaching Kubernetes to students who are completely new to Kubernetes.

---

# 1. How We Teach Kubernetes

When students enter Kubernetes for the first time, **do not start directly with YAML**.

First explain:

```text
Why Kubernetes?
      ↓
What problem does Kubernetes solve?
      ↓
What is a Kubernetes Cluster?
      ↓
Control Plane + Worker Nodes
      ↓
How does an application run?
      ↓
Container
      ↓
Pod
      ↓
ReplicaSet
      ↓
Deployment
      ↓
Service
      ↓
Other Kubernetes Objects
```

The student should understand:

> **"Why does this object exist?"**

before learning:

> **"How do I write its YAML?"**

---

# 2. Real-Time Story to Start the Class

Suppose we have an e-commerce application:

```text
ShopSphere
```

The application has:

```text
User Service
Product Service
Cart Service
Order Service
Payment Service
Notification Service
```

Initially, developers may run applications manually:

```text
Java Application
       ↓
JAR/WAR
       ↓
Server
       ↓
Application
```

But in production we need:

* High availability
* Scaling
* Self-healing
* Service discovery
* Rolling deployments
* Rollback
* Load balancing
* Resource management
* Monitoring
* Security

This is where Kubernetes becomes useful.

---

# 3. What is Kubernetes?

### Simple Definition

Kubernetes is a **container orchestration platform**.

It helps us:

* Deploy containers
* Run containers
* Scale applications
* Restart failed containers
* Expose applications
* Perform rolling updates
* Manage application workloads

### Trainer Explanation

Tell students:

> "Docker runs containers. Kubernetes manages containers at scale."

Example:

```text
Docker

Container
Container
Container
```

Kubernetes:

```text
Kubernetes Cluster

      Application
          ↓
       Deployment
          ↓
      ReplicaSet
          ↓
     ┌────┴────┐
     ↓         ↓
    Pod       Pod
     ↓         ↓
 Container   Container
```

---

# 4. Kubernetes in One Real-Time Example

Imagine an application is running in one server.

```text
User
 ↓
Application
```

If the server crashes:

```text
Server ❌
Application ❌
```

Users cannot access the application.

With Kubernetes:

```text
             Kubernetes
                  |
          ┌───────┴───────┐
          ↓               ↓
        Pod 1           Pod 2
          ↓               ↓
       Application     Application
```

If Pod 1 crashes:

```text
Pod 1 ❌
```

Kubernetes can create another Pod.

```text
Pod 1 ❌

Pod 2 ✅
Pod 3 ✅
```

This is one of the fundamental ideas students need to understand.

---

# 5. Kubernetes Cluster

A Kubernetes cluster consists mainly of:

```text
Kubernetes Cluster
│
├── Control Plane
│
└── Worker Nodes
```

---

# 6. Control Plane

The Control Plane manages the cluster.

Important components:

```text
Control Plane
│
├── API Server
├── etcd
├── Scheduler
├── Controller Manager
└── Cloud Controller Manager
```

### Simple Explanation

Tell students:

> "Control Plane is the brain of Kubernetes."

---

# 7. Worker Node

Worker Nodes run applications.

```text
Worker Node
│
├── kubelet
├── kube-proxy
└── Container Runtime
```

Applications run inside Pods on worker nodes.

---

# 8. Simple Architecture

```text
                  Kubernetes Cluster
                         |
              ┌──────────┴──────────┐
              │                     │
        Control Plane          Worker Nodes
              │                     │
        ┌─────┴─────┐        ┌──────┴──────┐
        │           │        │             │
     API Server   etcd     Worker 1     Worker 2
                              │             │
                             Pod           Pod
                              │             │
                         Container     Container
```

---

# 9. Important Kubernetes Objects

Students should learn objects one by one.

Recommended order:

```text
1. Pod
2. ReplicaSet
3. Deployment
4. Service
5. Namespace
6. ConfigMap
7. Secret
8. DaemonSet
9. StatefulSet
10. Job
11. CronJob
12. Ingress
13. PersistentVolume
14. PersistentVolumeClaim
15. StorageClass
16. Probes
17. HPA
18. RBAC
19. NetworkPolicy
20. Helm
21. GitOps
22. Enterprise Project
```

---

# 10. The Most Important Relationship

Students should remember this architecture:

```text
Deployment
     ↓
ReplicaSet
     ↓
Pods
     ↓
Containers
```

And:

```text
Service
     ↓
Provides stable access
     ↓
to Pods
```

---

# 11. Object Learning Method

For every Kubernetes object, teach it using the same pattern.

```text
1. What is it?
2. Why do we need it?
3. Real-time example
4. Architecture
5. Basic command
6. YAML
7. YAML explanation
8. Create
9. Verify
10. Troubleshoot
11. Modify
12. Delete
13. Interview questions
14. Enterprise usage
```

This makes the training consistent.

---

# 12. LAB 1 — Kubernetes Introduction

## Objective

Deploy a real application on local Kubernetes.

Application:

```text
Hotstar Application
```

Docker image:

```text
dockerperala/hotstar
```

We use:

```text
Minikube
Docker
kubectl
```

---

# 13. Lab 1 Architecture

```text
Windows
   |
   ↓
WSL2
   |
   ↓
Minikube
   |
   ↓
Kubernetes Cluster
   |
   ↓
Deployment
   |
   ↓
ReplicaSet
   |
   ├───────────┐
   ↓           ↓
 Pod 1       Pod 2
   ↓           ↓
Hotstar     Hotstar
Container   Container
   |
Tomcat :8080
```

For external access:

```text
User
 ↓
Service
 ↓
Hotstar Pods
 ↓
Tomcat :8080
 ↓
/hotstar/
```

---

# 14. Lab 1 Directory

```text
~/k8s/lab/

├── deployment.yaml
└── service.yaml
```

---

# 15. Create Lab Directory

```bash
mkdir -p ~/k8s/lab

cd ~/k8s/lab
```

Verify:

```bash
pwd
```

Expected:

```text
/home/<user>/k8s/lab
```

---

# 16. Start Minikube

```bash
minikube start --driver=docker
```

Verify:

```bash
minikube status
```

Expected:

```text
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

---

# 17. Verify Kubernetes

```bash
kubectl get nodes
```

Example:

```text
NAME       STATUS   ROLES           AGE
minikube   Ready    control-plane   5m
```

Trainer explanation:

> "kubectl is our command-line tool to communicate with the Kubernetes API Server."

---

# 18. Create Deployment

Create:

```text
deployment.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: hotstar-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: hotstar

  template:
    metadata:
      labels:
        app: hotstar

    spec:
      containers:
        - name: hotstar-container
          image: dockerperala/hotstar
          ports:
            - containerPort: 8080
```

Apply:

```bash
kubectl apply -f deployment.yaml
```

---

# 19. Verify Deployment

```bash
kubectl get deployments
```

Expected:

```text
NAME                 READY   UP-TO-DATE   AVAILABLE
hotstar-deployment   2/2     2            2
```

---

# 20. Verify ReplicaSet

```bash
kubectl get replicasets
```

Expected:

```text
NAME                            DESIRED   CURRENT   READY
hotstar-deployment-xxxxx        2         2         2
```

Trainer explanation:

> "We created a Deployment, but Kubernetes created a ReplicaSet for us."

---

# 21. Verify Pods

```bash
kubectl get pods
```

Expected:

```text
NAME                                  READY   STATUS
hotstar-deployment-xxxxx-abc12        1/1     Running
hotstar-deployment-xxxxx-def34        1/1     Running
```

Now explain:

```text
Deployment
    ↓
ReplicaSet
    ↓
2 Pods
    ↓
2 Containers
```

---

# 22. Why Two Replicas?

We configured:

```yaml
replicas: 2
```

Therefore Kubernetes maintains:

```text
Pod 1
Pod 2
```

If one Pod fails:

```text
Pod 1 ❌
Pod 2 ✅
```

Deployment/ReplicaSet attempts to maintain the desired number of replicas.

The desired state is:

```text
2 Pods
```

---

# 23. Test Pod Logs

Find Pod:

```bash
kubectl get pods
```

Then:

```bash
kubectl logs <pod-name>
```

Example:

```bash
kubectl logs hotstar-deployment-xxxxx-abc12
```

You may see:

```text
Apache Tomcat
Starting ProtocolHandler ["http-nio-8080"]
Server startup
```

Trainer explanation:

> "The application is actually running inside the container. Kubernetes is managing that container through the Pod."

---

# 24. Check Pod Details

```bash
kubectl describe pod <pod-name>
```

This is one of the most important troubleshooting commands.

Students should learn to look at:

```text
Events
Status
Containers
Image
Ports
Node
Conditions
```

---

# 25. Important Concept — containerPort

Inside YAML:

```yaml
ports:
  - containerPort: 8080
```

Explain carefully:

> `containerPort` documents the port on which the application inside the container listens.

It does **not automatically expose the application to the Internet**.

This distinction is very important.

---

# 26. Create Service

Create:

```text
service.yaml
```

```yaml
apiVersion: v1
kind: Service

metadata:
  name: hotstar-service

spec:
  type: NodePort

  selector:
    app: hotstar

  ports:
    - port: 8080
      targetPort: 8080
      nodePort: 30080
```

Apply:

```bash
kubectl apply -f service.yaml
```

---

# 27. Understand Service Ports

Students often confuse these three ports.

```text
Service

port
 ↓
8080

targetPort
 ↓
8080

nodePort
 ↓
30080
```

Meaning:

```text
Node :30080
      ↓
Service :8080
      ↓
Pod :8080
      ↓
Container :8080
```

---

# 28. Verify Service

```bash
kubectl get service
```

Example:

```text
NAME             TYPE       CLUSTER-IP     PORT(S)
hotstar-service  NodePort   10.x.x.x       8080:30080/TCP
```

---

# 29. Check Service Endpoints

```bash
kubectl get endpoints hotstar-service
```

You should see Pod IPs.

Example:

```text
10.244.0.14:8080
10.244.0.15:8080
```

Modern Kubernetes versions may recommend EndpointSlice:

```bash
kubectl get endpointslice \
  -l kubernetes.io/service-name=hotstar-service
```

---

# 30. Application Context Path

The application is deployed as:

```text
hotstar.war
```

inside:

```text
/usr/local/tomcat/webapps/
```

Therefore Tomcat exposes:

```text
/hotstar/
```

Not necessarily:

```text
/
```

Test inside Pod:

```bash
kubectl exec -it <pod-name> -- \
curl -I http://localhost:8080/hotstar/
```

Expected:

```text
HTTP/1.1 200
```

If you test:

```bash
kubectl exec -it <pod-name> -- \
curl -I http://localhost:8080
```

you may receive:

```text
HTTP/1.1 404
```

That does not necessarily mean Tomcat is down.

It may simply mean the application is available under:

```text
/hotstar/
```

---

# 31. Port Forwarding

For local testing:

```bash
kubectl port-forward service/hotstar-service 8080:8080
```

Now access:

```text
http://localhost:8080/hotstar/
```

Test:

```bash
curl -I http://127.0.0.1:8080/hotstar/
```

Expected:

```text
HTTP/1.1 200
```

---

# 32. What Port Forwarding Actually Does

```text
Browser
   |
   | localhost:8080
   ↓
kubectl port-forward
   |
   ↓
Service :8080
   |
   ↓
Pod :8080
   |
   ↓
Tomcat
   |
   ↓
/hotstar/
```

Tell students:

> "Port-forward is mainly a temporary troubleshooting and testing mechanism. It is not normally how we expose production applications."

---

# 33. NodePort vs Port Forward

| Feature                 | NodePort                          | Port Forward  |
| ----------------------- | --------------------------------- | ------------- |
| Purpose                 | Expose Service                    | Local testing |
| Production exposure     | Possible, but often not preferred | No            |
| Port                    | 30080                             | Local 8080    |
| Kubernetes Service      | Yes                               | Yes           |
| Temporary               | No                                | Usually yes   |
| Enterprise common usage | Limited                           | Debugging     |

---

# 34. Common Lab Error

Students may receive:

```text
provided port is already allocated
```

Example:

```text
spec.ports[0].nodePort:
Invalid value: 30080:
provided port is already allocated
```

Check:

```bash
kubectl get services -A
```

If another Service is using:

```text
30080
```

either delete the unused Service:

```bash
kubectl delete service <service-name>
```

or choose another NodePort:

```yaml
nodePort: 30081
```

---

# 35. Important Teaching Point

Never tell students:

> "30080 is the Hotstar port."

Instead say:

```text
8080 = Application/Tomcat port

8080 = Service port

8080 = Service targetPort

30080 = NodePort
```

The numbers can be different.

Example:

```yaml
port: 80
targetPort: 8080
nodePort: 30080
```

Traffic:

```text
User
 ↓
Node :30080
 ↓
Service :80
 ↓
Pod :8080
```

---

# 36. LAB 2 — Deploy the Same Application on AWS EKS

After students understand the local Kubernetes flow, move to AWS.

The purpose is **not to teach every AWS EKS feature yet**.

The purpose is to show:

> "The Kubernetes concepts remain the same, but the infrastructure is now running in AWS."

---

# 37. Local Kubernetes vs EKS

Local:

```text
Laptop
 ↓
Minikube
 ↓
Kubernetes
 ↓
Pods
```

AWS:

```text
AWS
 ↓
EKS
 ↓
Worker Nodes
 ↓
Pods
```

The Kubernetes objects remain familiar:

```text
Deployment
ReplicaSet
Pod
Service
```

---

# 38. EKS Prerequisites

Install/configure:

```text
AWS CLI
kubectl
eksctl
```

Configure AWS:

```bash
aws configure
```

Verify:

```bash
aws sts get-caller-identity
```

Set region:

```bash
export AWS_REGION=ap-south-1
```

---

# 39. Create EKS Cluster

Example training cluster:

```bash
eksctl create cluster \
  --name hotstar-eks \
  --region ap-south-1 \
  --nodes 2 \
  --node-type t3.medium
```

Verify:

```bash
kubectl get nodes
```

---

# 40. Connect kubectl to EKS

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name hotstar-eks
```

Verify:

```bash
kubectl config current-context
```

Then:

```bash
kubectl get nodes
```

---

# 41. Deploy Same Deployment

Use the same:

```text
deployment.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: hotstar-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: hotstar

  template:
    metadata:
      labels:
        app: hotstar

    spec:
      containers:
        - name: hotstar-container
          image: dockerperala/hotstar
          ports:
            - containerPort: 8080
```

Apply:

```bash
kubectl apply -f deployment.yaml
```

Verify:

```bash
kubectl get pods
```

---

# 42. EKS Service

For the beginner EKS lab, use:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: hotstar-service

spec:
  type: LoadBalancer

  selector:
    app: hotstar

  ports:
    - port: 80
      targetPort: 8080
```

Apply:

```bash
kubectl apply -f service.yaml
```

---

# 43. EKS Traffic Flow

```text
Internet
   |
   ↓
AWS Load Balancer
   |
   ↓
Kubernetes Service
   |
   | :80
   ↓
Pod
   |
   | :8080
   ↓
Tomcat
   |
   ↓
/hotstar/
```

This is an important transition for students:

```text
Minikube
   ↓
NodePort
```

then:

```text
EKS
   ↓
LoadBalancer
```

---

# 44. Check Load Balancer

```bash
kubectl get service hotstar-service
```

Initially:

```text
EXTERNAL-IP   <pending>
```

Wait for AWS provisioning.

Then:

```bash
kubectl get service hotstar-service
```

You should receive an external hostname/address depending on the EKS networking setup.

---

# 45. Retrieve Load Balancer Hostname

```bash
kubectl get service hotstar-service \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

Test:

```bash
curl -I http://<LOAD_BALANCER_HOSTNAME>/hotstar/
```

Expected:

```text
HTTP/1.1 200
```

Browser:

```text
http://<LOAD_BALANCER_HOSTNAME>/hotstar/
```

---

# 46. Important EKS Teaching Note

For beginner training:

```text
Service type LoadBalancer
```

is enough to demonstrate the basic concept.

For enterprise EKS training, later teach:

```text
AWS Load Balancer Controller
        ↓
Ingress
        ↓
ALB
        ↓
Services
        ↓
Pods
```

Do not overload beginners with:

* Ingress
* ALB
* TargetGroupBinding
* IAM Roles for Service Accounts
* NetworkPolicy
* HPA
* Helm

during the first Service lesson.

Those should come later.

---

# 47. Now Start Kubernetes Objects One by One

After the two introduction labs, start the real object training.

---

# 48. OBJECT 1 — POD

First question:

> What is a Pod?

Simple answer:

> A Pod is the smallest deployable unit in Kubernetes.

Architecture:

```text
Pod
 |
 └── Container
       |
       └── Application
```

Basic command:

```bash
kubectl run nginx --image=nginx
```

Verify:

```bash
kubectl get pods
```

Detailed investigation:

```bash
kubectl describe pod nginx
```

Logs:

```bash
kubectl logs nginx
```

Execute:

```bash
kubectl exec -it nginx -- /bin/bash
```

Then teach:

```text
Pod lifecycle
Pod IP
Pod restart
Pod deletion
Pod recreation
Pod networking
Pod YAML
Multi-container Pod
Init container
```

---

# 49. OBJECT 2 — REPLICASET

Question:

> Why do we need ReplicaSet?

Imagine:

```text
Pod 1
```

If Pod 1 disappears:

```text
No Pod
```

ReplicaSet maintains the desired number.

Example:

```yaml
replicas: 3
```

Kubernetes maintains:

```text
Pod 1
Pod 2
Pod 3
```

Teach:

```bash
kubectl get rs
kubectl describe rs
```

---

# 50. OBJECT 3 — DEPLOYMENT

Question:

> ReplicaSet can maintain Pods, but how do we manage application releases?

Deployment provides:

* Declarative updates
* Rolling updates
* Rollbacks
* Replica management

Relationship:

```text
Deployment
      ↓
ReplicaSet
      ↓
Pods
```

Teach:

```bash
kubectl get deployment
kubectl rollout status deployment/<name>
kubectl rollout history deployment/<name>
kubectl rollout undo deployment/<name>
```

---

# 51. OBJECT 4 — SERVICE

Question:

> Pods are temporary. How do users reliably access them?

Pod:

```text
Pod IP
10.244.0.10
```

If Pod is recreated:

```text
New Pod IP
10.244.0.20
```

Therefore we need:

```text
Service
```

Architecture:

```text
Client
  |
  ↓
Service
  |
  ├── Pod
  ├── Pod
  └── Pod
```

Teach:

```text
ClusterIP
NodePort
LoadBalancer
```

Later:

```text
Ingress
```

---

# 52. OBJECT 5 — NAMESPACE

Teach:

```text
Why do we need isolation?
```

Example:

```text
default
dev
test
staging
prod
monitoring
```

Commands:

```bash
kubectl get namespaces
kubectl create namespace dev
kubectl get pods -n dev
```

---

# 53. OBJECT 6 — CONFIGMAP

Problem:

Application configuration should not always be hard-coded.

Example:

```text
DATABASE_HOST
DATABASE_PORT
APPLICATION_MODE
```

ConfigMap:

```text
Application
    ↑
ConfigMap
```

Teach:

* Environment variables
* Config files
* Updating configuration

---

# 54. OBJECT 7 — SECRET

Used for sensitive values such as:

```text
Username
Password
Tokens
Credentials
```

Important teaching point:

> Kubernetes Secret is intended for sensitive configuration, but Base64 encoding is not encryption.

Later teach:

```text
AWS Secrets Manager
External Secrets
Vault
```

for enterprise environments.

---

# 55. OBJECT 8 — DAEMONSET

Question:

> What if we need one Pod on every node?

Example:

```text
Logging Agent
Monitoring Agent
Security Agent
```

Architecture:

```text
Node 1 → Logging Pod
Node 2 → Logging Pod
Node 3 → Logging Pod
```

This is where students understand why DaemonSet exists.

---

# 56. OBJECT 9 — STATEFULSET

Use for workloads requiring stable identity/storage.

Examples:

```text
PostgreSQL
MySQL
Kafka
Redis
```

Concepts:

```text
Stable Pod name
Stable network identity
Persistent storage
Ordered operations
```

Example:

```text
postgres-0
postgres-1
postgres-2
```

---

# 57. OBJECT 10 — JOB

Used for tasks that should complete.

Example:

```text
Database migration
Batch processing
Data processing
```

Architecture:

```text
Job
 ↓
Pod
 ↓
Task
 ↓
Completed
```

---

# 58. OBJECT 11 — CRONJOB

Used for scheduled Jobs.

Examples:

```text
Every day at 2 AM
Every hour
Every Monday
```

Architecture:

```text
CronJob
   ↓
Job
   ↓
Pod
   ↓
Task
```

---

# 59. OBJECT 12 — INGRESS

When students understand:

```text
Service
```

teach:

```text
Ingress
```

Example:

```text
shop.example.com
        |
        ↓
      Ingress
     /       \
    ↓         ↓
User Service Product Service
```

Later in EKS:

```text
Ingress
   ↓
AWS Load Balancer Controller
   ↓
ALB
```

---

# 60. STORAGE

After networking basics, teach:

```text
Volume
 ↓
PersistentVolume
 ↓
PersistentVolumeClaim
 ↓
StorageClass
```

Real-time:

```text
Application
    ↓
PVC
    ↓
PV
    ↓
AWS EBS/EFS
```

---

# 61. PROBES

Teach application health.

```text
Liveness Probe
Readiness Probe
Startup Probe
```

Simple difference:

```text
Liveness
"Is the application alive?"

Readiness
"Can the application receive traffic?"

Startup
"Has the application finished starting?"
```

---

# 62. HPA

Horizontal Pod Autoscaler.

Example:

```text
Normal traffic
   ↓
2 Pods
```

High traffic:

```text
CPU ↑
   ↓
HPA
   ↓
3 Pods
   ↓
4 Pods
   ↓
5 Pods
```

Teach:

```text
CPU based scaling
Memory based scaling
Metrics Server
minReplicas
maxReplicas
```

---

# 63. RBAC

Teach:

```text
Authentication
Authorization
RBAC
Role
ClusterRole
RoleBinding
ClusterRoleBinding
ServiceAccount
```

Real-time example:

```text
Developer
   ↓
Can read Pods

Developer
   X
Cannot delete production resources
```

---

# 64. NETWORKING

Later teach:

```text
Pod networking
Pod IP
Service IP
ClusterIP
DNS
CoreDNS
NetworkPolicy
Ingress
```

Students should understand:

```text
Pod → Pod
Pod → Service
Pod → Internet
Internet → Ingress
```

---

# 65. HELM

Only after students understand Kubernetes YAML.

Do not start Kubernetes with Helm.

First:

```text
Understand Kubernetes
       ↓
Understand YAML
       ↓
Understand Objects
       ↓
Understand Relationships
       ↓
Then Helm
```

Teach:

```text
Chart
Values
Templates
Release
Repository
```

---

# 66. GitOps

After Helm:

```text
Git
 ↓
GitOps
 ↓
Argo CD
 ↓
Kubernetes
```

Enterprise flow:

```text
Developer
   ↓
Git
   ↓
CI
   ↓
Container Image
   ↓
Helm
   ↓
GitOps Repository
   ↓
Argo CD
   ↓
Kubernetes
```

---

# 67. Final Enterprise Architecture

After students complete all objects, show them the bigger picture:

```text
                    Developer
                       |
                       ↓
                      Git
                       |
                       ↓
                      CI/CD
                       |
              ┌────────┴────────┐
              ↓                 ↓
          Docker Image        Helm
              ↓                 ↓
             ECR            GitOps Repo
                                |
                                ↓
                             Argo CD
                                |
                                ↓
                         Kubernetes / EKS
                                |
             ┌──────────────────┼──────────────────┐
             ↓                  ↓                  ↓
        Deployment           Service            Ingress
             ↓                  ↓                  ↓
        ReplicaSet          Networking           ALB
             ↓
           Pods
             |
       ┌─────┴─────┐
       ↓           ↓
   Container   Container
```

---

# 68. How a Trainer Should Explain Every Object

Use this exact teaching pattern.

### Step 1 — Problem

Ask students:

> "What problem do we have?"

### Step 2 — Solution

Explain:

> "Kubernetes provides this object to solve that problem."

### Step 3 — Real-Time Example

Give an example from:

```text
E-commerce
Banking
Netflix-like application
Payment system
Monitoring
Logging
```

### Step 4 — Architecture

Draw:

```text
User
 ↓
Object
 ↓
Pod
 ↓
Container
```

### Step 5 — Command

Show the simplest command.

### Step 6 — YAML

Create the YAML.

### Step 7 — Explain Every Line

Never give YAML and say:

> "Just remember this."

Instead explain:

```yaml
apiVersion:
kind:
metadata:
spec:
selector:
template:
containers:
image:
ports:
```

### Step 8 — Hands-On

Students create the resource.

### Step 9 — Verify

Use:

```bash
kubectl get
kubectl describe
kubectl logs
kubectl exec
```

### Step 10 — Break It

Intentionally create a problem.

Examples:

```text
Wrong image
Wrong label
Wrong selector
Wrong port
Wrong namespace
Wrong configuration
```

### Step 11 — Troubleshoot

Teach the debugging thought process.

### Step 12 — Interview Question

Finish with interview questions.

---

# 69. Kubernetes Troubleshooting Framework

Teach students this flow:

```text
Application not working
        |
        ↓
kubectl get pods
        |
        ↓
Pod Running?
    /       \
  NO         YES
  |           |
  ↓           ↓
describe    logs
  |           |
  ↓           ↓
Events      Application
              |
              ↓
        Check Service
              |
              ↓
        Check Endpoints
              |
              ↓
        Check Port
              |
              ↓
        Check Ingress/LB
```

Important commands:

```bash
kubectl get pods
kubectl describe pod <pod>
kubectl logs <pod>
kubectl get svc
kubectl describe svc <service>
kubectl get endpoints
kubectl get endpointslice
kubectl get events
kubectl get all
```

---

# 70. Trainer Golden Rule

Never teach Kubernetes as:

```text
YAML → memorize → next topic
```

Teach it as:

```text
Problem
   ↓
Why?
   ↓
Kubernetes Solution
   ↓
Object
   ↓
Architecture
   ↓
YAML
   ↓
Command
   ↓
Hands-On
   ↓
Failure
   ↓
Troubleshooting
   ↓
Real-Time Usage
   ↓
Interview
```

---

# 71. Recommended Training Sequence

## Phase 1 — Kubernetes Introduction

```text
Lab 1
Kubernetes Introduction + Minikube
```

```text
Lab 2
Same Application on AWS EKS
```

---

## Phase 2 — Core Objects

```text
Lab 3
Pod

Lab 4
ReplicaSet

Lab 5
Deployment

Lab 6
Service

Lab 7
Namespace

Lab 8
ConfigMap

Lab 9
Secret
```

---

## Phase 3 — Workloads

```text
Lab 10
DaemonSet

Lab 11
StatefulSet

Lab 12
Job

Lab 13
CronJob
```

---

## Phase 4 — Networking

```text
Lab 14
ClusterIP

Lab 15
NodePort

Lab 16
LoadBalancer

Lab 17
Ingress

Lab 18
DNS

Lab 19
NetworkPolicy
```

---

## Phase 5 — Storage

```text
Lab 20
Volume

Lab 21
PV

Lab 22
PVC

Lab 23
StorageClass

Lab 24
AWS EBS/EFS
```

---

## Phase 6 — Production Features

```text
Lab 25
Liveness Probe

Lab 26
Readiness Probe

Lab 27
Startup Probe

Lab 28
HPA

Lab 29
Resource Requests/Limits

Lab 30
RBAC
```

---

## Phase 7 — Enterprise Kubernetes

```text
Lab 31
Helm

Lab 32
Helm with multiple environments

Lab 33
AWS Load Balancer Controller

Lab 34
EKS Networking

Lab 35
Monitoring

Lab 36
Logging

Lab 37
Prometheus/Grafana

Lab 38
Loki

Lab 39
GitOps

Lab 40
Argo CD
```

---

# 72. Final Real-Time Project

After all concepts:

```text
Build an Enterprise E-Commerce Platform
```

Architecture:

```text
                    Internet
                       |
                       ↓
                      ALB
                       |
                    Ingress
                       |
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
   User Service   Product Service   Order Service
        |              |              |
        ↓              ↓              ↓
       Pods           Pods           Pods
        |              |              |
        └──────────────┼──────────────┘
                       |
                  AWS Services
                       |
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
       RDS            EBS/EFS       Secrets
```

CI/CD:

```text
Developer
    ↓
Git
    ↓
Jenkins
    ↓
Maven
    ↓
SonarQube
    ↓
Docker
    ↓
ECR
    ↓
Helm
    ↓
GitOps
    ↓
Argo CD
    ↓
EKS
```

Monitoring:

```text
EKS
 |
 ├── Prometheus
 ├── Grafana
 ├── Loki
 └── Alloy
```

---

# 73. One-Minute Kubernetes Explanation for Students

At the end of the introductory class, ask students:

> "Explain Kubernetes in your own words."

The expected understanding should be approximately:

```text
Kubernetes is a container orchestration platform.

It manages containerized applications.

A Kubernetes cluster contains a Control Plane
and Worker Nodes.

Applications run inside Pods.

Deployments manage ReplicaSets.

ReplicaSets maintain the required number of Pods.

Services provide stable network access to Pods.

Ingress manages HTTP/HTTPS routing.

ConfigMaps and Secrets provide configuration.

StatefulSets manage stateful applications.

DaemonSets run workloads on nodes.

Jobs and CronJobs run tasks.

Kubernetes can scale applications, replace failed Pods,
perform rolling updates and help maintain the desired state.
```

---

# 74. Trainer Final Rule

The goal is **not**:

```text
Student can write YAML.
```

The goal is:

```text
Student sees a production problem
        ↓
Understands the problem
        ↓
Chooses the correct Kubernetes object
        ↓
Creates it
        ↓
Validates it
        ↓
Troubleshoots it
        ↓
Explains why it is required
```

That is the difference between:

```text
Kubernetes YAML memorization
```

and:

```text
Kubernetes Engineering
```

---

# 75. Teaching Philosophy

```text
Understand → Practice → Break → Troubleshoot → Explain
```

For every Kubernetes topic:

```text
WHAT?
WHY?
WHERE?
HOW?
REAL-TIME?
FAILURE?
TROUBLESHOOTING?
ENTERPRISE?
INTERVIEW?
```

If a student can answer all nine, move to the next Kubernetes object.
