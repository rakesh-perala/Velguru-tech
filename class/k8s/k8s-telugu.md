# 🚀 Kubernetes Architecture – Simple Telugu Explanation

> **Audience:** Kubernetes Beginners / DevOps Students / Junior Engineers
> **Language:** Simple Telugu + English Technical Terms
> **Teaching Style:** Trainer explains to Junior Engineer
> **Goal:** Kubernetes Architecture ని basic నుంచి real-time level వరకు అర్థం చేసుకోవడం

---

# 📚 Table of Contents

1. Kubernetes అంటే ఏమిటి?
2. ఎందుకు Kubernetes Architecture అవసరం?
3. Real-Time Example – Shopping Application
4. Kubernetes Cluster అంటే ఏమిటి?
5. Kubernetes Architecture Overview
6. Control Plane
7. Worker Node
8. Control Plane Components
9. Worker Node Components
10. Complete Request Flow
11. Pod Creation Flow
12. Real-Time Example
13. Important Components Summary
14. Troubleshooting Commands
15. Interview Questions
16. Trainer Explanation Summary

---

# 1. Kubernetes అంటే ఏమిటి?

## Simple Definition

**Kubernetes అనేది containers ని deploy, manage, scale మరియు monitor చేయడానికి ఉపయోగించే container orchestration platform.**

సింపుల్‌గా చెప్పాలంటే:

మన application Docker container లో run అవుతుంది.

కానీ production లో మనకు చాలా containers ఉంటాయి.

ఉదాహరణకు:

```text
User Service
Product Service
Cart Service
Order Service
Payment Service
Notification Service
```

ప్రతి service కి containers ఉంటాయి.

ఈ containers ని manually manage చేయడం కష్టం.

అందుకే Kubernetes ఉపయోగిస్తాము.

## Kubernetes ఏమి చేస్తుంది?

Kubernetes మనకు ఈ పనులు చేస్తుంది:

* Application deploy చేయడం
* Containers run చేయడం
* Failed containers restart చేయడం
* Multiple replicas maintain చేయడం
* Application scaling చేయడం
* Service discovery అందించడం
* Load balancing చేయడం
* Rolling updates చేయడం
* Self-healing అందించడం

---

# 2. ఎందుకు Kubernetes Architecture అవసరం?

ముందుగా ఒక problem చూద్దాం.

## Without Kubernetes

మన దగ్గర ఒక application ఉంది:

```text
Application
    |
    v
Docker Container
```

Container crash అయితే?

```text
Container Crashed
       |
       v
Manual Restart
```

Traffic పెరిగితే?

```text
1 Container
     |
     v
Manual Scaling
     |
     v
3 Containers
```

ఇది production లో difficult.

మనం manually:

* Container status check చేయాలి
* Failed container restart చేయాలి
* New containers create చేయాలి
* Traffic distribute చేయాలి
* Deployment updates చేయాలి

## With Kubernetes

```text
Kubernetes
    |
    +-- Container Restart
    +-- Scaling
    +-- Load Balancing
    +-- Rolling Update
    +-- Self Healing
```

Kubernetes ఈ పనులను automation ద్వారా నిర్వహిస్తుంది.

---

# 3. Real-Time Example – Shopping Application

మనము ఒక e-commerce application తీసుకుందాం.

Application పేరు:

```text
ShopSphere
```

దీనిలో services:

```text
ShopSphere
    |
    +-- User Service
    +-- Product Service
    +-- Cart Service
    +-- Order Service
    +-- Payment Service
```

ప్రతి service container లో run అవుతుంది.

## Business Requirement

మన application కి:

* High availability కావాలి
* Application crash అయినా service available ఉండాలి
* Traffic పెరిగితే replicas పెరగాలి
* Deployment సమయంలో downtime తగ్గాలి
* Developers code update చేసినప్పుడు new version deploy కావాలి

ఈ requirements కోసం Kubernetes ఉపయోగించవచ్చు.

---

# 4. Kubernetes Cluster అంటే ఏమిటి?

## Definition

**Kubernetes Cluster అనేది కలిసి పనిచేసే Control Plane మరియు Worker Nodes సమూహం.**

సింపుల్‌గా:

```text
Kubernetes Cluster
       |
       +-- Control Plane
       |
       +-- Worker Node
       |
       +-- Worker Node
       |
       +-- Worker Node
```

## Cluster లో రెండు ప్రధాన భాగాలు

1. Control Plane
2. Worker Node

```text
                Kubernetes Cluster
                       |
          +------------+------------+
          |                         |
          v                         v
    Control Plane              Worker Nodes
    (Management)               (Application Run)
```

### Control Plane

Control Plane cluster ని manage చేస్తుంది.

### Worker Node

Worker Node application containers ని run చేస్తుంది.

---

# 5. Kubernetes Architecture Overview

## High-Level Architecture

```text
                       Kubernetes Cluster
                              |
             +----------------+----------------+
             |                                 |
             v                                 v
       CONTROL PLANE                       WORKER NODE
       (Brain)                             (Application)
             |                                 |
    +--------+---------+              +--------+---------+
    |        |         |              |        |         |
    v        v         v              v        v         v
 API     Scheduler  Controller     Kubelet  Kube-proxy  Container
Server              Manager                              Runtime
    |                                                 |
    v                                                 v
 etcd                                             Pods
```

## Easy Explanation

* **Control Plane** → ఏం చేయాలో నిర్ణయిస్తుంది.
* **API Server** → Kubernetes తో communication చేస్తుంది.
* **Scheduler** → Pod ఏ Worker Node లో run అవ్వాలో నిర్ణయిస్తుంది.
* **Controller Manager** → Desired state మరియు actual state ని match చేస్తుంది.
* **etcd** → Cluster information store చేస్తుంది.
* **Worker Node** → Application Pods ని run చేస్తుంది.
* **Kubelet** → Node లో Pods సరిగ్గా run అవుతున్నాయా చూస్తుంది.
* **Container Runtime** → Containers ని run చేస్తుంది.
* **Kube-proxy** → Network communication కి సహాయం చేస్తుంది.

---

# 6. Control Plane అంటే ఏమిటి?

## Simple Definition

**Control Plane అనేది Kubernetes Cluster కి brain లాంటిది.**

Control Plane application containers ని సాధారణంగా స్వయంగా run చేయదు.

ఇది cluster ని control మరియు manage చేస్తుంది.

## Real-Time Example

ఒక school ని ఊహించుకోండి.

```text
School Principal
       |
       v
Instructions
       |
       v
Teachers and Staff
```

ఇక్కడ:

```text
Principal = Control Plane
Teachers/Staff = Worker Nodes
```

Control Plane నిర్ణయాలు తీసుకుంటుంది.

Worker Nodes ఆ instructions ప్రకారం application run చేస్తాయి.

---

# 7. Control Plane Components

Control Plane లో ముఖ్యమైన components:

```text
Control Plane
    |
    +-- kube-apiserver
    +-- etcd
    +-- kube-scheduler
    +-- kube-controller-manager
    +-- cloud-controller-manager (Optional)
```

---

## 7.1 kube-apiserver

### What is it?

`kube-apiserver` అనేది Kubernetes cluster కి main entry point.

మనము Kubernetes తో interact అయ్యేటప్పుడు API Server ద్వారా communication జరుగుతుంది.

### Example Commands

```bash
kubectl get pods
kubectl get nodes
kubectl apply -f deployment.yaml
kubectl delete pod nginx
```

ఈ commands Kubernetes API Server కి request పంపుతాయి.

### Flow

```text
Developer
    |
    v
kubectl
    |
    v
kube-apiserver
    |
    v
Kubernetes Components
```

### Trainer Explanation

Junior కి ఇలా చెప్పాలి:

> "నువ్వు Kubernetes కి ఏ command ఇచ్చినా, అది direct గా Worker Node కి వెళ్లదు. ముందుగా API Server కి వెళ్తుంది. API Server ఆ request ని process చేసి అవసరమైన components కి communicate చేస్తుంది."

### Important Points

* Kubernetes API expose చేస్తుంది.
* Authentication చేయవచ్చు.
* Authorization చేయవచ్చు.
* API requests validate చేస్తుంది.
* Cluster state changes కి central entry point.

---

## 7.2 etcd

### What is etcd?

`etcd` అనేది Kubernetes cluster యొక్క distributed key-value data store.

ఇందులో cluster కి సంబంధించిన important information store అవుతుంది.

### etcd లో ఏమి ఉంటుంది?

ఉదాహరణకు:

* Pods information
* Deployments information
* Services information
* Configurations
* Cluster state
* Secrets metadata and values, depending on configuration

### Simple Example

```text
Kubernetes Cluster Information
              |
              v
             etcd
```

### Trainer Explanation

> "etcd ని Kubernetes database లాగా అర్థం చేసుకోండి. Kubernetes objects గురించి state information ఇక్కడ store అవుతుంది."

### Important Note

`etcd` సాధారణ application database కాదు.

ఇది Kubernetes control-plane state కోసం ప్రత్యేకంగా ఉపయోగించే data store.

### Production Best Practices

* etcd backup తీసుకోవాలి.
* Access secure చేయాలి.
* Encryption at rest configure చేయాలి.
* High availability కోసం multiple members ఉపయోగించవచ్చు.

---

## 7.3 kube-scheduler

### What is kube-scheduler?

**Scheduler అనేది కొత్త Pod ఏ Worker Node లో run అవ్వాలో select చేస్తుంది.**

### Example

మన cluster లో 3 Worker Nodes ఉన్నాయి.

```text
Worker Node 1
Worker Node 2
Worker Node 3
```

కొత్త Pod create చేశాము.

```text
New Pod
   |
   v
Scheduler
   |
   v
Suitable Worker Node
```

Scheduler ఈ విషయాలు consider చేయవచ్చు:

* Available CPU
* Available memory
* Resource requests
* Node labels
* Taints and tolerations
* Affinity rules
* Pod placement constraints

### Important Point

Scheduler సాధారణంగా container ని direct గా run చేయదు.

ఇది Pod placement నిర్ణయం తీసుకుంటుంది.

---

## 7.4 kube-controller-manager

### What is it?

Controller Manager వివిధ controllers ని run చేస్తుంది.

Controllers:

* Desired state ని observe చేస్తాయి.
* Actual state ని check చేస్తాయి.
* Difference ఉంటే corrective action తీసుకుంటాయి.

## Desired State vs Actual State

మనకు 3 replicas కావాలి.

```text
Desired State = 3 Pods
Actual State  = 2 Pods
```

Controller difference గుర్తిస్తుంది.

```text
Desired = 3
Actual  = 2
    |
    v
Create 1 More Pod
```

### Real-Time Example

```text
Deployment
    |
    v
Required Replicas = 3
    |
    v
One Pod Deleted
    |
    v
Controller Detects Difference
    |
    v
New Pod Created
```

### Trainer Explanation

> "మనము Kubernetes కి మనకు ఎన్ని replicas కావాలో చెబుతాము. Actual గా ఎన్ని running లో ఉన్నాయో Kubernetes check చేస్తుంది. Difference ఉంటే controllers correct చేస్తాయి."

---

## 7.5 cloud-controller-manager

### What is it?

Cloud environment లో Kubernetes ని cloud provider services తో integrate చేయడానికి `cloud-controller-manager` ఉపయోగించబడుతుంది.

ఉదాహరణకు AWS లో:

* Load Balancers
* Cloud provider node information
* Cloud routes
* Cloud-specific integrations

### Important Note

ఇది cloud setup మరియు Kubernetes version మీద ఆధారపడి ఉండవచ్చు.

---

# 8. Worker Node అంటే ఏమిటి?

## Definition

**Worker Node అనేది application Pods మరియు containers run అయ్యే machine.**

Worker Node కావచ్చు:

* Virtual Machine
* Cloud EC2 Instance
* Physical Server
* Managed Kubernetes Node

## Example

```text
Kubernetes Cluster
       |
       +-- Worker Node 1
       |      |
       |      +-- Pod
       |      +-- Pod
       |
       +-- Worker Node 2
              |
              +-- Pod
              +-- Pod
```

### Trainer Explanation

> "Control Plane ఏం చేయాలో decide చేస్తుంది. Worker Node ఆ application ని actual గా run చేస్తుంది."

---

# 9. Worker Node Components

Worker Node లో ముఖ్యమైన components:

```text
Worker Node
    |
    +-- kubelet
    +-- kube-proxy
    +-- Container Runtime
    +-- Pods
```

---

## 9.1 kubelet

### What is kubelet?

`kubelet` అనేది ప్రతి Worker Node లో run అయ్యే agent.

ఇది Control Plane నుంచి వచ్చిన Pod specifications ప్రకారం containers run అవుతున్నాయా అని చూసుకుంటుంది.

### Responsibilities

* Pod specification చదవడం
* Containers run చేయడానికి container runtime తో communicate చేయడం
* Container health/status report చేయడం
* Failed containers restart చేయడానికి సహాయం చేయడం
* Node మరియు Pod status API Server కి report చేయడం

### Flow

```text
Control Plane
      |
      v
API Server
      |
      v
kubelet
      |
      v
Container Runtime
      |
      v
Container
```

### Important Point

Kubelet ప్రతి Worker Node లో ఉండే ముఖ్యమైన agent.

---

## 9.2 Container Runtime

### What is Container Runtime?

Container Runtime అనేది containers ని actual గా create మరియు run చేసే software.

Kubernetes సాధారణంగా CRI-compatible runtime తో పని చేస్తుంది.

Examples:

* containerd
* CRI-O

### Flow

```text
kubelet
    |
    v
Container Runtime
    |
    v
Container
```

### Example

మన application image:

```text
nginx:latest
```

Container Runtime ఆ image ఆధారంగా container create చేసి run చేస్తుంది.

### Important Note

Kubernetes architecture లో Docker Engine మరియు Kubernetes container runtime ఒకటే అని assume చేయకూడదు.

Modern Kubernetes environments లో `containerd` లేదా `CRI-O` వంటి runtimes సాధారణంగా ఉపయోగిస్తారు.

---

## 9.3 kube-proxy

### What is kube-proxy?

`kube-proxy` Node లో Kubernetes Service networking కి సహాయం చేసే component.

ఇది Service traffic ని సరైన backend Pods వైపు పంపడానికి networking rules నిర్వహించడంలో సహాయపడుతుంది.

### Example

```text
Client
   |
   v
Kubernetes Service
   |
   v
kube-proxy / Networking Rules
   |
   +------> Pod 1
   |
   +------> Pod 2
```

### Important Note

Modern Kubernetes networking implementations లో kube-proxy behavior CNI, dataplane மற்றும் configuration మీద ఆధారపడి మారవచ్చు.

---

# 10. Pod అంటే ఏమిటి?

## Definition

**Pod అనేది Kubernetes లో deploy చేయగలిగే smallest unit.**

సాధారణంగా ఒక Pod లో ఒక main application container ఉంటుంది.

ఒక Pod లో multiple containers కూడా ఉండవచ్చు.

## Example

```text
Pod
 |
 +-- Application Container
```

Multiple containers:

```text
Pod
 |
 +-- Main Application Container
 |
 +-- Sidecar Container
```

### Important Point

Container మరియు Pod ఒకటే కాదు.

```text
Container = Application process/package
Pod       = Kubernetes execution unit
```

---

# 11. Kubernetes Architecture – Complete Diagram

```text
                         KUBERNETES CLUSTER
                                 |
          +----------------------+----------------------+
          |                                             |
          v                                             v
   CONTROL PLANE                                  WORKER NODES
   (Brain)                                        (Application)
          |                                             |
   +------+------+------+------+                 +------+------+
   |      |      |      |      |                 |      |      |
   v      v      v      v      v                 v      v      v
 API    etcd  Scheduler Controller          kubelet kube-proxy Runtime
Server         Manager    Manager                         |
                                                         |
                                                         v
                                                        Pods
                                                         |
                                                         v
                                                     Containers
```

---

# 12. Complete Pod Creation Flow

ఇప్పుడు ఒక Pod create చేసినప్పుడు internally ఏం జరుగుతుందో చూద్దాం.

## Step 1: Developer YAML Create చేస్తాడు

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod

spec:
  containers:
    - name: nginx-container
      image: nginx
      ports:
        - containerPort: 80
```

## Step 2: Apply Command

```bash
kubectl apply -f pod.yaml
```

## Step 3: Request API Server కి వెళ్తుంది

```text
kubectl
   |
   v
kube-apiserver
```

## Step 4: API Server Validation

API Server request ని validate చేస్తుంది.

```text
API Server
   |
   +-- Authentication
   +-- Authorization
   +-- Validation
```

## Step 5: Information etcd లో Store అవుతుంది

```text
API Server
    |
    v
etcd
```

## Step 6: Scheduler Pod కి Node Select చేస్తుంది

```text
Pending Pod
    |
    v
Scheduler
    |
    v
Worker Node 1
```

## Step 7: Kubelet Pod Specification తెలుసుకుంటుంది

```text
Worker Node 1
      |
      v
kubelet
```

## Step 8: Container Runtime Container Create చేస్తుంది

```text
kubelet
    |
    v
Container Runtime
    |
    v
nginx Container
```

## Step 9: Pod Running State కి వస్తుంది

```text
Pod Status: Running
```

## Complete Flow

```text
Developer
    |
    v
kubectl apply
    |
    v
API Server
    |
    v
etcd
    |
    v
Scheduler
    |
    v
Worker Node
    |
    v
kubelet
    |
    v
Container Runtime
    |
    v
Pod
    |
    v
Container
```

---

# 13. Real-Time Example – Hotstar Application

మన Hotstar application Docker image:

```text
dockerperala/hotstar
```

Application port:

```text
8080
```

మనము Kubernetes లో Deployment create చేస్తున్నాము.

```text
Deployment
    |
    v
ReplicaSet
    |
    v
Pods
    |
    v
Hotstar Containers
```

## Architecture

```text
User
 |
 v
Service
 |
 +---------> Hotstar Pod 1
 |
 +---------> Hotstar Pod 2
```

## Control Plane Flow

```text
Developer
    |
    v
kubectl apply
    |
    v
API Server
    |
    v
Scheduler
    |
    v
Worker Node
    |
    v
Kubelet
    |
    v
Hotstar Pod
```

## Application Flow

```text
Browser
    |
    v
Kubernetes Service
    |
    v
Hotstar Pod
    |
    v
Tomcat
    |
    v
/hotstar/
```

---

# 14. Control Plane vs Worker Node

| Control Plane                     | Worker Node                             |
| --------------------------------- | --------------------------------------- |
| Cluster ని manage చేస్తుంది       | Applications run చేస్తుంది              |
| Scheduling decisions తీసుకుంటుంది | Pods execute చేస్తుంది                  |
| Cluster state maintain చేస్తుంది  | Containers run చేస్తుంది                |
| API Server ఉంటుంది                | Kubelet ఉంటుంది                         |
| etcd ఉంటుంది                      | Container Runtime ఉంటుంది               |
| Scheduler ఉంటుంది                 | kube-proxy/networking component ఉంటుంది |
| Controllers ఉంటాయి                | Pods ఉంటాయి                             |

## Easy Memory Trick

```text
Control Plane = Decide and Manage

Worker Node = Execute and Run
```

తెలుగులో:

```text
Control Plane = నిర్ణయం తీసుకునే భాగం

Worker Node = Application run చేసే భాగం
```

---

# 15. Important Architecture Terms

## 15.1 Desired State

మనకు కావాల్సిన state.

Example:

```text
Required Replicas = 3
```

## 15.2 Actual State

ప్రస్తుతం cluster లో ఉన్న state.

Example:

```text
Running Replicas = 2
```

## 15.3 Reconciliation

Desired State మరియు Actual State మధ్య difference ని correct చేసే process.

```text
Desired State
      |
      v
Compare
      ^
      |
Actual State
      |
      v
Correction
```

## 15.4 Self-Healing

Application Pod fail అయినప్పుడు Kubernetes configured controllers మరియు restart mechanisms ద్వారా required state ని maintain చేయడానికి ప్రయత్నిస్తుంది.

### Important Note

Standalone Pod కి Deployment లాంటి controller లేకపోతే, Pod delete అయిన తర్వాత అదే Pod automatically recreate అవుతుందని assume చేయకూడదు.

---

# 16. Useful Kubernetes Commands

## 16.1 Cluster Information

```bash
kubectl cluster-info
```

Cluster information చూపిస్తుంది.

---

## 16.2 Nodes చూడటం

```bash
kubectl get nodes
```

Detailed output:

```bash
kubectl get nodes -o wide
```

---

## 16.3 All Pods చూడటం

```bash
kubectl get pods
```

All namespaces:

```bash
kubectl get pods -A
```

---

## 16.4 Pod Details

```bash
kubectl describe pod <pod-name>
```

ఇందులో చూడవచ్చు:

* Pod events
* Node
* Container information
* Image
* Restart count
* Scheduling details

---

## 16.5 Pod Logs

```bash
kubectl logs <pod-name>
```

Multiple containers ఉన్నప్పుడు:

```bash
kubectl logs <pod-name> -c <container-name>
```

---

## 16.6 Pod YAML Output

```bash
kubectl get pod <pod-name> -o yaml
```

---

## 16.7 Node Details

```bash
kubectl describe node <node-name>
```

---

## 16.8 Component Information

```bash
kubectl get componentstatuses
```

> Note: ఈ command modern Kubernetes versions లో deprecated లేదా unavailable కావచ్చు. Component health కోసం cluster-specific health endpoints మరియు standard observability methods ఉపయోగించాలి.

---

# 17. Architecture Troubleshooting Framework

Application పని చేయకపోతే వెంటనే random commands run చేయకూడదు.

ఈ order follow చేయాలి.

## Troubleshooting Flow

```text
Application Problem
        |
        v
Check Namespace
        |
        v
Check Pod Status
        |
        v
Check Events
        |
        v
Check Logs
        |
        v
Check Service
        |
        v
Check Endpoints / EndpointSlices
        |
        v
Check Networking
```

## Step 1: Pods Check

```bash
kubectl get pods -o wide
```

## Step 2: Pod Details

```bash
kubectl describe pod <pod-name>
```

## Step 3: Logs

```bash
kubectl logs <pod-name>
```

## Step 4: Services

```bash
kubectl get services
```

## Step 5: Endpoints

```bash
kubectl get endpoints <service-name>
```

> Note: Kubernetes 1.33+ environments లో EndpointSlice preferred API. అవసరమైతే:

```bash
kubectl get endpointslice
```

## Step 6: Events

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

---

# 18. Enterprise Architecture Example – AWS EKS

AWS EKS లో architecture ఇలా ఉండవచ్చు:

```text
                     Internet User
                           |
                           v
                    AWS Load Balancer
                           |
                           v
                   Kubernetes Service
                           |
                           v
                    Ingress / Routing
                           |
              +------------+------------+
              |                         |
              v                         v
        Worker Node 1             Worker Node 2
              |                         |
              v                         v
          Hotstar Pod              Hotstar Pod
              |                         |
              +------------+------------+
                           |
                           v
                    Application
```

## AWS Components

```text
AWS EKS Control Plane
          |
          v
AWS VPC
          |
          +-- Public Subnets
          +-- Private Subnets
          +-- Worker Nodes
          +-- Load Balancer
```

### Enterprise Considerations

Production environments లో సాధారణంగా ఈ అంశాలను plan చేస్తారు:

* Private worker nodes
* IAM permissions
* Network security groups
* Kubernetes RBAC
* Logging and monitoring
* Autoscaling
* Backup strategy
* Pod security
* Secrets management
* Disaster recovery
* High availability

---

# 19. Trainer Explanation – Junior కి ఎలా చెప్పాలి?

## Simple Trainer Script

> "Kubernetes ని ఒక company office లాగా ఊహించుకోండి."

### Control Plane

> "Control Plane office management team లాంటిది. ఏ application ఎక్కడ run అవ్వాలి, ఎన్ని replicas ఉండాలి, cluster state ఎలా maintain చేయాలి అనే decisions తీసుకుంటుంది."

### API Server

> "API Server reception desk లాంటిది. Developers మరియు tools Kubernetes తో communicate చేయడానికి API Server ద్వారా requests పంపుతారు."

### Scheduler

> "Scheduler HR allocation team లాంటిది. ఏ Pod ఏ Worker Node లో run అవ్వాలో select చేస్తుంది."

### Controller Manager

> "Controller Manager supervisor లాంటిది. మనం కోరుకున్న state మరియు actual state same గా ఉన్నాయా అని చూస్తుంది."

### etcd

> "etcd office records room లాంటిది. Cluster state information ఇక్కడ store అవుతుంది."

### Worker Node

> "Worker Node actual work చేసే employee లాంటిది. ఇక్కడ application Pods మరియు containers run అవుతాయి."

### Kubelet

> "Kubelet worker supervisor లాంటిది. Node లో assigned Pods సరిగ్గా run అవుతున్నాయా అని చూసుకుంటుంది."

### Container Runtime

> "Container Runtime actual application process ని run చేసే engine లాంటిది."

---

# 20. Interview Questions and Answers

## Q1. What is Kubernetes?

**Answer:**

Kubernetes is an open-source container orchestration platform used to deploy, manage, scale, and maintain containerized applications.

తెలుగులో:

Kubernetes containers ని automate గా manage చేయడానికి ఉపయోగించే platform.

---

## Q2. What is a Kubernetes Cluster?

**Answer:**

A Kubernetes Cluster is a group of Control Plane components and Worker Nodes that work together to run and manage containerized applications.

---

## Q3. What is the difference between Control Plane and Worker Node?

**Answer:**

The Control Plane manages the cluster and makes scheduling and reconciliation decisions. Worker Nodes run application Pods and containers.

---

## Q4. What is kube-apiserver?

**Answer:**

The kube-apiserver is the central API entry point for Kubernetes. It processes API requests from kubectl and other Kubernetes components.

---

## Q5. What is etcd?

**Answer:**

etcd is a distributed key-value store used to persist Kubernetes cluster state.

---

## Q6. What is kube-scheduler?

**Answer:**

The kube-scheduler selects a suitable Worker Node for unscheduled Pods based on resource availability and scheduling constraints.

---

## Q7. What is kubelet?

**Answer:**

kubelet is an agent running on each Worker Node. It ensures that the Pods assigned to the node are running according to their specifications.

---

## Q8. What is a Container Runtime?

**Answer:**

A Container Runtime is software responsible for running containers. Kubernetes commonly works with CRI-compatible runtimes such as containerd and CRI-O.

---

## Q9. What happens when a Pod is created?

**Answer:**

1. Developer submits a YAML file.
2. Request goes to API Server.
3. Kubernetes stores the object state.
4. Scheduler selects a Worker Node.
5. Kubelet receives the Pod specification.
6. Container Runtime creates the container.
7. Pod status is reported back to Kubernetes.

---

## Q10. What is Desired State?

**Answer:**

Desired State is the state that the user specifies for the application, such as the required number of replicas.

---

# 21. Quick Revision

```text
Kubernetes Cluster
    |
    +-- Control Plane
    |      |
    |      +-- API Server
    |      +-- etcd
    |      +-- Scheduler
    |      +-- Controller Manager
    |
    +-- Worker Node
           |
           +-- kubelet
           +-- kube-proxy
           +-- Container Runtime
           +-- Pods
                  |
                  +-- Containers
```

## One-Line Memory

| Component          | Easy Meaning                        |
| ------------------ | ----------------------------------- |
| Kubernetes         | Container management platform       |
| Cluster            | Control Plane + Worker Nodes        |
| Control Plane      | Cluster brain                       |
| API Server         | Communication entry point           |
| etcd               | Cluster state store                 |
| Scheduler          | Selects Node for Pod                |
| Controller Manager | Maintains desired state             |
| Worker Node        | Runs applications                   |
| kubelet            | Node agent                          |
| Container Runtime  | Runs containers                     |
| kube-proxy         | Helps Service networking            |
| Pod                | Smallest deployable Kubernetes unit |
| Service            | Stable network access to Pods       |

---

# 22. Final Trainer Summary

Students గుర్తుంచుకోవాల్సిన main points:

1. Kubernetes Cluster లో Control Plane మరియు Worker Nodes ఉంటాయి.
2. Control Plane cluster ని manage చేస్తుంది.
3. Worker Nodes application Pods ని run చేస్తాయి.
4. API Server Kubernetes communication కి main entry point.
5. etcd cluster state ని store చేస్తుంది.
6. Scheduler Pods కి suitable Worker Node select చేస్తుంది.
7. Controller Manager desired state ని maintain చేయడానికి పనిచేస్తుంది.
8. Kubelet Worker Node లో Pods ని manage చేస్తుంది.
9. Container Runtime containers ని run చేస్తుంది.
10. Pod Kubernetes లో smallest deployable unit.
11. Kubernetes desired state మరియు actual state మధ్య difference ని correct చేయడానికి ప్రయత్నిస్తుంది.
12. Application troubleshooting systematic గా చేయాలి.

---

# 🎯 Student Final Goal

ఈ README పూర్తి చేసిన తర్వాత student ఈ questions కి answer చెప్పగలగాలి:

* Kubernetes అంటే ఏమిటి?
* Kubernetes ఎందుకు ఉపయోగిస్తాము?
* Cluster అంటే ఏమిటి?
* Control Plane అంటే ఏమిటి?
* Worker Node అంటే ఏమిటి?
* API Server role ఏమిటి?
* etcd ఎందుకు అవసరం?
* Scheduler ఏం చేస్తుంది?
* Controller Manager ఏం చేస్తుంది?
* Kubelet role ఏమిటి?
* Container Runtime ఏం చేస్తుంది?
* Pod creation flow ఎలా ఉంటుంది?
* Application request Kubernetes లో ఎలా travel అవుతుంది?

## Final Statement

> **Kubernetes లో YAML రాయడం మాత్రమే కాదు. Architecture అర్థం చేసుకుని, application ఎలా deploy అవుతుంది, traffic ఎలా travel అవుతుంది, failure వచ్చినప్పుడు ఎలా troubleshoot చేయాలి అనేది నేర్చుకోవాలి.**

```text
Understand Architecture
          ↓
Understand Objects
          ↓
Practice Hands-On Labs
          ↓
Break the Application
          ↓
Troubleshoot
          ↓
Think Like a DevOps Engineer
```

**Keep Practicing. Keep Troubleshooting. Become an Enterprise DevOps Engineer. 🚀**
