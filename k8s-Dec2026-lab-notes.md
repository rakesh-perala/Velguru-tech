# KUBERNETES BASIC CONCEPTS – PRACTICAL TEACHING NOTES (2026)

**Trainer:** Rakesh  
**Platform:** Ubuntu / WSL  
**Tools:** Docker, kubectl, Minikube  
**Purpose:** Kubernetes Beginner Hands-on Training

---

# PART 1: INSTALLATION COMMANDS USED IN LECTURE

## 1. Switch to Root User

```bash
sudo -i
```

## 2. Update Ubuntu Packages

```bash
apt update
```

## 3. Install Docker

```bash
apt install -y docker.io
```

Start Docker:

```bash
systemctl enable --now docker
```

Verify Docker:

```bash
docker --version
docker ps
```

## 4. Install kubectl

Download the latest stable kubectl version:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

Install kubectl:

```bash
install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
```

Verify:

```bash
kubectl version --client
```

## 5. Install Minikube

Download Minikube:

```bash
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
```

Install:

```bash
install minikube-linux-amd64 /usr/local/bin/minikube
```

Verify:

```bash
minikube version
```

## 6. Start Minikube Cluster

```bash
minikube start --driver=docker
```

Verify the cluster:

```bash
kubectl get nodes
kubectl cluster-info
```

---

# PART 2: POD ENVIRONMENT

## 1. BASIC POD CREATION

**File: pod1.yaml**

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: testpod

spec:
  containers:
    - name: c00
      image: ubuntu
      command: ["/bin/bash", "-c", "while true; do echo Hello-Rakesh; sleep 5; done"]

  restartPolicy: Never
```

Apply YAML:

```bash
kubectl apply -f pod1.yaml
```

Check Pod:

```bash
kubectl get pods
```

Detailed information:

```bash
kubectl describe pod testpod
```

Check logs:

```bash
kubectl logs testpod
```

Check Pod IP and Node:

```bash
kubectl get pods -o wide
```

**Explanation:**

- apiVersion: Kubernetes API version.
- kind: Type of resource we are creating.
- metadata: Contains Pod name and labels.
- spec: Defines the desired Pod configuration.
- containers: Defines containers inside the Pod.
- name: Container name.
- image: Container image.
- command: Command executed when the container starts.
- restartPolicy: Defines the container restart behavior at Pod level.

restartPolicy values:

- Always – Restart containers whenever they exit.
- OnFailure – Restart containers when they fail.
- Never – Do not restart containers after they exit.

Default value: Always.

---

## 2. MULTI-CONTAINER POD ENVIRONMENT

**File: multi-container-pod.yaml**

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: testpod3

spec:
  containers:
    - name: c00
      image: ubuntu
      command: ["/bin/bash", "-c", "while true; do echo Rakesh-Perala; sleep 5; done"]

    - name: c01
      image: ubuntu
      command: ["/bin/bash", "-c", "while true; do echo Hello-Rakesh; sleep 5; done"]
```

Apply:

```bash
kubectl apply -f multi-container-pod.yaml
```

Check Pod:

```bash
kubectl get pods
```

Check both containers:

```bash
kubectl describe pod testpod3
```

Check first container logs:

```bash
kubectl logs testpod3 -c c00
```

Check second container logs:

```bash
kubectl logs testpod3 -c c01
```

**Explanation:**

- A single Pod can contain multiple containers.
- All containers inside a Pod share the same network namespace and Pod IP.
- Containers can communicate with each other using localhost.
- Containers can share storage through shared volumes.
- Containers are scheduled together on the same Kubernetes node.

**Real-time example:**

Application container + Logging sidecar container.

---

## 3. POD ENVIRONMENT VARIABLES

**File: environment-pod.yaml**

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: environments

spec:
  containers:
    - name: c00
      image: ubuntu

      command: ["/bin/bash", "-c", "echo My name is $MYNAME; while true; do sleep 5; done"]

      env:
        - name: MYNAME
          value: "RakeshDevops"
```

Apply:

```bash
kubectl apply -f environment-pod.yaml
```

Check Pod:

```bash
kubectl get pods
```

Check logs:

```bash
kubectl logs environments
```

Enter inside the container:

```bash
kubectl exec -it environments -- /bin/bash
```

Check environment variable:

```bash
echo $MYNAME
```

Expected output:

```text
RakeshDevops
```

**Explanation:**

Environment variables are used to pass configuration information into containers.

Real-time examples:

- Database hostname
- Database username
- Application environment
- API endpoint
- Application configuration

Note: Do not store passwords directly in environment variables in YAML. Use Kubernetes Secrets for sensitive information.

---

## 4. POD WITH CONTAINER PORTS

**File: pod-with-ports.yaml**

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: testpod4

spec:
  containers:
    - name: c00
      image: nginx

      ports:
        - containerPort: 80
          protocol: TCP
```

Apply:

```bash
kubectl apply -f pod-with-ports.yaml
```

Check Pod:

```bash
kubectl get pods
```

Describe:

```bash
kubectl describe pod testpod4
```

Check YAML:

```bash
kubectl get pod testpod4 -o yaml
```

**Explanation:**

- containerPort specifies the port on which the application is expected to listen inside the container.
- Nginx normally listens on port 80.
- containerPort alone does not expose the application externally.
- Kubernetes Services are used to expose applications.

---

# PART 3: POD LABELS AND NODE SELECTOR

## 5. EXAMPLE OF LABELS

**File: pod-labels.yaml**

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: delhipod

  labels:
    env: development
    class: pods

spec:
  containers:
    - name: c00
      image: ubuntu
      command: ["/bin/bash", "-c", "while true; do echo Hello-Rakesh; sleep 5; done"]
```

Apply:

```bash
kubectl apply -f pod-labels.yaml
```

Check labels:

```bash
kubectl get pods --show-labels
```

Filter using labels:

```bash
kubectl get pods -l env=development
```

Filter using another label:

```bash
kubectl get pods -l class=pods
```

Filter using multiple labels:

```bash
kubectl get pods -l env=development,class=pods
```

Add a new label:

```bash
kubectl label pod delhipod team=devops
```

Verify:

```bash
kubectl get pods --show-labels
```

Delete a label:

```bash
kubectl label pod delhipod team-
```

**Explanation:**

Labels are key-value pairs used to identify and organize Kubernetes resources.

Examples:

```yaml
labels:
  env: development
  app: frontend
  team: devops
```

Real-time usage:

- Identify development and production Pods.
- Group frontend and backend applications.
- Select Pods using Kubernetes Services.
- Manage application resources.

---

## 6. NODE SELECTOR EXAMPLE

**File: node-selector.yaml**

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nodelabels

  labels:
    env: development

spec:
  nodeSelector:
    hardware: t2-medium

  containers:
    - name: c00
      image: ubuntu
      command: ["/bin/bash", "-c", "while true; do echo Hello-Rakesh; sleep 5; done"]
```

First check available nodes:

```bash
kubectl get nodes
```

Add a label to the Minikube node:

```bash
kubectl label nodes minikube hardware=t2-medium
```

Verify node labels:

```bash
kubectl get nodes --show-labels
```

Apply YAML:

```bash
kubectl apply -f node-selector.yaml
```

Check Pod:

```bash
kubectl get pods -o wide
```

**Explanation:**

Node Selector is used to schedule a Pod on a particular node based on node labels.

Important:

- Node Selector is defined under Pod spec.
- Node labels must match the values specified in nodeSelector.
- If no node matches, the Pod remains Pending.

Note: hardware=t2-medium is a manually assigned label in this example. It does not automatically detect the EC2 instance type.

---

# PART 4: KUBERNETES REPLICATION AND CONTROLLERS

## 7. EXAMPLE OF REPLICATION CONTROLLER

**File: replication-controller.yaml**

```yaml
apiVersion: v1
kind: ReplicationController

metadata:
  name: myreplica

spec:
  replicas: 2

  selector:
    myname: rakesh

  template:
    metadata:
      labels:
        myname: rakesh

    spec:
      containers:
        - name: c00
          image: ubuntu
          command: ["/bin/bash", "-c", "while true; do echo Hello-DevOpsFactory; sleep 5; done"]
```

Apply:

```bash
kubectl apply -f replication-controller.yaml
```

Check ReplicationController:

```bash
kubectl get replicationcontrollers
```

Short command:

```bash
kubectl get rc
```

Check Pods:

```bash
kubectl get pods
```

Describe:

```bash
kubectl describe rc myreplica
```

**SELF-HEALING DEMONSTRATION**

First check Pods:

```bash
kubectl get pods
```

Delete one Pod:

```bash
kubectl delete pod <pod-name>
```

Watch the Pods:

```bash
kubectl get pods -w
```

Kubernetes creates a replacement Pod to maintain the desired replica count.

**Explanation:**

ReplicationController maintains the desired number of Pod replicas.

Example:

```yaml
replicas: 2
```

Meaning:

Kubernetes continuously tries to maintain two matching Pods.

**Important Note:**

ReplicationController is a legacy Kubernetes resource. It is included here for learning purposes. Modern Kubernetes applications should normally use Deployments.

---

## 8. EXAMPLE OF REPLICASET

**File: replicaset.yaml**

```yaml
apiVersion: apps/v1
kind: ReplicaSet

metadata:
  name: myrs

spec:
  replicas: 2

  selector:
    matchExpressions:
      - key: myname
        operator: In
        values:
          - rakesh
          - kumar
          - perala

      - key: env
        operator: NotIn
        values:
          - production

  template:
    metadata:
      labels:
        myname: rakesh
        env: development

    spec:
      containers:
        - name: c00
          image: ubuntu
          command: ["/bin/bash", "-c", "while true; do echo DevOps-Factory; sleep 5; done"]
```

Apply:

```bash
kubectl apply -f replicaset.yaml
```

Check ReplicaSet:

```bash
kubectl get replicasets
```

Short command:

```bash
kubectl get rs
```

Check Pods:

```bash
kubectl get pods
```

Describe:

```bash
kubectl describe rs myrs
```

**UNDERSTANDING MATCH EXPRESSIONS**

First condition:

```yaml
- key: myname
  operator: In
  values:
    - rakesh
    - kumar
    - perala
```

Meaning:

The myname label must have one of the specified values.

Second condition:

```yaml
- key: env
  operator: NotIn
  values:
    - production
```

Meaning:

The env label must not have the value production.

Both conditions must match.

**SCALING REPLICASET**

Increase replicas:

```bash
kubectl scale rs myrs --replicas=4
```

Check:

```bash
kubectl get rs
kubectl get pods
```

Decrease replicas:

```bash
kubectl scale rs myrs --replicas=2
```

**SELF-HEALING DEMONSTRATION**

```bash
kubectl get pods
```

Delete one Pod:

```bash
kubectl delete pod <pod-name>
```

Watch:

```bash
kubectl get pods -w
```

ReplicaSet creates a replacement Pod.

---

# PART 5: MODERN KUBERNETES RESOURCE

## 9. EXAMPLE OF DEPLOYMENT

**File: deployment.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 3

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx-container
          image: nginx:1.27

          ports:
            - containerPort: 80
```

Apply:

```bash
kubectl apply -f deployment.yaml
```

Check Deployment:

```bash
kubectl get deployments
```

Check ReplicaSet:

```bash
kubectl get rs
```

Check Pods:

```bash
kubectl get pods
```

**SCALING DEPLOYMENT**

Increase replicas:

```bash
kubectl scale deployment nginx-deployment --replicas=5
```

Decrease replicas:

```bash
kubectl scale deployment nginx-deployment --replicas=2
```

**UPDATE APPLICATION IMAGE**

```bash
kubectl set image deployment/nginx-deployment nginx-container=nginx:latest
```

Check rollout:

```bash
kubectl rollout status deployment/nginx-deployment
```

Check rollout history:

```bash
kubectl rollout history deployment/nginx-deployment
```

**ROLLBACK DEPLOYMENT**

```bash
kubectl rollout undo deployment/nginx-deployment
```

Verify:

```bash
kubectl get pods
kubectl get deployments
```

**Explanation:**

Deployment is the recommended Kubernetes resource for managing stateless applications.

Deployment manages ReplicaSets, and ReplicaSets manage Pods.

Advantages:

- Scaling
- Self-healing through ReplicaSets
- Rolling updates
- Rollbacks
- Version management

---

# PART 6: IMPORTANT KUBECTL COMMANDS USED IN LECTURE

## Pod Commands

```bash
kubectl get pods
kubectl get pods -o wide
kubectl describe pod testpod
kubectl logs testpod
kubectl logs -f testpod
kubectl exec -it testpod -- /bin/bash
kubectl delete pod testpod
```

## Label Commands

```bash
kubectl get pods --show-labels
kubectl get pods -l env=development
kubectl label pod delhipod team=devops
kubectl label pod delhipod team-
```

## Node Commands

```bash
kubectl get nodes
kubectl get nodes -o wide
kubectl describe node minikube
kubectl get nodes --show-labels
```

## ReplicationController Commands

```bash
kubectl get rc
kubectl describe rc myreplica
```

## ReplicaSet Commands

```bash
kubectl get rs
kubectl describe rs myrs
kubectl scale rs myrs --replicas=4
```

## Deployment Commands

```bash
kubectl get deployments
kubectl describe deployment nginx-deployment
kubectl scale deployment nginx-deployment --replicas=5
kubectl rollout status deployment/nginx-deployment
kubectl rollout history deployment/nginx-deployment
kubectl rollout undo deployment/nginx-deployment
```

## General Commands

```bash
kubectl get all
kubectl get events
kubectl get pods -A
kubectl cluster-info
kubectl version --client
```

---

# PART 7: IMPORTANT DIFFERENCES FOR INTERVIEWS

| Resource | Purpose |
|---|---|
| Pod | Runs one or more containers |
| Multi-container Pod | Runs multiple related containers together |
| Labels | Identify and organize resources |
| Node Selector | Schedule Pods using node labels |
| ReplicationController | Legacy controller that maintains replicas |
| ReplicaSet | Maintains the desired number of Pods |
| Deployment | Manages ReplicaSets and application updates |

## ReplicationController vs ReplicaSet vs Deployment

**ReplicationController:**
- Legacy resource.
- Supports equality-based selectors.
- Maintains desired Pod replicas.

**ReplicaSet:**
- Supports matchLabels and matchExpressions.
- Maintains desired Pod replicas.
- Usually managed by Deployments.

**Deployment:**
- Recommended for modern stateless workloads.
- Manages ReplicaSets.
- Supports rolling updates and rollbacks.

---

# END OF KUBERNETES BASIC PRACTICAL TEACHING NOTES

**Next Topics to Teach:**

1. Kubernetes Services – ClusterIP, NodePort, LoadBalancer.
2. ConfigMaps.
3. Secrets.
4. Liveness and Readiness Probes.
5. Init Containers.
6. Resource Requests and Limits.
7. Namespaces.
8. Persistent Volumes and Persistent Volume Claims.
9. StatefulSets.
10. DaemonSets.

**Trainer's Note:** Always demonstrate the YAML file, apply command, verification command, describe command, logs, and deletion/recovery scenario. Encourage students to understand why each field is required instead of memorizing YAML syntax.

========================================================================

# Kubernetes Advanced Concepts – Practical Hands-on Labs

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Kubernetes Services](#2-kubernetes-services)
   - ClusterIP
   - NodePort
   - LoadBalancer
3. [ConfigMaps](#3-configmaps)
4. [Secrets](#4-secrets)
5. [Liveness and Readiness Probes](#5-liveness-and-readiness-probes)
6. [Init Containers](#6-init-containers)
7. [Resource Requests and Limits](#7-resource-requests-and-limits)
8. [Namespaces](#8-namespaces)
9. [Persistent Volumes and Persistent Volume Claims](#9-persistent-volumes-and-persistent-volume-claims)
10. [StatefulSets](#10-statefulsets)
11. [DaemonSets](#11-daemonsets)
12. [Useful Troubleshooting Commands](#12-useful-troubleshooting-commands)
13. [Interview Questions](#13-interview-questions)

---

# 1. Prerequisites

These demonstrations use a Kubernetes cluster such as Minikube.

### Check Docker

```bash
docker --version
```

### Check kubectl

```bash
kubectl version --client
```

### Check Minikube

```bash
minikube version
```

### Start Minikube

```bash
minikube start
```

### Check cluster information

```bash
kubectl cluster-info
```

### Check nodes

```bash
kubectl get nodes -o wide
```

Expected output:

```text
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   ...   ...
```

### Check available namespaces

```bash
kubectl get namespaces
```

**Important:** Run the labs one by one. Some examples create resources with similar names, so clean up a previous lab before reusing its resource names.

---

# 2. Kubernetes Services

## 2.1 What is a Kubernetes Service?

A Pod gets its own IP address when Kubernetes creates it.

But Pods are temporary:

- A Pod can be deleted.
- A Pod can restart.
- A new Pod can be created with a different IP address.

If an application connects directly to a Pod IP, the connection may break when the Pod is replaced.

**A Kubernetes Service provides a stable network endpoint to access a group of Pods.**

### Real-time example

Imagine an e-commerce application:

- Frontend application
- Product service
- Payment service
- Database service

The frontend needs to communicate with the product service. Instead of connecting directly to a changing Pod IP, it connects to a stable Service name.

### Service types

| Service type | Purpose |
|---|---|
| ClusterIP | Exposes an application inside the Kubernetes cluster |
| NodePort | Exposes an application through a port on each node |
| LoadBalancer | Requests an external load balancer from a supported cloud provider or environment |

## 2.2 Create an Nginx Deployment

Create a file:

```bash
vi nginx-deployment.yaml
```

### nginx-deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - containerPort: 80
```

Apply the file:

```bash
kubectl apply -f nginx-deployment.yaml
```

Check Deployment:

```bash
kubectl get deployments
```

Check Pods:

```bash
kubectl get pods -o wide
```

We should see two Nginx Pods.

## 2.3 ClusterIP Service

### What is ClusterIP?

ClusterIP is the default Kubernetes Service type.

It exposes an application only inside the Kubernetes cluster.

External users cannot directly access this ClusterIP from outside the cluster.

### Real-time example

A frontend application communicates with an internal product service.

The product service does not need to be publicly accessible.

### Create a file

```bash
vi clusterip-service.yaml
```

### clusterip-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-clusterip

spec:
  type: ClusterIP

  selector:
    app: nginx

  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
```

Apply:

```bash
kubectl apply -f clusterip-service.yaml
```

Check Service:

```bash
kubectl get services
```

Check Service details:

```bash
kubectl describe service nginx-clusterip
```

Check endpoints:

```bash
kubectl get endpoints nginx-clusterip
```

The endpoints should contain the IP addresses of the matching Nginx Pods.

### Test ClusterIP from inside the cluster

Create a temporary test Pod:

```bash
kubectl run curl-test \
  --image=curlimages/curl \
  --restart=Never \
  --command -- sleep 3600
```

Check the Pod:

```bash
kubectl get pod curl-test
```

Access the Service:

```bash
kubectl exec curl-test -- curl http://nginx-clusterip
```

Expected result: Nginx welcome page HTML.

### How does it work?

```text
          curl-test Pod
                |
                | HTTP request
                v
       nginx-clusterip Service
                |
          Kubernetes routing
             /       \
            /         \
           v           v
       Nginx Pod 1   Nginx Pod 2
```

The Service selects Pods using labels.

In our example:

```yaml
selector:
  app: nginx
```

The Deployment creates Pods with this label:

```yaml
labels:
  app: nginx
```

Therefore, the Service can send traffic to those Pods.

## 2.4 NodePort Service

### What is NodePort?

NodePort exposes an application through a port on every eligible Kubernetes node.

The default NodePort range is:

```text
30000 - 32767
```

### Real-time example

A developer wants to access an application running inside Kubernetes from a browser during testing.

NodePort can expose the application using:

```text
http://NODE-IP:NODE-PORT
```

### Create a file

```bash
vi nodeport-service.yaml
```

### nodeport-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport

spec:
  type: NodePort

  selector:
    app: nginx

  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
      protocol: TCP
```

Apply:

```bash
kubectl apply -f nodeport-service.yaml
```

Check:

```bash
kubectl get services
```

Expected output will include a mapping similar to:

```text
nginx-nodeport   NodePort   ...   80:30080/TCP
```

Get Minikube IP:

```bash
minikube ip
```

Try accessing:

```bash
curl http://$(minikube ip):30080
```

Depending on your Minikube driver and network configuration, direct access may not work. You can also run:

```bash
minikube service nginx-nodeport --url
```

Use the URL returned by that command.

### NodePort architecture

```text
          Browser / Client
                 |
                 v
          Node IP : 30080
                 |
                 v
          NodePort Service
                 |
             Port 80
                 |
          ----------------
          |              |
          v              v
       Nginx Pod 1    Nginx Pod 2
```

## 2.5 LoadBalancer Service

### What is LoadBalancer?

LoadBalancer exposes an application through an external load balancer.

In supported cloud environments, Kubernetes requests a load balancer through the cloud integration.

### Real-time example

An e-commerce website needs to be accessible to customers over the internet.

A cloud load balancer can provide an external entry point and forward traffic to the Kubernetes Service.

### Create a file

```bash
vi loadbalancer-service.yaml
```

### loadbalancer-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-loadbalancer

spec:
  type: LoadBalancer

  selector:
    app: nginx

  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
```

Apply:

```bash
kubectl apply -f loadbalancer-service.yaml
```

Check:

```bash
kubectl get services
```

On Minikube, open another terminal and run:

```bash
minikube tunnel
```

Keep the tunnel running. In your original terminal:

```bash
kubectl get service nginx-loadbalancer
```

Minikube may now show an external IP.

**Important:**

- On AWS EKS, a LoadBalancer Service can provision a cloud load balancer when the required cloud integration is configured.
- On Minikube, `minikube tunnel` helps simulate LoadBalancer access.
- An AWS Application Load Balancer is commonly provisioned through the AWS Load Balancer Controller and an Ingress resource. Do not assume every LoadBalancer Service creates an ALB.

## 2.6 Service comparison

| Feature | ClusterIP | NodePort | LoadBalancer |
|---|---|---|---|
| Internal access | Yes | Yes | Yes |
| External access | Not directly | Through node IP and port | Through external load balancer |
| Default type | Yes | No | No |
| Common use | Internal services | Testing or simple external access | External application access |

---

# 3. ConfigMaps

## 3.1 What is a ConfigMap?

A ConfigMap stores non-sensitive configuration data separately from the application container image.

Examples:

- Application environment
- Application port
- Database hostname
- Log level
- Feature settings

### Real-time example

Imagine the same application runs in three environments:

- Development
- Testing
- Production

The application image may be the same, but the database hostname and log level can be different.

Instead of building a new image for each environment, we can provide environment-specific configuration through ConfigMaps.

## 3.2 Create a ConfigMap YAML file

```bash
vi app-configmap.yaml
```

### app-configmap.yaml

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config

data:
  APP_ENV: "development"
  APP_PORT: "8080"
  DB_HOST: "mysql-service"
  LOG_LEVEL: "debug"
```

Apply:

```bash
kubectl apply -f app-configmap.yaml
```

Check:

```bash
kubectl get configmaps
```

View details:

```bash
kubectl describe configmap app-config
```

View YAML:

```bash
kubectl get configmap app-config -o yaml
```

## 3.3 Use ConfigMap inside a Pod

Create:

```bash
vi configmap-pod.yaml
```

### configmap-pod.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-demo

spec:
  containers:
    - name: app
      image: busybox:1.36

      command:
        - sh
        - -c
        - |
          echo "Application Environment: $APP_ENV"
          echo "Application Port: $APP_PORT"
          echo "Database Host: $DB_HOST"
          echo "Log Level: $LOG_LEVEL"
          sleep 3600

      envFrom:
        - configMapRef:
            name: app-config
```

Apply:

```bash
kubectl apply -f configmap-pod.yaml
```

Check:

```bash
kubectl get pod configmap-demo
```

View logs:

```bash
kubectl logs configmap-demo
```

Expected output:

```text
Application Environment: development
Application Port: 8080
Database Host: mysql-service
Log Level: debug
```

## 3.4 Access a single ConfigMap value

Instead of loading every key, we can load only one value.

Example:

```yaml
env:
  - name: DATABASE_HOST
    valueFrom:
      configMapKeyRef:
        name: app-config
        key: DB_HOST
```

### Important points

- ConfigMaps store non-sensitive configuration.
- ConfigMaps can be consumed through environment variables or mounted files.
- Do not store passwords or other sensitive values in ConfigMaps.
- Environment variables inside an already-running container do not automatically update when the ConfigMap changes. A Pod restart or rollout may be required.
- Mounted ConfigMap files can update eventually, but the application may need to reload the files.

---

# 4. Secrets

## 4.1 What is a Secret?

A Kubernetes Secret stores sensitive information such as:

- Database passwords
- API tokens
- Application credentials
- TLS certificates

### Real-time example

An application needs to connect to a MySQL database.

The database username and password should not be hardcoded into the application image or stored in a ConfigMap.

We can provide those values through a Kubernetes Secret.

**Important security note:** Kubernetes Secret data is Base64-encoded by default. Base64 is encoding, not encryption. For production, configure encryption at rest, restrict RBAC access, and consider an external secret manager.

## 4.2 Create a Secret

Create:

```bash
vi db-secret.yaml
```

### db-secret.yaml

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret

type: Opaque

stringData:
  DB_USERNAME: "demo_user"
  DB_PASSWORD: "DemoPassword123"
```

These are fake demonstration credentials. Never use them as real production passwords.

Apply:

```bash
kubectl apply -f db-secret.yaml
```

Check:

```bash
kubectl get secrets
```

Describe:

```bash
kubectl describe secret db-secret
```

Kubernetes does not display Secret values in the normal `describe` output.

View encoded data:

```bash
kubectl get secret db-secret -o yaml
```

## 4.3 Use Secret inside a Pod

Create:

```bash
vi secret-pod.yaml
```

### secret-pod.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-demo

spec:
  containers:
    - name: app
      image: busybox:1.36

      command:
        - sh
        - -c
        - |
          echo "Database username: $DB_USERNAME"
          if [ -n "$DB_PASSWORD" ]; then
            echo "Database password variable is set"
          fi
          sleep 3600

      env:
        - name: DB_USERNAME
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: DB_USERNAME

        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: DB_PASSWORD
```

Apply:

```bash
kubectl apply -f secret-pod.yaml
```

Check:

```bash
kubectl get pods
```

View logs:

```bash
kubectl logs secret-demo
```

Expected output:

```text
Database username: demo_user
Database password variable is set
```

## 4.4 Secret vs ConfigMap

| Feature | ConfigMap | Secret |
|---|---|---|
| Purpose | Non-sensitive configuration | Sensitive information |
| Examples | Port, hostname, log level | Password, token, certificate |
| Default data representation | Plain text values | Base64-encoded values |
| Suitable for passwords | No | Yes, with proper security configuration |

---

# 5. Liveness and Readiness Probes

## 5.1 What is a Probe?

A probe is a health check performed by the Kubernetes Kubelet to understand the health or availability of a container.

Kubernetes supports three main probe types:

1. Liveness Probe
2. Readiness Probe
3. Startup Probe

This lab focuses on Liveness and Readiness.

## 5.2 Liveness Probe

### What is Liveness?

A Liveness Probe checks whether an application inside a container is still working.

If the liveness check fails repeatedly, Kubernetes restarts the container.

### Real-time example

Imagine a Java application running inside a container.

The application becomes stuck because of an internal problem.

The container is still running, but the application is no longer responding correctly.

A liveness probe can detect this situation and restart the container.

### Create an intentionally incorrect Liveness Probe

```bash
vi liveness-pod.yaml
```

### liveness-pod.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: liveness-demo

spec:
  containers:
    - name: nginx
      image: nginx:stable

      ports:
        - containerPort: 80

      livenessProbe:
        httpGet:
          path: /wrong-health
          port: 80

        initialDelaySeconds: 5
        periodSeconds: 5
        timeoutSeconds: 2
        failureThreshold: 3
```

The path `/wrong-health` does not exist in the default Nginx website. Nginx returns HTTP 404, causing the probe to fail.

Apply:

```bash
kubectl apply -f liveness-pod.yaml
```

Watch the Pod:

```bash
kubectl get pod liveness-demo -w
```

Check details:

```bash
kubectl describe pod liveness-demo
```

Look for events similar to:

```text
Warning  Unhealthy  Liveness probe failed: HTTP probe failed with statuscode: 404
```

After repeated failures, Kubernetes restarts the container.

Check restart count:

```bash
kubectl get pod liveness-demo
```

### Fix the Liveness Probe

Edit the file:

```bash
vi liveness-pod.yaml
```

Change:

```yaml
path: /wrong-health
```

To:

```yaml
path: /
```

Apply the updated configuration:

```bash
kubectl apply -f liveness-pod.yaml
```

Check:

```bash
kubectl get pod liveness-demo
```

The liveness probe should now succeed.

## 5.3 Readiness Probe

### What is Readiness?

A Readiness Probe checks whether a container is ready to receive application traffic.

If readiness fails:

- Kubernetes does not restart the container just because of that readiness failure.
- The Pod is marked not ready.
- The Pod is removed from the ready endpoints of Services that select it.

### Real-time example

Imagine an application starts successfully, but it needs 30 seconds to load configuration and connect to its database.

The container is running, but it should not receive customer requests until initialization is complete.

A readiness probe helps Kubernetes avoid sending traffic too early.

### Create a Readiness Probe

```bash
vi readiness-pod.yaml
```

### readiness-pod.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: readiness-demo
  labels:
    app: readiness-demo

spec:
  containers:
    - name: nginx
      image: nginx:stable

      ports:
        - containerPort: 80

      readinessProbe:
        httpGet:
          path: /
          port: 80

        initialDelaySeconds: 5
        periodSeconds: 5
        timeoutSeconds: 2
        failureThreshold: 3
```

Apply:

```bash
kubectl apply -f readiness-pod.yaml
```

Check:

```bash
kubectl get pods
```

Expected status after successful readiness check:

```text
NAME             READY   STATUS
readiness-demo   1/1     Running
```

### Create a Service for the Readiness Pod

```bash
vi readiness-service.yaml
```

### readiness-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: readiness-service

spec:
  type: ClusterIP

  selector:
    app: readiness-demo

  ports:
    - port: 80
      targetPort: 80
```

Apply:

```bash
kubectl apply -f readiness-service.yaml
```

Check endpoints:

```bash
kubectl get endpoints readiness-service
```

The ready Pod IP should appear in the endpoints.

### Demonstrate a Readiness Failure

Edit `readiness-pod.yaml` and change the path:

```yaml
path: /not-ready
```

Apply:

```bash
kubectl apply -f readiness-pod.yaml
```

Watch:

```bash
kubectl get pod readiness-demo -w
```

Check events:

```bash
kubectl describe pod readiness-demo
```

Check endpoints:

```bash
kubectl get endpoints readiness-service
```

When the readiness check fails, the Pod should be removed from the Service's ready endpoints.

The container can remain Running even when the Pod is not Ready.

## 5.4 Liveness vs Readiness

| Feature | Liveness Probe | Readiness Probe |
|---|---|---|
| Main purpose | Checks whether the application is alive | Checks whether the application can receive traffic |
| On repeated failure | Container is restarted | Pod is marked not ready |
| Removes Pod from ready Service endpoints | It can become unavailable as a result of restart | Yes |
| Common use | Detect stuck or unhealthy applications | Wait for application initialization or dependencies |

**Interview point:** Liveness answers, "Should Kubernetes restart this container?" Readiness answers, "Should this Pod receive traffic?"

---

# 6. Init Containers

## 6.1 What is an Init Container?

An Init Container is a special container that runs before the main application container starts.

Init Containers must complete successfully before the main application containers start.

A Pod can have multiple Init Containers. They execute sequentially.

### Real-time example

Imagine an application that needs a configuration file before it starts.

We can use an Init Container to create that file.

The main application starts only after the Init Container completes successfully.

## 6.2 Create an Init Container Pod

Create:

```bash
vi init-container-pod.yaml
```

### init-container-pod.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-container-demo

spec:
  volumes:
    - name: shared-data
      emptyDir: {}

  initContainers:
    - name: create-config
      image: busybox:1.36

      command:
        - sh
        - -c
        - |
          echo "Application configuration created by Init Container" > /shared/config.txt
          echo "Init Container completed successfully"

      volumeMounts:
        - name: shared-data
          mountPath: /shared

  containers:
    - name: main-application
      image: busybox:1.36

      command:
        - sh
        - -c
        - |
          echo "Main application started"
          cat /shared/config.txt
          sleep 3600

      volumeMounts:
        - name: shared-data
          mountPath: /shared
```

Apply:

```bash
kubectl apply -f init-container-pod.yaml
```

Check:

```bash
kubectl get pod init-container-demo
```

Check all containers:

```bash
kubectl describe pod init-container-demo
```

Check Init Container logs:

```bash
kubectl logs init-container-demo -c create-config
```

Check main container logs:

```bash
kubectl logs init-container-demo -c main-application
```

Expected main container output:

```text
Main application started
Application configuration created by Init Container
```

### How does it work?

```text
          Pod Created
               |
               v
       Init Container Starts
               |
               v
        Creates config.txt
               |
               v
      Init Container Completes
               |
               v
      Main Application Starts
               |
               v
         Application Runs
```

### Important points

- Init Containers run before application containers.
- They must complete successfully.
- Multiple Init Containers run sequentially.
- They can share volumes with application containers.
- If an Init Container fails, Kubernetes retries it according to the Pod restart policy.

---

# 7. Resource Requests and Limits

## 7.1 What are Requests and Limits?

Kubernetes uses resource requests and limits to manage CPU and memory for containers.

### Resource Requests

A request specifies the amount of CPU or memory that Kubernetes should consider when scheduling a Pod.

### Resource Limits

A limit specifies the maximum CPU or memory a container is allowed to use.

### Real-time example

Imagine a Kubernetes cluster has limited resources.

If every application consumes unlimited CPU and memory, one application may affect other applications.

Requests and limits help control resource usage.

## 7.2 CPU units

Kubernetes CPU values can be represented in cores or millicores.

Examples:

```text
1 CPU    = 1000m
500m     = 0.5 CPU
250m     = 0.25 CPU
100m     = 0.1 CPU
```

## 7.3 Memory units

Examples:

```text
128Mi
256Mi
512Mi
1Gi
2Gi
```

`Mi` and `Gi` are binary memory units commonly used in Kubernetes resource specifications.

## 7.4 Create a Pod with Requests and Limits

Create:

```bash
vi resource-pod.yaml
```

### resource-pod.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resource-demo

spec:
  containers:
    - name: nginx
      image: nginx:stable

      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"

        limits:
          cpu: "500m"
          memory: "256Mi"

      ports:
        - containerPort: 80
```

Apply:

```bash
kubectl apply -f resource-pod.yaml
```

Check:

```bash
kubectl get pod resource-demo
```

Describe:

```bash
kubectl describe pod resource-demo
```

Look for:

```text
Requests:
  cpu:     100m
  memory:  128Mi

Limits:
  cpu:     500m
  memory:  256Mi
```

## 7.5 Demonstrate Memory Limit and OOMKilled

Create:

```bash
vi oom-demo-pod.yaml
```

### oom-demo-pod.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom-demo

spec:
  restartPolicy: Never

  containers:
    - name: memory-test
      image: python:3.12-alpine

      command:
        - python
        - -c
        - |
          print("Starting memory allocation", flush=True)
          data = bytearray(100 * 1024 * 1024)
          print("Memory allocation completed", flush=True)
          import time
          time.sleep(300)

      resources:
        requests:
          memory: "16Mi"
          cpu: "100m"

        limits:
          memory: "32Mi"
          cpu: "500m"
```

Apply:

```bash
kubectl apply -f oom-demo-pod.yaml
```

Check:

```bash
kubectl get pod oom-demo
```

Describe:

```bash
kubectl describe pod oom-demo
```

Depending on the environment, the container may be terminated with:

```text
Reason: OOMKilled
Exit Code: 137
```

### What is OOMKilled?

OOM means Out Of Memory.

When a container exceeds its memory limit, the container can be terminated because it has exceeded the allowed memory.

### CPU vs Memory limit behavior

| Resource | When the limit is reached |
|---|---|
| CPU | CPU usage is throttled |
| Memory | Container can be terminated with OOMKilled |

### Check resource usage

If Metrics Server is available:

```bash
kubectl top nodes
```

```bash
kubectl top pods
```

If these commands report that Metrics API is unavailable, check whether Metrics Server is installed and working in your cluster.

---

# 8. Namespaces

## 8.1 What is a Namespace?

A Namespace is a logical separation of Kubernetes resources inside the same cluster.

It helps organize and separate resources.

### Real-time example

Imagine an organization has three environments:

- Development
- Testing
- Production

Instead of creating three separate Kubernetes clusters for a basic logical separation, the team can use different namespaces.

```text
                 Kubernetes Cluster
                         |
          --------------------------------
          |              |               |
          v              v               v
     Development      Testing        Production
      Namespace       Namespace       Namespace
          |              |               |
        Pods           Pods            Pods
     Services       Services        Services
    Deployments    Deployments     Deployments
```

**Important:** Namespaces provide logical separation, not complete security isolation. Use RBAC, NetworkPolicies, quotas, and other controls as needed.

## 8.2 Create Namespaces

Create:

```bash
vi namespaces.yaml
```

### namespaces.yaml

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: development
---
apiVersion: v1
kind: Namespace
metadata:
  name: testing
```

Apply:

```bash
kubectl apply -f namespaces.yaml
```

Check:

```bash
kubectl get namespaces
```

## 8.3 Create a Pod in Development Namespace

Create:

```bash
vi dev-pod.yaml
```

### dev-pod.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-dev
  namespace: development

spec:
  containers:
    - name: nginx
      image: nginx:stable
      ports:
        - containerPort: 80
```

Apply:

```bash
kubectl apply -f dev-pod.yaml
```

Check Pods in all namespaces:

```bash
kubectl get pods -A
```

Check only Development:

```bash
kubectl get pods -n development
```

Check only Testing:

```bash
kubectl get pods -n testing
```

## 8.4 Create a Pod in Testing Namespace

Create:

```bash
vi test-pod.yaml
```

### test-pod.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-test
  namespace: testing

spec:
  containers:
    - name: nginx
      image: nginx:stable
      ports:
        - containerPort: 80
```

Apply:

```bash
kubectl apply -f test-pod.yaml
```

Check:

```bash
kubectl get pods -A
```

## 8.5 Change the Default Namespace for kubectl

Set the current context namespace to Development:

```bash
kubectl config set-context --current --namespace=development
```

Now:

```bash
kubectl get pods
```

will show Pods from Development by default.

To return to the default namespace:

```bash
kubectl config set-context --current --namespace=default
```

### Important points

- Namespaces help organize namespaced resources.
- Pods, Deployments, Services, ConfigMaps, and Secrets are namespaced.
- Nodes and PersistentVolumes are cluster-scoped resources.
- Deleting a Namespace deletes the namespaced resources inside it.

---

# 9. Persistent Volumes and Persistent Volume Claims

## 9.1 What is a Persistent Volume?

A Persistent Volume (PV) is a storage resource available to the Kubernetes cluster.

It represents storage that can exist independently of an individual Pod.

## 9.2 What is a Persistent Volume Claim?

A Persistent Volume Claim (PVC) is a request for storage by a user or application.

The PVC requests storage capacity and access modes. Kubernetes binds it to a suitable Persistent Volume or dynamically provisions storage through a StorageClass.

### Real-time example

Imagine a database application running inside Kubernetes.

If a Pod is deleted, we should not lose the database data.

We need persistent storage so that data can survive Pod replacement.

### Architecture

```text
             Application Pod
                    |
                    |
                    v
           Persistent Volume Claim
                    |
                    |
                    v
             Persistent Volume
                    |
                    |
                    v
              Actual Storage
```

## 9.3 Create a Persistent Volume

For this demonstration, we use `hostPath`, which is suitable only for a simple single-node Minikube lab.

Create:

```bash
vi pv.yaml
```

### pv.yaml

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: demo-pv

spec:
  capacity:
    storage: 1Gi

  volumeMode: Filesystem

  accessModes:
    - ReadWriteOnce

  persistentVolumeReclaimPolicy: Retain

  storageClassName: manual

  hostPath:
    path: /mnt/data
    type: DirectoryOrCreate
```

Apply:

```bash
kubectl apply -f pv.yaml
```

Check:

```bash
kubectl get pv
```

Initially, the PV should be available.

## 9.4 Create a Persistent Volume Claim

Create:

```bash
vi pvc.yaml
```

### pvc.yaml

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: demo-pvc

spec:
  accessModes:
    - ReadWriteOnce

  storageClassName: manual

  resources:
    requests:
      storage: 500Mi
```

Apply:

```bash
kubectl apply -f pvc.yaml
```

Check:

```bash
kubectl get pvc
```

Check PV:

```bash
kubectl get pv
```

Expected result:

```text
PVC: Bound
PV:  Bound
```

The 500Mi PVC can bind to the 1Gi PV because the PV has sufficient capacity and matches the requested storage class and access mode.

## 9.5 Use PVC inside a Pod

Create:

```bash
vi pv-pod.yaml
```

### pv-pod.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pv-demo-pod

spec:
  containers:
    - name: app
      image: busybox:1.36

      command:
        - sh
        - -c
        - |
          echo "Kubernetes Persistent Storage Demo" > /data/message.txt
          echo "File created successfully"
          sleep 3600

      volumeMounts:
        - name: storage
          mountPath: /data

  volumes:
    - name: storage
      persistentVolumeClaim:
        claimName: demo-pvc
```

Apply:

```bash
kubectl apply -f pv-pod.yaml
```

Check:

```bash
kubectl get pod pv-demo-pod
```

Check the file inside the Pod:

```bash
kubectl exec pv-demo-pod -- cat /data/message.txt
```

Expected output:

```text
Kubernetes Persistent Storage Demo
```

## 9.6 Demonstrate Persistence

Delete the Pod:

```bash
kubectl delete pod pv-demo-pod
```

Create it again:

```bash
kubectl apply -f pv-pod.yaml
```

Check the file:

```bash
kubectl exec pv-demo-pod -- cat /data/message.txt
```

The file should still exist because the storage belongs to the PV, not to the temporary Pod filesystem.

### Important production note

- `hostPath` is not recommended as general production storage.
- In production, use an appropriate storage backend such as AWS EBS through the EBS CSI driver, EFS, or another supported storage system.
- `ReadWriteOnce` does not mean only one Pod in every possible situation; it describes the volume's read/write attachment mode.
- With `persistentVolumeReclaimPolicy: Retain`, deleting the PVC does not automatically delete the underlying data. The PV normally becomes `Released` and needs administrator handling before reuse.

---

# 10. StatefulSets

## 10.1 What is a StatefulSet?

A StatefulSet is a Kubernetes workload controller used for applications that need stable identities and persistent storage.

Examples:

- MySQL
- PostgreSQL
- MongoDB
- Kafka
- Elasticsearch

### Difference between Deployment and StatefulSet

A Deployment is commonly used for stateless applications.

A StatefulSet is used when application instances need stable identities and, commonly, their own persistent storage.

### Real-time example

Imagine a database cluster with three members.

Each member may need:

- A stable Pod identity
- A predictable network name
- Its own persistent storage

StatefulSets provide these capabilities.

## 10.2 Create a Headless Service

A StatefulSet commonly uses a headless Service to provide stable network identities.

Create:

```bash
vi stateful-service.yaml
```

### stateful-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-headless

spec:
  clusterIP: None

  selector:
    app: nginx-stateful

  ports:
    - port: 80
      targetPort: 80
```

Apply:

```bash
kubectl apply -f stateful-service.yaml
```

Check:

```bash
kubectl get service nginx-headless
```

The `clusterIP: None` setting creates a headless Service.

## 10.3 Create a StatefulSet

Before applying the next file, check your available StorageClasses:

```bash
kubectl get storageclass
```

The following example uses Minikube's commonly available `standard` StorageClass. If your cluster uses a different StorageClass name, replace `standard` with the correct name.

Create:

```bash
vi statefulset.yaml
```

### statefulset.yaml

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: nginx-stateful

spec:
  serviceName: nginx-headless

  replicas: 2

  selector:
    matchLabels:
      app: nginx-stateful

  template:
    metadata:
      labels:
        app: nginx-stateful

    spec:
      containers:
        - name: nginx
          image: nginx:stable

          ports:
            - containerPort: 80

          volumeMounts:
            - name: www
              mountPath: /usr/share/nginx/html

  volumeClaimTemplates:
    - metadata:
        name: www

      spec:
        accessModes:
          - ReadWriteOnce

        storageClassName: standard

        resources:
          requests:
            storage: 1Gi
```

Apply:

```bash
kubectl apply -f statefulset.yaml
```

Check StatefulSet:

```bash
kubectl get statefulsets
```

Check Pods:

```bash
kubectl get pods
```

Expected Pod names:

```text
nginx-stateful-0
nginx-stateful-1
```

Unlike randomly generated Pod names, StatefulSet Pod names follow a stable ordinal pattern.

Check PVCs:

```bash
kubectl get pvc
```

Expected PVC names:

```text
www-nginx-stateful-0
www-nginx-stateful-1
```

Each StatefulSet Pod gets its own PVC from `volumeClaimTemplates`.

## 10.4 Demonstrate Stable Pod Identity

Check the DNS names:

```text
nginx-stateful-0.nginx-headless
nginx-stateful-1.nginx-headless
```

Create a temporary DNS test Pod:

```bash
kubectl run dns-test \
  --image=busybox:1.36 \
  --restart=Never \
  --command -- sleep 3600
```

Check DNS:

```bash
kubectl exec dns-test -- nslookup nginx-stateful-0.nginx-headless
```

```bash
kubectl exec dns-test -- nslookup nginx-stateful-1.nginx-headless
```

The exact DNS response may vary, but the Pod-specific DNS names should resolve after the StatefulSet Pods and Service are ready.

## 10.5 Demonstrate Persistent Storage

Write data into the first StatefulSet Pod:

```bash
kubectl exec nginx-stateful-0 -- sh -c 'echo "StatefulSet persistent data" > /usr/share/nginx/html/data.txt'
```

Read the file:

```bash
kubectl exec nginx-stateful-0 -- cat /usr/share/nginx/html/data.txt
```

Delete the Pod:

```bash
kubectl delete pod nginx-stateful-0
```

Watch the StatefulSet recreate it:

```bash
kubectl get pods -w
```

After the Pod becomes Running, check the file again:

```bash
kubectl exec nginx-stateful-0 -- cat /usr/share/nginx/html/data.txt
```

The data should still exist because the replacement Pod uses the same PVC.

### StatefulSet characteristics

- Stable Pod names
- Stable network identity
- Ordered Pod creation and termination behavior
- Persistent storage using volumeClaimTemplates
- Each Pod gets its own PVC

**Important:** Deleting a StatefulSet does not automatically delete its PVCs. This is intentional so that data is not accidentally lost.

---

# 11. DaemonSets

## 11.1 What is a DaemonSet?

A DaemonSet ensures that a copy of a Pod runs on each eligible node in a Kubernetes cluster.

When a new eligible node joins the cluster, the DaemonSet creates a Pod on that node.

When a node is removed, the corresponding DaemonSet Pod is no longer needed.

### Real-time example

Imagine an organization has 10 Kubernetes worker nodes.

The monitoring team needs a monitoring agent on every node.

Instead of manually creating 10 Pods, we can use a DaemonSet.

Common examples:

- Node monitoring agents
- Log collection agents
- Security agents
- Network plugins

## 11.2 Create a DaemonSet

Create:

```bash
vi daemonset.yaml
```

### daemonset.yaml

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nginx-daemonset

spec:
  selector:
    matchLabels:
      app: nginx-daemon

  template:
    metadata:
      labels:
        app: nginx-daemon

    spec:
      containers:
        - name: nginx
          image: nginx:stable

          ports:
            - containerPort: 80
```

Apply:

```bash
kubectl apply -f daemonset.yaml
```

Check DaemonSet:

```bash
kubectl get daemonsets
```

Check Pods:

```bash
kubectl get pods -o wide
```

On a single-node Minikube cluster, normally one DaemonSet Pod will be created.

On a cluster with multiple eligible nodes, Kubernetes normally creates one DaemonSet Pod per eligible node.

### How does it work?

```text
              Kubernetes Cluster
                      |
          -------------------------
          |           |           |
          v           v           v
        Node 1      Node 2      Node 3
          |           |           |
          v           v           v
       Agent Pod   Agent Pod   Agent Pod
```

### DaemonSet vs Deployment

| Feature | Deployment | DaemonSet |
|---|---|---|
| Main purpose | Run a desired number of application replicas | Run a Pod on each eligible node |
| Replica count | Specified using replicas | No replicas field |
| Pod placement | Scheduler chooses eligible nodes | Ensures a Pod on each eligible node |
| Common use | Web applications and APIs | Monitoring and logging agents |

---

# 12. Useful Troubleshooting Commands

These commands are useful during Kubernetes practical labs and production troubleshooting.

## Check all resources

```bash
kubectl get all
```

## Check Pods in all namespaces

```bash
kubectl get pods -A
```

## Watch Pods

```bash
kubectl get pods -w
```

## Describe a Pod

```bash
kubectl describe pod POD_NAME
```

## Check container logs

```bash
kubectl logs POD_NAME
```

## Check logs of a particular container

```bash
kubectl logs POD_NAME -c CONTAINER_NAME
```

## Check previous container logs after a restart

```bash
kubectl logs POD_NAME --previous
```

## Check Services

```bash
kubectl get services
```

## Check Endpoints

```bash
kubectl get endpoints
```

## Check Deployments

```bash
kubectl get deployments
```

## Check ReplicaSets

```bash
kubectl get replicasets
```

## Check ConfigMaps

```bash
kubectl get configmaps
```

## Check Secrets

```bash
kubectl get secrets
```

## Check Persistent Volumes

```bash
kubectl get pv
```

## Check Persistent Volume Claims

```bash
kubectl get pvc
```

## Check StorageClasses

```bash
kubectl get storageclass
```

## Check StatefulSets

```bash
kubectl get statefulsets
```

## Check DaemonSets

```bash
kubectl get daemonsets
```

## Check cluster events

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

## Check resource usage

```bash
kubectl top nodes
```

```bash
kubectl top pods
```

---

# 13. Interview Questions

## 1. What is a Kubernetes Service?

A Service provides a stable network endpoint to access a group of Pods. It helps applications communicate without depending on temporary Pod IP addresses.

## 2. What is the difference between ClusterIP and NodePort?

ClusterIP exposes a Service internally within the cluster. NodePort exposes it through a port on the Kubernetes nodes.

## 3. What is LoadBalancer?

LoadBalancer is a Service type that requests an external load balancer through a supported cloud provider or environment integration.

## 4. What is a ConfigMap?

A ConfigMap stores non-sensitive application configuration separately from the container image.

## 5. What is a Secret?

A Secret stores sensitive information such as passwords, tokens, and certificates. Secret data is Base64-encoded by default, which is not encryption.

## 6. What is the difference between Liveness and Readiness?

Liveness checks whether an application is alive. Repeated liveness failures cause Kubernetes to restart the container.

Readiness checks whether the application can receive traffic. A failed readiness check makes the Pod not ready and removes it from ready Service endpoints.

## 7. What is an Init Container?

An Init Container runs before the main application container. It must complete successfully before the application containers start.

## 8. What is the difference between Requests and Limits?

Requests specify the resources Kubernetes considers when scheduling a Pod. Limits specify the maximum CPU and memory a container can use.

## 9. What happens when a container exceeds its CPU limit?

CPU usage is throttled.

## 10. What happens when a container exceeds its memory limit?

The container may be terminated with an OOMKilled status.

## 11. What is a Namespace?

A Namespace logically separates and organizes Kubernetes resources within a cluster.

## 12. What is a Persistent Volume?

A Persistent Volume is a storage resource available to the Kubernetes cluster.

## 13. What is a Persistent Volume Claim?

A PVC is a request for storage by an application or user. Kubernetes binds it to a suitable PV or dynamically provisions storage.

## 14. What is the difference between PV and PVC?

PV represents the storage resource. PVC represents the request for that storage.

## 15. What is a StatefulSet?

A StatefulSet manages applications that need stable Pod identities and often persistent storage, such as databases.

## 16. What is a DaemonSet?

A DaemonSet ensures that a copy of a Pod runs on every eligible node.

## 17. What is the difference between Deployment and StatefulSet?

Deployment is commonly used for stateless applications. StatefulSet is used for applications that need stable identities and persistent storage.

## 18. What is the difference between Deployment and DaemonSet?

Deployment manages a specified number of replicas. DaemonSet ensures a Pod runs on every eligible node.

---

# 14. Lab Cleanup

Run cleanup commands carefully. Do not delete persistent storage if you still need the lab data.

## Delete Service resources

```bash
kubectl delete -f clusterip-service.yaml --ignore-not-found
kubectl delete -f nodeport-service.yaml --ignore-not-found
kubectl delete -f loadbalancer-service.yaml --ignore-not-found
kubectl delete -f readiness-service.yaml --ignore-not-found
kubectl delete -f stateful-service.yaml --ignore-not-found
```

## Delete Deployments and Pods

```bash
kubectl delete -f nginx-deployment.yaml --ignore-not-found
kubectl delete -f configmap-pod.yaml --ignore-not-found
kubectl delete -f secret-pod.yaml --ignore-not-found
kubectl delete -f liveness-pod.yaml --ignore-not-found
kubectl delete -f readiness-pod.yaml --ignore-not-found
kubectl delete -f init-container-pod.yaml --ignore-not-found
kubectl delete -f resource-pod.yaml --ignore-not-found
kubectl delete -f oom-demo-pod.yaml --ignore-not-found
kubectl delete -f pv-pod.yaml --ignore-not-found
kubectl delete -f daemonset.yaml --ignore-not-found
kubectl delete pod curl-test dns-test --ignore-not-found
```

## Delete StatefulSet

```bash
kubectl delete -f statefulset.yaml --ignore-not-found
```

Check PVCs:

```bash
kubectl get pvc
```

StatefulSet PVCs may remain after deleting the StatefulSet. Delete them only if you no longer need the data:

```bash
kubectl delete pvc www-nginx-stateful-0 www-nginx-stateful-1
```

## Delete ConfigMap and Secret

```bash
kubectl delete -f app-configmap.yaml --ignore-not-found
kubectl delete -f db-secret.yaml --ignore-not-found
```

## Delete Namespaces

```bash
kubectl delete namespace development testing --ignore-not-found
```

Deleting these namespaces also deletes their namespaced resources.

## Delete the PV and PVC lab

First delete the Pod and PVC:

```bash
kubectl delete -f pv-pod.yaml --ignore-not-found
kubectl delete -f pvc.yaml --ignore-not-found
```

Check the PV:

```bash
kubectl get pv
```

Because the example uses `persistentVolumeReclaimPolicy: Retain`, the PV may remain in `Released` status after its claim is deleted. Do not assume that deleting the PVC automatically makes the PV reusable or deletes its data.

For a disposable Minikube lab, after confirming that the data is no longer needed, delete the PV:

```bash
kubectl delete -f pv.yaml --ignore-not-found
```

## Reset kubectl namespace

```bash
kubectl config set-context --current --namespace=default
```

---

# Final Learning Summary

| Topic | Main concept |
|---|---|
| Services | Stable networking for Pods |
| ClusterIP | Internal communication |
| NodePort | Access through a node port |
| LoadBalancer | External load balancer access |
| ConfigMaps | Non-sensitive configuration |
| Secrets | Sensitive configuration |
| Liveness Probe | Detects unhealthy containers |
| Readiness Probe | Controls whether a Pod receives traffic |
| Init Containers | Run initialization tasks before the application |
| Requests | Resources considered during scheduling |
| Limits | Maximum CPU and memory usage |
| Namespaces | Logical resource separation |
| PV | Persistent storage resource |
| PVC | Storage request |
| StatefulSet | Stable Pod identity and persistent storage |
| DaemonSet | One Pod on each eligible node |

**Trainer tip:** For each topic, first explain the concept, then create the YAML file, apply it, verify the output, intentionally introduce an error where appropriate, troubleshoot using `kubectl describe`, `kubectl logs`, and events, and finally explain the real-time production use case.

This completes all 10 Kubernetes hands-on topics in one README file.
===============================================================

# Kubernetes Deployment Strategies – Trainer Notes and Hands-on Labs

## Topics Covered

1. What is Deployment Strategy?
2. Rolling Update Deployment
3. Kubernetes Rollouts
4. Rollback Deployment
5. Canary Deployment
6. Blue-Green Deployment
7. Rolling Update vs Canary vs Blue-Green
8. Intentional Failure and Troubleshooting
9. Real-time Production Scenarios
10. Interview Questions

---

# 1. What is a Deployment Strategy?

A Deployment Strategy describes how we release a new version of an application without unnecessarily interrupting users.

### Real-time example

Imagine we are maintaining an e-commerce application.

Currently, customers are using:

```text
Application Version: v1
```

The development team has released a new version:

```text
Application Version: v2
```

Now the DevOps team needs to deploy v2 into Kubernetes.

The important questions are:

- How do we deploy the new version?
- Will users experience downtime?
- What happens if the new version has a bug?
- How can we return to the previous version?
- Can we test the new version with only a small percentage of users?

Kubernetes supports different deployment approaches.

### Main deployment strategies

| Strategy | Explanation |
|---|---|
| Rolling Update | Gradually replaces old Pods with new Pods |
| Recreate | Deletes old Pods before creating new Pods |
| Canary | Releases the new version to a small portion of traffic first |
| Blue-Green | Runs old and new environments separately and switches traffic |

**Important:** Kubernetes Deployments support RollingUpdate and Recreate strategies directly. Canary and Blue-Green deployments are commonly implemented using Services, Ingress, service meshes, or progressive delivery tools.

---

# 2. Rolling Update Deployment

## 2.1 What is a Rolling Update?

A Rolling Update gradually replaces old application Pods with new application Pods.

Instead of deleting all old Pods and creating all new Pods at once, Kubernetes updates them progressively.

### Real-time example

Assume our application has four replicas.

Current version:

```text
Version: v1
Replicas: 4
```

We want to deploy:

```text
Version: v2
Replicas: 4
```

During the update, Kubernetes gradually replaces v1 Pods with v2 Pods.

### Rolling Update diagram

```text
BEFORE DEPLOYMENT

       Application v1

       [Pod 1 - v1]
       [Pod 2 - v1]
       [Pod 3 - v1]
       [Pod 4 - v1]


DURING DEPLOYMENT

       [Pod 1 - v2]
       [Pod 2 - v1]
       [Pod 3 - v1]
       [Pod 4 - v1]

       [Pod 1 - v2]
       [Pod 2 - v2]
       [Pod 3 - v1]
       [Pod 4 - v1]


AFTER DEPLOYMENT

       Application v2

       [Pod 1 - v2]
       [Pod 2 - v2]
       [Pod 3 - v2]
       [Pod 4 - v2]
```

The exact replacement order depends on the Deployment configuration and available cluster resources.

## 2.2 Create the First Deployment – Version 1

Create a working directory:

```bash
mkdir kubernetes-deployment-strategies
cd kubernetes-deployment-strategies
```

Create the YAML file:

```bash
vi rolling-deployment.yaml
```

### rolling-deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rolling-demo

spec:
  replicas: 4

  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1

  selector:
    matchLabels:
      app: rolling-demo

  template:
    metadata:
      labels:
        app: rolling-demo
        version: v1

    spec:
      containers:
        - name: nginx
          image: nginx:1.26
          ports:
            - containerPort: 80
```

**Trainer explanation:**

- `replicas: 4` means Kubernetes should maintain four Pods.
- `type: RollingUpdate` enables gradual replacement.
- `maxSurge: 1` allows Kubernetes to create one additional Pod above the desired replica count during an update.
- `maxUnavailable: 1` allows at most one desired replica to be unavailable during the rollout.
- `image: nginx:1.26` is the initial application version for this demonstration.

Apply:

```bash
kubectl apply -f rolling-deployment.yaml
```

Check Deployment:

```bash
kubectl get deployments
```

Check Pods:

```bash
kubectl get pods -o wide
```

Check ReplicaSets:

```bash
kubectl get replicasets
```

Check rollout status:

```bash
kubectl rollout status deployment/rolling-demo
```

## 2.3 Create a Service

We need a Service to provide a stable endpoint for the application.

Create:

```bash
vi rolling-service.yaml
```

### rolling-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: rolling-service

spec:
  type: NodePort

  selector:
    app: rolling-demo

  ports:
    - port: 80
      targetPort: 80
      nodePort: 30081
      protocol: TCP
```

Apply:

```bash
kubectl apply -f rolling-service.yaml
```

Check:

```bash
kubectl get services
```

## 2.4 Update Version 1 to Version 2

Now the development team has released a new version.

We need to update the container image.

Run:

```bash
kubectl set image deployment/rolling-demo nginx=nginx:1.27
```

**Note:** The version tags here are used to demonstrate Kubernetes rollout mechanics. In a real project, use an approved and tested application image tag or immutable image digest.

Watch the Pods:

```bash
kubectl get pods -w
```

Check rollout status:

```bash
kubectl rollout status deployment/rolling-demo
```

Check Deployment:

```bash
kubectl get deployment rolling-demo
```

Check ReplicaSets:

```bash
kubectl get rs
```

Kubernetes creates a new ReplicaSet for the updated Pod template and gradually replaces the previous Pods.

## 2.5 Check Deployment History

```bash
kubectl rollout history deployment/rolling-demo
```

View a particular revision:

```bash
kubectl rollout history deployment/rolling-demo --revision=2
```

The revision number depends on the number of changes made to the Deployment.

## 2.6 Observe Rolling Update Behavior

Run:

```bash
kubectl get pods -w
```

In another terminal:

```bash
kubectl describe deployment rolling-demo
```

Look at the Deployment events.

You may see events related to:

- Scaling up the new ReplicaSet.
- Scaling down the old ReplicaSet.
- Successful rollout completion.

### Important Rolling Update settings

| Setting | Meaning |
|---|---|
| maxSurge | Maximum additional Pods allowed above the desired replica count |
| maxUnavailable | Maximum number of desired replicas allowed to be unavailable during an update |

For example:

```yaml
replicas: 4

rollingUpdate:
  maxSurge: 1
  maxUnavailable: 1
```

Kubernetes can temporarily run up to five Pods and can have at most one of the four desired replicas unavailable during the rollout.

---

# 3. Kubernetes Rollouts

## 3.1 What is a Rollout?

A rollout is the process of updating a Deployment to a new version.

Whenever we change the Pod template, Kubernetes creates a new ReplicaSet and starts a rollout.

Examples of Pod template changes:

- Updating a container image.
- Changing environment variables.
- Changing container commands.
- Updating resource requests and limits.
- Changing labels or annotations inside the Pod template.

### Important commands

Check rollout status:

```bash
kubectl rollout status deployment/rolling-demo
```

Check rollout history:

```bash
kubectl rollout history deployment/rolling-demo
```

Check a specific revision:

```bash
kubectl rollout history deployment/rolling-demo --revision=2
```

Pause a rollout:

```bash
kubectl rollout pause deployment/rolling-demo
```

Resume a rollout:

```bash
kubectl rollout resume deployment/rolling-demo
```

Undo the previous rollout:

```bash
kubectl rollout undo deployment/rolling-demo
```

Watch the Pods:

```bash
kubectl get pods -w
```

### Real-time example

Imagine the DevOps team deploys a new application version.

During deployment, the team wants to check whether the application is healthy before continuing with additional changes.

The team can pause the Deployment, inspect it, and then resume it.

**Important:** Pausing a Deployment stops further rollout progress. It does not automatically perform application testing or health validation.

---

# 4. Rollback Deployment

## 4.1 What is a Rollback?

Rollback means returning to a previously working application version.

### Real-time production scenario

Imagine:

```text
Current Application: v1
New Application: v2
```

The DevOps team deploys v2.

After deployment:

- The application starts returning HTTP 500 errors.
- Users cannot complete payments.
- The production team detects the issue.

The team decides to restore the previous working version.

This is called a rollback.

## 4.2 Demonstrate Rollback

Check current image:

```bash
kubectl get deployment rolling-demo -o jsonpath='{.spec.template.spec.containers[0].image}'
```

Check history:

```bash
kubectl rollout history deployment/rolling-demo
```

Assume the new version is causing problems.

Run:

```bash
kubectl rollout undo deployment/rolling-demo
```

Check rollout:

```bash
kubectl rollout status deployment/rolling-demo
```

Check image:

```bash
kubectl get deployment rolling-demo -o jsonpath='{.spec.template.spec.containers[0].image}'
```

Check history again:

```bash
kubectl rollout history deployment/rolling-demo
```

## 4.3 Rollback to a Specific Revision

First check history:

```bash
kubectl rollout history deployment/rolling-demo
```

Suppose the previous working revision is revision 1.

Run:

```bash
kubectl rollout undo deployment/rolling-demo --to-revision=1
```

Check:

```bash
kubectl rollout status deployment/rolling-demo
```

**Important:** Revision numbers depend on the Deployment's rollout history. Do not assume revision 1 is always the previous working version.

## 4.4 Rollback Diagram

```text
         Deployment History

         Revision 1
         Application v1
              |
              |
              v
         Revision 2
         Application v2
              |
              |
         Production Error
              |
              |
              v
       kubectl rollout undo
              |
              |
              v
         Previous Revision
         Application v1
```

### Important points

- Rollback does not reverse database schema changes.
- Rollback does not automatically restore external dependencies.
- Kubernetes rollout history is not a permanent release archive.
- Keep application images available and use reliable image tags or digests.
- In GitOps environments, reconcile the Git configuration too. Otherwise, the GitOps controller may apply the undesired version again.

---

# 5. Canary Deployment

## 5.1 What is Canary Deployment?

Canary Deployment means releasing a new application version to a small portion of traffic first.

If the new version works correctly, we gradually increase the traffic going to it.

If the new version has problems, we can stop the rollout and return traffic to the stable version.

### Real-time production example

Imagine an e-commerce application receives 10,000 customer requests.

The production version is:

```text
Application v1
```

The development team has released:

```text
Application v2
```

Instead of sending all customers to v2, we initially expose only a small portion of traffic to v2.

For example:

```text
90% traffic → v1
10% traffic → v2
```

After successful testing:

```text
50% traffic → v1
50% traffic → v2
```

Finally:

```text
100% traffic → v2
```

**Important:** These percentages are conceptual traffic targets. A standard Kubernetes Service does not provide native weighted traffic splitting.

For precise percentage-based traffic splitting, use an Ingress controller that supports weighting, a service mesh such as Istio, or a progressive delivery controller such as Argo Rollouts.

## 5.2 Canary Architecture

```text
                    Users
                      |
                      |
                      v
                Traffic Router
                      |
              -----------------
              |               |
              v               v
         Stable v1        Canary v2
         90% traffic      10% traffic
              |               |
          ----------      ----------
          |        |      |        |
          v        v      v        v
        Pod 1    Pod 2  Pod 1    Pod 2
```

## 5.3 Simple Canary Demonstration Using Kubernetes Services

In this lab, we will demonstrate the basic Canary concept by using two Deployments and two Services.

We will use a stable application and a canary application.

**Lab limitation:** The two Services demonstrate version isolation and separate access. They do not automatically split one shared user traffic stream by percentage.

### Step 1: Create Stable Deployment

Create:

```bash
vi canary-stable.yaml
```

### canary-stable.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-stable

spec:
  replicas: 3

  selector:
    matchLabels:
      app: canary-demo
      version: stable

  template:
    metadata:
      labels:
        app: canary-demo
        version: stable

    spec:
      containers:
        - name: app
          image: nginx:stable

          ports:
            - containerPort: 80

          command:
            - /bin/sh
            - -c
            - |
              echo "Stable Application Version v1" > /usr/share/nginx/html/index.html
              exec nginx -g 'daemon off;'
```

Apply:

```bash
kubectl apply -f canary-stable.yaml
```

Check:

```bash
kubectl get pods -l version=stable
```

### Step 2: Create Canary Deployment

Create:

```bash
vi canary-new.yaml
```

### canary-new.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-canary

spec:
  replicas: 1

  selector:
    matchLabels:
      app: canary-demo
      version: canary

  template:
    metadata:
      labels:
        app: canary-demo
        version: canary

    spec:
      containers:
        - name: app
          image: nginx:stable

          ports:
            - containerPort: 80

          command:
            - /bin/sh
            - -c
            - |
              echo "Canary Application Version v2" > /usr/share/nginx/html/index.html
              exec nginx -g 'daemon off;'
```

Apply:

```bash
kubectl apply -f canary-new.yaml
```

Check:

```bash
kubectl get pods -l app=canary-demo
```

We should have:

```text
3 Stable Pods
1 Canary Pod
```

### Step 3: Create Stable Service

Create:

```bash
vi stable-service.yaml
```

### stable-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: stable-service

spec:
  selector:
    app: canary-demo
    version: stable

  ports:
    - port: 80
      targetPort: 80
```

Apply:

```bash
kubectl apply -f stable-service.yaml
```

### Step 4: Create Canary Service

Create:

```bash
vi canary-service.yaml
```

### canary-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: canary-service

spec:
  selector:
    app: canary-demo
    version: canary

  ports:
    - port: 80
      targetPort: 80
```

Apply:

```bash
kubectl apply -f canary-service.yaml
```

Check Services:

```bash
kubectl get services
```

### Step 5: Test Stable and Canary Versions

Create a temporary test Pod:

```bash
kubectl run canary-test \
  --image=curlimages/curl \
  --restart=Never \
  --command -- sleep 3600
```

Test stable version:

```bash
kubectl exec canary-test -- curl -s http://stable-service
```

Expected output:

```text
Stable Application Version v1
```

Test canary version:

```bash
kubectl exec canary-test -- curl -s http://canary-service
```

Expected output:

```text
Canary Application Version v2
```

We have successfully separated the stable and canary versions.

### Step 6: Promote Canary Version

After validating the canary application:

1. Increase the canary Deployment replicas.
2. Test the canary application.
3. Update the main traffic routing configuration to send users to the new version.
4. Reduce or remove the old stable Deployment after successful validation.

For example:

```bash
kubectl scale deployment app-canary --replicas=3
```

Check:

```bash
kubectl get pods -l app=canary-demo
```

For a simple lab promotion, change the stable Service selector to the canary version:

```bash
kubectl patch service stable-service \
  -p '{"spec":{"selector":{"app":"canary-demo","version":"canary"}}}'
```

Test again:

```bash
kubectl exec canary-test -- curl -s http://stable-service
```

Expected output:

```text
Canary Application Version v2
```

The main Service now selects the canary Pods.

**Production note:** This is a simple selector-switch demonstration, not a percentage-based canary release. For a true gradual traffic rollout, use weighted routing through a supported traffic management solution.

## 5.4 How to Implement True Percentage-Based Canary

Common approaches:

| Tool | Capability |
|---|---|
| NGINX Ingress with supported canary features | Weighted traffic routing |
| Istio | Traffic splitting and advanced traffic policies |
| Argo Rollouts | Progressive delivery with canary steps and analysis |
| Gateway API implementations | Traffic routing, depending on implementation support |

### Example Canary release plan

```text
Step 1: Deploy v2
        |
        v
Step 2: Send 5% traffic to v2
        |
        v
Step 3: Monitor errors and latency
        |
        v
Step 4: Increase to 25%
        |
        v
Step 5: Increase to 50%
        |
        v
Step 6: Send 100% traffic to v2
```

If the canary version fails health checks or performance validation, stop the promotion and route traffic back to the stable version.

---

# 6. Blue-Green Deployment

## 6.1 What is Blue-Green Deployment?

Blue-Green Deployment means maintaining two separate application environments.

- Blue = Current production version.
- Green = New application version.

We deploy and test the new version in the Green environment while users continue using Blue.

After validation, we switch the Service or traffic router from Blue to Green.

### Real-time production example

An e-commerce website is currently running:

```text
Blue Environment
Application v1
```

The DevOps team wants to deploy:

```text
Green Environment
Application v2
```

The new application is deployed and tested without changing the existing production traffic.

Once testing is successful, the team switches traffic to Green.

### Blue-Green architecture

```text
                  Users
                    |
                    v
              Main Service
                    |
             Current selector
                    |
             ----------------
             |              |
             v              v
        BLUE ENVIRONMENT
        Application v1
        [Pod 1] [Pod 2]


       GREEN ENVIRONMENT
       Application v2
       [Pod 1] [Pod 2]

       Not receiving main
       production traffic yet
```

After switching:

```text
                  Users
                    |
                    v
              Main Service
                    |
             Updated selector
                    |
                    v
             GREEN ENVIRONMENT
             Application v2
             [Pod 1] [Pod 2]


        BLUE ENVIRONMENT
        Application v1
        [Pod 1] [Pod 2]

        Available for rollback
        while kept running
```

## 6.2 Create Blue Deployment

Create:

```bash
vi blue-deployment.yaml
```

### blue-deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: blue-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: blue-green-demo
      version: blue

  template:
    metadata:
      labels:
        app: blue-green-demo
        version: blue

    spec:
      containers:
        - name: nginx
          image: nginx:stable

          ports:
            - containerPort: 80

          command:
            - /bin/sh
            - -c
            - |
              echo "BLUE - Application Version v1" > /usr/share/nginx/html/index.html
              exec nginx -g 'daemon off;'
```

Apply:

```bash
kubectl apply -f blue-deployment.yaml
```

Check:

```bash
kubectl get pods -l version=blue
```

## 6.3 Create Green Deployment

Create:

```bash
vi green-deployment.yaml
```

### green-deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: green-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: blue-green-demo
      version: green

  template:
    metadata:
      labels:
        app: blue-green-demo
        version: green

    spec:
      containers:
        - name: nginx
          image: nginx:stable

          ports:
            - containerPort: 80

          command:
            - /bin/sh
            - -c
            - |
              echo "GREEN - Application Version v2" > /usr/share/nginx/html/index.html
              exec nginx -g 'daemon off;'
```

Apply:

```bash
kubectl apply -f green-deployment.yaml
```

Check:

```bash
kubectl get pods -l app=blue-green-demo
```

We should now have:

```text
2 Blue Pods
2 Green Pods
```

## 6.4 Create the Main Production Service

Initially, the Service must select the Blue environment.

Create:

```bash
vi production-service.yaml
```

### production-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: production-service

spec:
  type: NodePort

  selector:
    app: blue-green-demo
    version: blue

  ports:
    - port: 80
      targetPort: 80
      nodePort: 30082
      protocol: TCP
```

Apply:

```bash
kubectl apply -f production-service.yaml
```

Check:

```bash
kubectl get service production-service
```

Check endpoints:

```bash
kubectl get endpoints production-service
```

The endpoints should point to the Blue Pods.

## 6.5 Test the Blue Environment

Create a temporary test Pod:

```bash
kubectl run bluegreen-test \
  --image=curlimages/curl \
  --restart=Never \
  --command -- sleep 3600
```

Test production Service:

```bash
kubectl exec bluegreen-test -- curl -s http://production-service
```

Expected output:

```text
BLUE - Application Version v1
```

At this point, Blue is serving production traffic.

## 6.6 Test Green Before Switching

We can access Green directly through a temporary test Service.

Create:

```bash
vi green-test-service.yaml
```

### green-test-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: green-test-service

spec:
  selector:
    app: blue-green-demo
    version: green

  ports:
    - port: 80
      targetPort: 80
```

Apply:

```bash
kubectl apply -f green-test-service.yaml
```

Test:

```bash
kubectl exec bluegreen-test -- curl -s http://green-test-service
```

Expected output:

```text
GREEN - Application Version v2
```

The team can validate Green without changing the production Service.

## 6.7 Switch Production Traffic from Blue to Green

After testing Green successfully, change the production Service selector.

Run:

```bash
kubectl patch service production-service \
  -p '{"spec":{"selector":{"app":"blue-green-demo","version":"green"}}}'
```

Check Service:

```bash
kubectl describe service production-service
```

Check endpoints:

```bash
kubectl get endpoints production-service
```

Test again:

```bash
kubectl exec bluegreen-test -- curl -s http://production-service
```

Expected output:

```text
GREEN - Application Version v2
```

<badge color="success">Green is now serving production traffic</badge>

## 6.8 Rollback from Green to Blue

Suppose Green has an application issue after switching.

We can immediately change the Service selector back to Blue.

Run:

```bash
kubectl patch service production-service \
  -p '{"spec":{"selector":{"app":"blue-green-demo","version":"blue"}}}'
```

Test:

```bash
kubectl exec bluegreen-test -- curl -s http://production-service
```

Expected output:

```text
BLUE - Application Version v1
```

This is the main advantage of Blue-Green deployment: if the previous environment is still healthy and available, traffic can be switched back quickly.

### Important production considerations

- Blue and Green should be compatible with the same production data and dependencies.
- Database migrations need special planning.
- Avoid destructive database changes before the rollback window closes.
- Keep the previous environment running until the new release is validated.
- Switching a Kubernetes Service selector changes which Pods receive new traffic; existing connections may continue briefly.
- Blue-Green can require additional compute capacity because both environments run at the same time.

---

# 7. Rolling Update vs Canary vs Blue-Green

| Feature | Rolling Update | Canary | Blue-Green |
|---|---|---|---|
| Deployment approach | Gradually replaces Pods | Releases to a small portion of traffic first | Runs two environments |
| Old version | Gradually removed | Kept during validation | Kept available after switch |
| New version | Gradually introduced | Introduced to selected traffic | Fully deployed before traffic switch |
| Traffic control | Usually through the same Service | Weighted traffic routing or policy | Switch Service or router |
| Rollback | Rollout undo or redeployment | Stop promotion and route traffic back | Switch traffic to previous environment |
| Resource usage | Usually moderate | Depends on canary size | Usually higher |
| Best use case | Standard application updates | Risk-controlled progressive release | Fast environment switch |

### Simple explanation for students

**Rolling Update:** Replace old Pods gradually.

**Canary:** Give the new version a small amount of traffic first.

**Blue-Green:** Prepare a complete new environment, test it, and switch traffic.

---

# 8. Intentional Failure and Troubleshooting

## Lab 1: Deploy a Bad Image

Update the rolling Deployment with a wrong image tag:

```bash
kubectl set image deployment/rolling-demo nginx=nginx:wrong-tag
```

Check:

```bash
kubectl get pods
```

Check rollout:

```bash
kubectl rollout status deployment/rolling-demo
```

The rollout may fail to complete because the new Pods cannot pull the image.

Describe a failing Pod:

```bash
kubectl describe pod POD_NAME
```

Look for:

```text
ErrImagePull
ImagePullBackOff
```

### Fix

Roll back:

```bash
kubectl rollout undo deployment/rolling-demo
```

Validate:

```bash
kubectl rollout status deployment/rolling-demo
```

Check Pods:

```bash
kubectl get pods
```

## Lab 2: Application Starts but Fails Health Checks

A new application version may start but fail its readiness or liveness checks.

Troubleshoot:

```bash
kubectl describe pod POD_NAME
```

```bash
kubectl logs POD_NAME
```

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

Possible causes:

- Wrong health endpoint.
- Incorrect container port.
- Application startup delay.
- Dependency failure.
- Application configuration problem.

## Lab 3: Service Does Not Send Traffic to Pods

Check Service:

```bash
kubectl get service production-service
```

Check endpoints:

```bash
kubectl get endpoints production-service
```

If no endpoints are present, inspect the selector:

```bash
kubectl describe service production-service
```

Check Pod labels:

```bash
kubectl get pods --show-labels
```

**Common mistake:** The Service selector does not match the Pod labels.

For example, Service:

```yaml
selector:
  app: blue-green-demo
  version: green
```

Pod:

```yaml
labels:
  app: blue-green-demo
  version: blue
```

These do not match. Therefore, the Service will not select that Pod.

---

# 9. Real-time Production Scenarios

## Scenario 1: Normal application release

The team releases a new version of a web application.

The application has multiple replicas, and the team wants Kubernetes to replace old Pods gradually.

**Recommended approach:** Rolling Update.

## Scenario 2: High-risk payment application release

The team has developed a new payment service version.

The team wants to test it with a small amount of real traffic before making it available to everyone.

**Recommended approach:** Canary Deployment with proper traffic splitting, monitoring, and rollback controls.

## Scenario 3: Large application release with fast traffic switching

The team wants to deploy a complete new environment, test it separately, and switch production traffic only after validation.

**Recommended approach:** Blue-Green Deployment.

## Scenario 4: New release causes production errors

The application was updated, but the new version is failing.

**Possible action:** Stop the rollout and use `kubectl rollout undo` if the Deployment's previous ReplicaSet is suitable.

## Scenario 5: Database schema changed during release

The team deployed a new application version and changed database columns.

The new application fails, so the team wants to roll back.

**Important:** A Kubernetes rollback only changes the application workload. It does not undo database schema changes. Database migrations should be designed to support safe application upgrades and rollbacks.

---

# 10. Interview Questions and Answers

## 1. What is a Rolling Update?

A Rolling Update gradually replaces old application Pods with new Pods without intentionally taking the entire application offline.

## 2. What is a Kubernetes Rollout?

A rollout is the process of updating a Deployment's Pod template and replacing the old ReplicaSet with a new ReplicaSet.

## 3. What is Rollback?

Rollback means returning to a previously deployed application revision.

## 4. Which command is used to check rollout status?

```bash
kubectl rollout status deployment/DEPLOYMENT_NAME
```

## 5. Which command is used to check rollout history?

```bash
kubectl rollout history deployment/DEPLOYMENT_NAME
```

## 6. Which command is used to roll back a Deployment?

```bash
kubectl rollout undo deployment/DEPLOYMENT_NAME
```

## 7. What is maxSurge?

`maxSurge` controls how many additional Pods can be created above the desired replica count during a Rolling Update.

## 8. What is maxUnavailable?

`maxUnavailable` controls how many desired replicas can be unavailable during a Rolling Update.

## 9. What is Canary Deployment?

Canary Deployment releases a new version to a small portion of traffic first. If it works correctly, the team gradually increases the traffic.

## 10. Does a standard Kubernetes Service support weighted traffic splitting?

No. A standard Kubernetes Service selects matching Pods but does not provide native percentage-based traffic splitting. A traffic management tool or controller is needed.

## 11. What is Blue-Green Deployment?

Blue-Green Deployment maintains two separate environments. The new environment is tested before production traffic is switched to it.

## 12. What is the main advantage of Blue-Green Deployment?

It allows fast traffic switching back to the previous environment if the new environment has problems, provided the old environment is still available and compatible.

## 13. What is the difference between Canary and Blue-Green?

Canary gradually exposes a small portion of traffic to a new version. Blue-Green prepares a separate complete environment and switches traffic from the old environment to the new one.

## 14. Can we perform Blue-Green deployment using Kubernetes Services?

Yes. We can run two Deployments with different version labels and change the Service selector to switch traffic.

## 15. Can we perform Canary deployment using Kubernetes?

Yes. We can run stable and canary Deployments. For weighted traffic splitting, we generally use an Ingress controller, service mesh, or progressive delivery controller.

## 16. What is the difference between Deployment and ReplicaSet?

A Deployment manages ReplicaSets and provides features such as rolling updates and rollback history. A ReplicaSet maintains the desired number of matching Pods.

## 17. What happens if the new version has an incorrect image?

The new Pods may enter `ImagePullBackOff` or `ErrImagePull`. The rollout may fail to complete, and the team can investigate and roll back.

## 18. Does `kubectl rollout undo` roll back database changes?

No. It rolls back the Kubernetes Deployment's Pod template to a previous revision. Database changes need a separate migration or recovery strategy.

---

# 11. Cleanup

Delete the Rolling Update resources:

```bash
kubectl delete -f rolling-service.yaml --ignore-not-found
kubectl delete -f rolling-deployment.yaml --ignore-not-found
```

Delete Canary resources:

```bash
kubectl delete -f stable-service.yaml --ignore-not-found
kubectl delete -f canary-service.yaml --ignore-not-found
kubectl delete -f canary-stable.yaml --ignore-not-found
kubectl delete -f canary-new.yaml --ignore-not-found
```

Delete Blue-Green resources:

```bash
kubectl delete -f production-service.yaml --ignore-not-found
kubectl delete -f green-test-service.yaml --ignore-not-found
kubectl delete -f blue-deployment.yaml --ignore-not-found
kubectl delete -f green-deployment.yaml --ignore-not-found
```

Delete temporary test Pods:

```bash
kubectl delete pod canary-test bluegreen-test --ignore-not-found
```

Verify:

```bash
kubectl get all
```

---

# 12. Final Trainer Summary

| Topic | What students should remember |
|---|---|
| Rolling Update | Gradually replaces old Pods with new Pods |
| Rollout | Tracks the Deployment update process |
| Rollback | Returns to a previous Deployment revision |
| Canary | Sends a small portion of traffic to the new version first |
| Blue-Green | Switches traffic between two separate environments |
| maxSurge | Controls extra Pods during a Rolling Update |
| maxUnavailable | Controls unavailable replicas during a Rolling Update |
| Service selector | Determines which Pods receive Service traffic |
| ReplicaSet | Maintains the desired number of matching Pods |

## Recommended teaching sequence

1. Create a Deployment with four replicas.
2. Perform a Rolling Update.
3. Watch Pod replacement using `kubectl get pods -w`.
4. Check Deployment revision history.
5. Perform a rollback.
6. Deploy stable and canary versions separately.
7. Test each version through its Service.
8. Explain how weighted traffic splitting works in production.
9. Create Blue and Green Deployments.
10. Switch the production Service from Blue to Green.
11. Simulate a failure and switch back to Blue.
12. Ask students to explain the difference between all three strategies.

**Trainer's final interview explanation:**

"In Kubernetes, we use Rolling Updates for gradual application replacement, Canary Deployments to validate a new release with limited traffic, and Blue-Green Deployments to prepare a separate environment and switch production traffic after validation. We use rollout history and rollback commands to recover from unsuccessful Deployment updates."
===================================

# Kubernetes kubectl CLI Commands – Complete Trainer Notes

## 1. Introduction to kubectl

### What is kubectl?

`kubectl` is the command-line tool used to communicate with the Kubernetes API Server.

Using kubectl, DevOps Engineers can:

- Create Pods and Deployments.
- Update container images.
- Add or remove labels.
- Scale applications.
- Expose applications using Services.
- Check logs.
- Troubleshoot application failures.
- Manage ConfigMaps and Secrets.
- Manage namespaces and storage.
- Perform rollbacks.
- Delete Kubernetes resources.

### Kubernetes architecture

```text
             DevOps Engineer
                    |
                    |
                    v
                 kubectl
                    |
                    |
                    v
             Kubernetes API Server
                    |
          -------------------------
          |           |           |
          v           v           v
       Scheduler  Controller   etcd
                   Manager
          |
          v
       Worker Nodes
          |
          v
       Pods / Containers
```

### Basic kubectl syntax

```bash
kubectl COMMAND RESOURCE NAME OPTIONS
```

Example:

```bash
kubectl get pods
```

Explanation:

- `kubectl` – Kubernetes command-line tool.
- `get` – Operation to retrieve resources.
- `pods` – Resource type.

---

# 2. Cluster Information Commands

## 2.1 Check kubectl version

```bash
kubectl version --client
```

Displays the installed kubectl client version.

To check client and server versions:

```bash
kubectl version
```

## 2.2 Check cluster information

```bash
kubectl cluster-info
```

Displays the Kubernetes control-plane endpoint and other cluster information.

## 2.3 Check nodes

```bash
kubectl get nodes
```

Displays all nodes in the cluster.

```bash
kubectl get nodes -o wide
```

Displays additional information such as node IPs and operating system details.

## 2.4 Describe a node

```bash
kubectl describe node NODE_NAME
```

Displays detailed node information, including:

- Labels
- Conditions
- Capacity
- Allocatable resources
- Running Pods
- Events

## 2.5 Check API resources

```bash
kubectl api-resources
```

Lists the resource types supported by the API server.

```bash
kubectl api-resources --namespaced=true
```

Lists namespaced resources.

```bash
kubectl api-resources --namespaced=false
```

Lists cluster-scoped resources.

## 2.6 Check API versions

```bash
kubectl api-versions
```

Displays the API groups and versions available in the cluster.

---

# 3. Basic Resource Management Commands

## 3.1 Get resources

```bash
kubectl get pods
```

Get Deployments:

```bash
kubectl get deployments
```

Get Services:

```bash
kubectl get services
```

Get ReplicaSets:

```bash
kubectl get replicasets
```

Get ConfigMaps:

```bash
kubectl get configmaps
```

Get Secrets:

```bash
kubectl get secrets
```

Get Persistent Volumes:

```bash
kubectl get pv
```

Get Persistent Volume Claims:

```bash
kubectl get pvc
```

Get StatefulSets:

```bash
kubectl get statefulsets
```

Get DaemonSets:

```bash
kubectl get daemonsets
```

Get Jobs:

```bash
kubectl get jobs
```

Get CronJobs:

```bash
kubectl get cronjobs
```

## 3.2 Get all common resources

```bash
kubectl get all
```

Displays common resources in the current namespace.

Important: `kubectl get all` does not literally show every Kubernetes resource. For example, it does not include every Secret, ConfigMap, PV, or PVC.

## 3.3 Get resources in all namespaces

```bash
kubectl get pods -A
```

Equivalent:

```bash
kubectl get pods --all-namespaces
```

Get all common resources across namespaces:

```bash
kubectl get all -A
```

## 3.4 Get resources in a particular namespace

```bash
kubectl get pods -n development
```

```bash
kubectl get deployments -n development
```

```bash
kubectl get services -n development
```

## 3.5 Get detailed output

```bash
kubectl get pods -o wide
```

```bash
kubectl get pods -o yaml
```

```bash
kubectl get pods -o json
```

### Output format explanation

| Option | Purpose |
|---|---|
| `-o wide` | Additional columns |
| `-o yaml` | Complete YAML representation |
| `-o json` | JSON representation |
| `-o name` | Resource names with resource type |
| `-o custom-columns` | Custom table columns |

Example:

```bash
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,IP:.status.podIP
```

## 3.6 Watch resource changes

```bash
kubectl get pods -w
```

Watch Deployments:

```bash
kubectl get deployments -w
```

Watch nodes:

```bash
kubectl get nodes -w
```

`-w` means watch. It continuously displays changes until you stop it with `Ctrl+C`.

---

# 4. Create Resources Directly from CLI

## 4.1 Create a Pod using kubectl run

```bash
kubectl run nginx-pod --image=nginx
```

Explanation:

- `run` creates a Pod.
- `nginx-pod` is the Pod name.
- `--image=nginx` specifies the container image.

Check:

```bash
kubectl get pods
```

Create a Pod with a specific image tag:

```bash
kubectl run nginx-pod --image=nginx:stable
```

Create a Pod in a namespace:

```bash
kubectl run nginx-pod --image=nginx --namespace=development
```

Create a Pod with a label:

```bash
kubectl run nginx-pod --image=nginx --labels="app=frontend"
```

Create a Pod with multiple labels:

```bash
kubectl run nginx-pod --image=nginx --labels="app=frontend,env=dev,team=platform"
```

Create a Pod with a container port declaration:

```bash
kubectl run nginx-pod --image=nginx --port=80
```

Create a Pod with environment variables:

```bash
kubectl run app-pod --image=busybox:1.36 --env="APP_ENV=development" --command -- sleep 3600
```

Create an interactive temporary Pod:

```bash
kubectl run test-pod --image=busybox:1.36 -it --rm -- sh
```

This opens a shell inside the temporary Pod. The Pod is removed when the session exits.

## 4.2 Create a Deployment using CLI

```bash
kubectl create deployment nginx-deployment --image=nginx
```

Create a Deployment with three replicas:

```bash
kubectl create deployment nginx-deployment --image=nginx --replicas=3
```

Check:

```bash
kubectl get deployments
```

## 4.3 Create a Service using CLI

Create a ClusterIP Service:

```bash
kubectl expose deployment nginx-deployment --name=nginx-service --port=80 --target-port=80
```

Create a NodePort Service:

```bash
kubectl expose deployment nginx-deployment --name=nginx-nodeport --type=NodePort --port=80 --target-port=80
```

Create a LoadBalancer Service:

```bash
kubectl expose deployment nginx-deployment --name=nginx-lb --type=LoadBalancer --port=80 --target-port=80
```

Check:

```bash
kubectl get services
```

**Important:** `kubectl expose` creates a Service using the selected resource's labels. It does not create a cloud load balancer on its own; a compatible cloud integration is required.

---

# 5. Label Commands – Very Important

## 5.1 What is a Label?

A label is a key-value pair attached to a Kubernetes resource.

Labels help us organize, identify, and select resources.

Real-time example:

Imagine an organization has multiple application Pods:

- Frontend
- Backend
- Payment
- Database

We can use labels to identify each application.

Example:

```text
app=frontend
app=backend
app=payment
app=database
```

## 5.2 Add a label to an existing Pod

First, create a Pod:

```bash
kubectl run nginx-pod --image=nginx
```

Add a label:

```bash
kubectl label pod nginx-pod app=frontend
```

Check labels:

```bash
kubectl get pods --show-labels
```

Expected example:

```text
NAME        READY   STATUS    LABELS
nginx-pod   1/1     Running   app=frontend
```

## 5.3 Add multiple labels to a Pod

```bash
kubectl label pod nginx-pod env=development
```

```bash
kubectl label pod nginx-pod team=devops
```

```bash
kubectl label pod nginx-pod tier=web
```

Check:

```bash
kubectl get pod nginx-pod --show-labels
```

## 5.4 Add a label to a Deployment

```bash
kubectl label deployment nginx-deployment env=production
```

Check:

```bash
kubectl get deployment nginx-deployment --show-labels
```

Important: This command labels the Deployment object. It does not automatically add that label to its existing Pods.

## 5.5 Add a label to the Pods created by a Deployment

For Pods managed by a Deployment, update the Pod template labels:

```bash
kubectl patch deployment nginx-deployment --type=merge -p '{"spec":{"template":{"metadata":{"labels":{"environment":"production"}}}}}'
```

Check:

```bash
kubectl get pods --show-labels
```

Kubernetes creates replacement Pods because the Pod template has changed.

## 5.6 Overwrite an existing label

Suppose a Pod has:

```text
env=development
```

Change it to:

```text
env=production
```

Run:

```bash
kubectl label pod nginx-pod env=production --overwrite
```

Without `--overwrite`, Kubernetes rejects the change if the key already exists with a different value.

## 5.7 Remove a label

```bash
kubectl label pod nginx-pod env-
```

The hyphen after the label key means remove the label.

Remove another label:

```bash
kubectl label pod nginx-pod team-
```

## 5.8 Display labels

```bash
kubectl get pods --show-labels
```

Display labels for Deployments:

```bash
kubectl get deployments --show-labels
```

Display a particular resource:

```bash
kubectl get pod nginx-pod --show-labels
```

## 5.9 Filter resources using labels

Get Pods with a particular label:

```bash
kubectl get pods -l app=frontend
```

Get Pods with environment label:

```bash
kubectl get pods -l env=development
```

Get Pods with multiple labels:

```bash
kubectl get pods -l app=frontend,env=development
```

This uses AND matching: both labels must match.

Get Pods that do not have a label value:

```bash
kubectl get pods -l 'env!=production'
```

Get Pods where a label key exists:

```bash
kubectl get pods -l 'env'
```

Get Pods where a label key does not exist:

```bash
kubectl get pods -l '!env'
```

Get Pods whose environment is development or testing:

```bash
kubectl get pods -l 'env in (development,testing)'
```

Get Pods whose environment is not production:

```bash
kubectl get pods -l 'env notin (production)'
```

## 5.10 Label Nodes

Check nodes:

```bash
kubectl get nodes
```

Add a label to a node:

```bash
kubectl label node minikube hardware=t2-medium
```

Check:

```bash
kubectl get nodes --show-labels
```

Filter nodes:

```bash
kubectl get nodes -l hardware=t2-medium
```

Overwrite a node label:

```bash
kubectl label node minikube hardware=m5-large --overwrite
```

Remove a node label:

```bash
kubectl label node minikube hardware-
```

**Trainer point:** Labels are used by Services, Deployments, ReplicaSets, scheduling rules, and many other Kubernetes features.

---

# 6. Annotation Commands

## 6.1 What is an Annotation?

Annotations are key-value metadata used to store additional information about a Kubernetes resource.

Unlike labels, annotations are not primarily used for selecting resources.

Examples:

- Owner information
- Release notes
- Build information
- Documentation links
- Deployment descriptions

## 6.2 Add an annotation to a Pod

```bash
kubectl annotate pod nginx-pod owner="DevOps Team"
```

Check:

```bash
kubectl describe pod nginx-pod
```

## 6.3 Add an annotation to a Deployment

```bash
kubectl annotate deployment nginx-deployment description="Frontend application deployment"
```

## 6.4 Overwrite an annotation

```bash
kubectl annotate deployment nginx-deployment description="Production frontend deployment" --overwrite
```

## 6.5 Remove an annotation

```bash
kubectl annotate deployment nginx-deployment description-
```

## 6.6 View annotations

```bash
kubectl get deployment nginx-deployment -o yaml
```

Look under:

```yaml
metadata:
  annotations:
```

---

# 7. Scaling Commands

## 7.1 What is Scaling?

Scaling means increasing or decreasing the number of application replicas.

Real-time example:

An e-commerce application normally receives 100 requests per minute.

During a sale, traffic increases significantly.

We may increase the number of Pods to handle the additional load.

## 7.2 Scale a Deployment to 3 replicas

```bash
kubectl scale deployment nginx-deployment --replicas=3
```

Check:

```bash
kubectl get deployments
```

```bash
kubectl get pods
```

## 7.3 Scale to 5 replicas

```bash
kubectl scale deployment nginx-deployment --replicas=5
```

## 7.4 Scale down to 2 replicas

```bash
kubectl scale deployment nginx-deployment --replicas=2
```

## 7.5 Scale a ReplicaSet

```bash
kubectl scale replicaset myrs --replicas=4
```

## 7.6 Scale a StatefulSet

```bash
kubectl scale statefulset mysql --replicas=3
```

## 7.7 Scale a Deployment in a particular namespace

```bash
kubectl scale deployment nginx-deployment --replicas=4 -n development
```

**Important:** Manual scaling can be overridden by an HPA or another controller managing the replica count.

---

# 8. Update and Change Commands

## 8.1 Update the container image

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:stable
```

General syntax:

```bash
kubectl set image deployment/DEPLOYMENT_NAME CONTAINER_NAME=IMAGE
```

Check rollout:

```bash
kubectl rollout status deployment/nginx-deployment
```

## 8.2 Update image in a particular namespace

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:stable -n development
```

## 8.3 Update an environment variable

```bash
kubectl set env deployment/nginx-deployment APP_ENV=production
```

Add another environment variable:

```bash
kubectl set env deployment/nginx-deployment LOG_LEVEL=info
```

Remove an environment variable:

```bash
kubectl set env deployment/nginx-deployment LOG_LEVEL-
```

Display environment variables in the Pod template:

```bash
kubectl set env deployment/nginx-deployment --list
```

## 8.4 Update multiple environment variables

```bash
kubectl set env deployment/nginx-deployment APP_ENV=production LOG_LEVEL=info
```

## 8.5 Update resources

Set CPU and memory requests and limits:

```bash
kubectl set resources deployment/nginx-deployment -c nginx --requests=cpu=100m,memory=128Mi --limits=cpu=500m,memory=256Mi
```

Check:

```bash
kubectl describe deployment nginx-deployment
```

## 8.6 Update Service ports

Service port changes can be performed using `kubectl edit` or `kubectl patch`, depending on the required change.

Example:

```bash
kubectl edit service nginx-service
```

---

# 9. Edit, Patch and Apply Commands

These commands are very important in real-time production environments.

## 9.1 kubectl edit

`kubectl edit` opens the live Kubernetes resource definition in an editor.

Example:

```bash
kubectl edit deployment nginx-deployment
```

Change the required field, save, and exit.

Kubernetes applies the accepted change.

Edit a Service:

```bash
kubectl edit service nginx-service
```

Edit a Pod:

```bash
kubectl edit pod nginx-pod
```

**Important:** Many Pod fields are immutable after creation. You cannot freely change every field of an existing Pod. For workload changes, update the Deployment template instead.

## 9.2 kubectl patch

`kubectl patch` updates specific fields of an existing resource without replacing the entire resource definition.

Example: Update a Deployment's replica count.

```bash
kubectl patch deployment nginx-deployment --type=merge -p '{"spec":{"replicas":4}}'
```

Example: Update an image.

```bash
kubectl patch deployment nginx-deployment --type=merge -p '{"spec":{"template":{"spec":{"containers":[{"name":"nginx","image":"nginx:stable"}]}}}}'
```

Example: Add a label to a Deployment:

```bash
kubectl patch deployment nginx-deployment --type=merge -p '{"metadata":{"labels":{"team":"devops"}}}'
```

Example: Add a label to the Pod template:

```bash
kubectl patch deployment nginx-deployment --type=merge -p '{"spec":{"template":{"metadata":{"labels":{"team":"devops"}}}}'
```

## 9.3 Patch Service type

Change a Service to NodePort:

```bash
kubectl patch service nginx-service -p '{"spec":{"type":"NodePort"}}'
```

## 9.4 kubectl apply

Apply a resource from YAML:

```bash
kubectl apply -f deployment.yaml
```

Apply multiple YAML files:

```bash
kubectl apply -f .
```

Apply a directory recursively:

```bash
kubectl apply -R -f ./kubernetes/
```

Apply YAML from standard input:

```bash
kubectl apply -f -
```

Example:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: cli-pod
spec:
  containers:
    - name: nginx
      image: nginx:stable
EOF
```

## 9.5 kubectl create

Create a resource from a YAML file:

```bash
kubectl create -f deployment.yaml
```

Unlike `apply`, `create` expects the resource not to exist already.

Create a namespace:

```bash
kubectl create namespace development
```

Create a ConfigMap:

```bash
kubectl create configmap app-config --from-literal=APP_ENV=development
```

Create a Secret:

```bash
kubectl create secret generic db-secret --from-literal=DB_USERNAME=demo
```

For real credentials, avoid putting passwords directly into shell commands because they may appear in shell history or process information.

## 9.6 Generate YAML without creating a resource

Generate a Pod YAML:

```bash
kubectl run nginx-pod --image=nginx --dry-run=client -o yaml
```

Generate a Deployment YAML:

```bash
kubectl create deployment nginx-deployment --image=nginx --dry-run=client -o yaml
```

Generate a Service YAML:

```bash
kubectl expose deployment nginx-deployment --name=nginx-service --port=80 --dry-run=client -o yaml
```

`--dry-run=client` generates or validates the object locally without creating it in the cluster.

Save generated YAML:

```bash
kubectl create deployment nginx-deployment --image=nginx --dry-run=client -o yaml > deployment.yaml
```

---

# 10. Delete Commands

## 10.1 Delete a Pod

```bash
kubectl delete pod nginx-pod
```

## 10.2 Delete a Deployment

```bash
kubectl delete deployment nginx-deployment
```

## 10.3 Delete a Service

```bash
kubectl delete service nginx-service
```

## 10.4 Delete a ReplicaSet

```bash
kubectl delete replicaset myrs
```

## 10.5 Delete a ConfigMap

```bash
kubectl delete configmap app-config
```

## 10.6 Delete a Secret

```bash
kubectl delete secret db-secret
```

## 10.7 Delete multiple Pods

```bash
kubectl delete pod nginx-pod app-pod test-pod
```

## 10.8 Delete resources using YAML

```bash
kubectl delete -f deployment.yaml
```

Delete multiple files:

```bash
kubectl delete -f deployment.yaml -f service.yaml
```

## 10.9 Delete Pods using a label selector

```bash
kubectl delete pods -l app=frontend
```

## 10.10 Delete all Pods in the current namespace

```bash
kubectl delete pods --all
```

**Warning:** This deletes every Pod in the current namespace, including Pods managed by controllers. Controllers may recreate their Pods.

## 10.11 Force-delete a Pod

```bash
kubectl delete pod nginx-pod --grace-period=0 --force
```

Use force deletion only when necessary. It does not guarantee that a process on a node has stopped immediately.

---

# 11. Troubleshooting Commands

## 11.1 Describe a Pod

```bash
kubectl describe pod nginx-pod
```

Displays:

- Pod details
- Node assignment
- Labels
- Container information
- Events
- Health probe results
- Volume information

## 11.2 Check logs

```bash
kubectl logs nginx-pod
```

Check logs for a specific container:

```bash
kubectl logs nginx-pod -c nginx
```

Follow logs continuously:

```bash
kubectl logs -f nginx-pod
```

Show the last 50 lines:

```bash
kubectl logs nginx-pod --tail=50
```

Show logs from the last 10 minutes:

```bash
kubectl logs nginx-pod --since=10m
```

Show logs with timestamps:

```bash
kubectl logs nginx-pod --timestamps
```

## 11.3 Previous container logs

If a container restarts, check the previous container's logs:

```bash
kubectl logs nginx-pod --previous
```

For a particular container:

```bash
kubectl logs nginx-pod -c nginx --previous
```

## 11.4 Execute commands inside a container

```bash
kubectl exec nginx-pod -- ls /
```

Open a shell:

```bash
kubectl exec -it nginx-pod -- /bin/sh
```

If Bash is available:

```bash
kubectl exec -it nginx-pod -- /bin/bash
```

Check environment variables:

```bash
kubectl exec nginx-pod -- printenv
```

Check a particular environment variable:

```bash
kubectl exec nginx-pod -- printenv APP_ENV
```

Check files:

```bash
kubectl exec nginx-pod -- ls -l /usr/share/nginx/html
```

Check listening ports inside a container, if the necessary tools are installed:

```bash
kubectl exec nginx-pod -- sh -c 'cat /proc/net/tcp'
```

## 11.5 Copy files to and from Pods

Copy a local file into a Pod:

```bash
kubectl cp index.html nginx-pod:/tmp/index.html
```

Copy a file from a Pod to the local machine:

```bash
kubectl cp nginx-pod:/etc/hostname ./hostname.txt
```

For a Pod with multiple containers, specify the container:

```bash
kubectl cp ./index.html nginx-pod:/tmp/index.html -c nginx
```

## 11.6 Check Events

```bash
kubectl get events
```

Sort events by time:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

Check events in all namespaces:

```bash
kubectl get events -A
```

## 11.7 Check resource usage

```bash
kubectl top nodes
```

```bash
kubectl top pods
```

```bash
kubectl top pods -A
```

```bash
kubectl top pod nginx-pod --containers
```

These commands require the Kubernetes Metrics API to be available, commonly through Metrics Server.

---

# 12. Rollout Commands

## 12.1 Check rollout status

```bash
kubectl rollout status deployment/nginx-deployment
```

## 12.2 Check rollout history

```bash
kubectl rollout history deployment/nginx-deployment
```

## 12.3 Check a specific revision

```bash
kubectl rollout history deployment/nginx-deployment --revision=2
```

## 12.4 Undo the latest rollout

```bash
kubectl rollout undo deployment/nginx-deployment
```

## 12.5 Undo to a specific revision

```bash
kubectl rollout undo deployment/nginx-deployment --to-revision=1
```

## 12.6 Pause rollout

```bash
kubectl rollout pause deployment/nginx-deployment
```

## 12.7 Resume rollout

```bash
kubectl rollout resume deployment/nginx-deployment
```

## 12.8 Restart a Deployment

```bash
kubectl rollout restart deployment/nginx-deployment
```

This triggers a rolling restart by updating the Pod template.

## 12.9 Watch rollout

```bash
kubectl rollout status deployment/nginx-deployment --watch
```

---

# 13. Service Commands

## 13.1 List Services

```bash
kubectl get services
```

## 13.2 Describe a Service

```bash
kubectl describe service nginx-service
```

## 13.3 Expose a Deployment

```bash
kubectl expose deployment nginx-deployment --port=80 --target-port=80
```

## 13.4 Create NodePort Service

```bash
kubectl expose deployment nginx-deployment --type=NodePort --port=80
```

## 13.5 Create LoadBalancer Service

```bash
kubectl expose deployment nginx-deployment --type=LoadBalancer --port=80
```

## 13.6 Check Endpoints

```bash
kubectl get endpoints
```

Check a specific Service:

```bash
kubectl get endpoints nginx-service
```

## 13.7 Check EndpointSlices

```bash
kubectl get endpointslices
```

## 13.8 Port forwarding

Forward local port 8080 to Service port 80:

```bash
kubectl port-forward service/nginx-service 8080:80
```

Now access:

```bash
curl http://localhost:8080
```

Forward local port 8080 to a Pod port 80:

```bash
kubectl port-forward pod/nginx-pod 8080:80
```

Port forwarding is useful for temporary testing and troubleshooting.

---

# 14. Namespace Commands

## 14.1 Get namespaces

```bash
kubectl get namespaces
```

## 14.2 Create a namespace

```bash
kubectl create namespace development
```

## 14.3 Create a Pod in a namespace

```bash
kubectl run nginx-pod --image=nginx -n development
```

## 14.4 Get Pods in a namespace

```bash
kubectl get pods -n development
```

## 14.5 Get all Pods in all namespaces

```bash
kubectl get pods -A
```

## 14.6 Delete a namespace

```bash
kubectl delete namespace development
```

Warning: Deleting a namespace deletes the namespaced resources inside it.

## 14.7 Set the default namespace

```bash
kubectl config set-context --current --namespace=development
```

Return to default:

```bash
kubectl config set-context --current --namespace=default
```

---

# 15. ConfigMap and Secret Commands

## 15.1 Create a ConfigMap from literal values

```bash
kubectl create configmap app-config --from-literal=APP_ENV=dev
```

Add multiple values:

```bash
kubectl create configmap app-config --from-literal=APP_ENV=dev --from-literal=APP_PORT=8080
```

## 15.2 Create a ConfigMap from a file

```bash
kubectl create configmap app-config --from-file=app.properties
```

## 15.3 Get ConfigMaps

```bash
kubectl get configmaps
```

## 15.4 Describe ConfigMap

```bash
kubectl describe configmap app-config
```

## 15.5 Create a Secret

```bash
kubectl create secret generic db-secret --from-literal=username=demo
```

## 15.6 Create a Secret from a file

```bash
kubectl create secret generic tls-files --from-file=certificate.crt --from-file=private.key
```

Use appropriate TLS Secret types and key names when creating actual TLS resources.

## 15.7 Get Secrets

```bash
kubectl get secrets
```

## 15.8 Describe Secret

```bash
kubectl describe secret db-secret
```

Do not print real Secret values into terminals, logs, or shared screenshots unnecessarily.

---

# 16. Storage Commands

## 16.1 Get Persistent Volumes

```bash
kubectl get pv
```

## 16.2 Get Persistent Volume Claims

```bash
kubectl get pvc
```

## 16.3 Get StorageClasses

```bash
kubectl get storageclass
```

## 16.4 Describe a PV

```bash
kubectl describe pv demo-pv
```

## 16.5 Describe a PVC

```bash
kubectl describe pvc demo-pvc
```

## 16.6 Get volume information from a Pod

```bash
kubectl describe pod nginx-pod
```

Check the Volumes and Mounts sections.

---

# 17. Node Management and Scheduling Commands

## 17.1 Add a node label

```bash
kubectl label node minikube hardware=ssd
```

## 17.2 Check node labels

```bash
kubectl get nodes --show-labels
```

## 17.3 Remove a node label

```bash
kubectl label node minikube hardware-
```

## 17.4 Cordon a node

```bash
kubectl cordon NODE_NAME
```

Cordon marks a node unschedulable for new ordinary Pods.

Existing Pods continue running.

## 17.5 Uncordon a node

```bash
kubectl uncordon NODE_NAME
```

Allows new Pods to be scheduled on the node again.

## 17.6 Drain a node

```bash
kubectl drain NODE_NAME --ignore-daemonsets
```

Drain evicts eligible Pods so that a node can undergo maintenance.

Depending on the workloads, additional flags or preparation may be required.

**Important:** Understand PodDisruptionBudgets, local storage, DaemonSets, and workload availability before draining a production node.

## 17.7 Check node taints

```bash
kubectl describe node NODE_NAME
```

## 17.8 Add a taint

```bash
kubectl taint nodes NODE_NAME dedicated=database:NoSchedule
```

## 17.9 Remove a taint

```bash
kubectl taint nodes NODE_NAME dedicated:NoSchedule-
```

---

# 18. Autoscaling Commands

## 18.1 Create an HPA

```bash
kubectl autoscale deployment nginx-deployment --cpu-percent=50 --min=2 --max=10
```

This creates a Horizontal Pod Autoscaler targeting the Deployment.

It requires resource metrics to be available and appropriate resource requests to be configured.

## 18.2 Check HPA

```bash
kubectl get hpa
```

## 18.3 Describe HPA

```bash
kubectl describe hpa nginx-deployment
```

## 18.4 Delete HPA

```bash
kubectl delete hpa nginx-deployment
```

---

# 19. Job and CronJob Commands

## 19.1 Create a Job

```bash
kubectl create job hello-job --image=busybox:1.36 -- echo "Hello Kubernetes"
```

## 19.2 Check Jobs

```bash
kubectl get jobs
```

## 19.3 Check Job logs

```bash
kubectl logs job/hello-job
```

## 19.4 Create a CronJob

```bash
kubectl create cronjob hello-cron --image=busybox:1.36 --schedule="*/5 * * * *" -- echo "Hello from CronJob"
```

## 19.5 Check CronJobs

```bash
kubectl get cronjobs
```

## 19.6 Describe CronJob

```bash
kubectl describe cronjob hello-cron
```

## 19.7 Delete CronJob

```bash
kubectl delete cronjob hello-cron
```

---

# 20. Context and Configuration Commands

## 20.1 Check current context

```bash
kubectl config current-context
```

## 20.2 List contexts

```bash
kubectl config get-contexts
```

## 20.3 Switch context

```bash
kubectl config use-context CONTEXT_NAME
```

## 20.4 View Kubernetes configuration

```bash
kubectl config view
```

## 20.5 View raw configuration

```bash
kubectl config view --raw
```

Warning: Raw configuration may expose credentials or certificate data. Do not share it publicly.

## 20.6 Set current namespace

```bash
kubectl config set-context --current --namespace=development
```

## 20.7 Display current cluster and namespace

```bash
kubectl config view --minify
```

---

# 21. RBAC and Authorization Commands

## 21.1 Check what the current user can do

```bash
kubectl auth can-i get pods
```

Check whether the user can create Deployments:

```bash
kubectl auth can-i create deployments
```

Check whether the user can delete Pods in a namespace:

```bash
kubectl auth can-i delete pods -n development
```

## 21.2 Check all permissions

```bash
kubectl auth can-i --list
```

## 21.3 Check permissions as another user

```bash
kubectl auth can-i get pods --as=developer
```

This requires appropriate authorization to impersonate that user.

## 21.4 List ServiceAccounts

```bash
kubectl get serviceaccounts
```

## 21.5 List Roles and RoleBindings

```bash
kubectl get roles
```

```bash
kubectl get rolebindings
```

## 21.6 List ClusterRoles and ClusterRoleBindings

```bash
kubectl get clusterroles
```

```bash
kubectl get clusterrolebindings
```

---

# 22. Advanced Query Commands

## 22.1 Get a specific field using jsonpath

Get Pod IP:

```bash
kubectl get pod nginx-pod -o jsonpath='{.status.podIP}'
```

Get Pod node name:

```bash
kubectl get pod nginx-pod -o jsonpath='{.spec.nodeName}'
```

Get Deployment image:

```bash
kubectl get deployment nginx-deployment -o jsonpath='{.spec.template.spec.containers[0].image}'
```

Get all Pod names:

```bash
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
```

Get all Pod IPs:

```bash
kubectl get pods -o jsonpath='{.items[*].status.podIP}'
```

Get all node names:

```bash
kubectl get nodes -o jsonpath='{.items[*].metadata.name}'
```

## 22.2 Custom columns

```bash
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName
```

## 22.3 Sort Pods by creation time

```bash
kubectl get pods --sort-by=.metadata.creationTimestamp
```

Sort nodes by CPU capacity:

```bash
kubectl get nodes --sort-by=.status.capacity.cpu
```

## 22.4 Explain Kubernetes YAML fields

```bash
kubectl explain pod
```

```bash
kubectl explain deployment
```

```bash
kubectl explain deployment.spec
```

```bash
kubectl explain deployment.spec.template.spec.containers
```

This is very useful when learning Kubernetes YAML without memorizing every field.

---

# 23. Useful Command Shortcuts

Kubernetes has short names for many resource types.

| Full resource | Short name |
|---|---|
| pods | po |
| services | svc |
| deployments | deploy |
| replicasets | rs |
| namespaces | ns |
| nodes | no |
| persistentvolumes | pv |
| persistentvolumeclaims | pvc |
| configmaps | cm |
| secrets | secrets |
| statefulsets | sts |
| daemonsets | ds |
| jobs | jobs |
| cronjobs | cj |
| horizontalpodautoscalers | hpa |
| serviceaccounts | sa |

Examples:

```bash
kubectl get po
```

```bash
kubectl get deploy
```

```bash
kubectl get svc
```

```bash
kubectl get rs
```

```bash
kubectl get ns
```

```bash
kubectl get no
```

```bash
kubectl get sts
```

```bash
kubectl get ds
```

---

# 24. Practical CLI-Only Demonstration

This lab combines the important commands without manually writing YAML files.

## Step 1: Create a Deployment

```bash
kubectl create deployment webapp --image=nginx --replicas=2
```

## Step 2: Check Deployment

```bash
kubectl get deployments
```

## Step 3: Check Pods

```bash
kubectl get pods -o wide
```

## Step 4: Add a label to the Deployment

```bash
kubectl label deployment webapp env=development
```

## Step 5: Add a label to the Pod template

```bash
kubectl patch deployment webapp --type=merge -p '{"spec":{"template":{"metadata":{"labels":{"tier":"frontend"}}}}}'
```

## Step 6: Check Pod labels

```bash
kubectl get pods --show-labels
```

## Step 7: Filter using labels

```bash
kubectl get pods -l app=webapp
```

## Step 8: Scale Deployment

```bash
kubectl scale deployment webapp --replicas=4
```

## Step 9: Expose the Deployment

```bash
kubectl expose deployment webapp --type=NodePort --port=80
```

## Step 10: Check Service

```bash
kubectl get svc
```

## Step 11: Update container image

```bash
kubectl set image deployment/webapp nginx=nginx:stable
```

## Step 12: Check rollout

```bash
kubectl rollout status deployment/webapp
```

## Step 13: Check history

```bash
kubectl rollout history deployment/webapp
```

## Step 14: Restart Deployment

```bash
kubectl rollout restart deployment/webapp
```

## Step 15: Check logs

```bash
kubectl logs deployment/webapp
```

## Step 16: Execute a command in a Pod

```bash
kubectl exec -it POD_NAME -- /bin/sh
```

Replace `POD_NAME` with one of the actual Pod names returned by:

```bash
kubectl get pods
```

## Step 17: Scale down

```bash
kubectl scale deployment webapp --replicas=2
```

## Step 18: Delete Service

```bash
kubectl delete service webapp
```

## Step 19: Delete Deployment

```bash
kubectl delete deployment webapp
```

---

# 25. Important kubectl Command Summary

| Requirement | Command |
|---|---|
| List Pods | `kubectl get pods` |
| List all namespace Pods | `kubectl get pods -A` |
| Create Pod | `kubectl run` |
| Create Deployment | `kubectl create deployment` |
| Create Service | `kubectl expose` |
| Add Pod label | `kubectl label pod` |
| Add Deployment label | `kubectl label deployment` |
| Remove label | `kubectl label pod NAME key-` |
| Overwrite label | `kubectl label pod NAME key=value --overwrite` |
| Filter labels | `kubectl get pods -l key=value` |
| Add annotation | `kubectl annotate` |
| Scale Deployment | `kubectl scale deployment` |
| Update image | `kubectl set image` |
| Update environment | `kubectl set env` |
| Update resources | `kubectl set resources` |
| Edit resource | `kubectl edit` |
| Patch resource | `kubectl patch` |
| Apply YAML | `kubectl apply -f` |
| Generate YAML | `kubectl create --dry-run=client -o yaml` |
| Delete resource | `kubectl delete` |
| Describe resource | `kubectl describe` |
| View logs | `kubectl logs` |
| Follow logs | `kubectl logs -f` |
| Previous logs | `kubectl logs --previous` |
| Enter container | `kubectl exec -it` |
| Copy files | `kubectl cp` |
| Port forwarding | `kubectl port-forward` |
| Check events | `kubectl get events` |
| Restart Deployment | `kubectl rollout restart` |
| Rollback | `kubectl rollout undo` |
| Rollout history | `kubectl rollout history` |
| Check node labels | `kubectl get nodes --show-labels` |
| Cordon node | `kubectl cordon` |
| Uncordon node | `kubectl uncordon` |
| Drain node | `kubectl drain` |
| Check permissions | `kubectl auth can-i` |
| Explain YAML fields | `kubectl explain` |
| Check resource usage | `kubectl top` |

---

# 26. Trainer Notes – Important Concepts to Explain

### 1. Difference between create and apply

- `kubectl create` creates a new resource.
- `kubectl apply` creates or updates a resource using declarative configuration.
- `kubectl apply` is commonly used with YAML files in production workflows.

### 2. Difference between label and annotation

- Labels are used to identify and select resources.
- Annotations store additional metadata and information.
- Services and Deployments commonly use label selectors.

### 3. Difference between edit and patch

- `kubectl edit` opens the resource definition for interactive editing.
- `kubectl patch` updates selected fields directly from the CLI.

### 4. Difference between Pod and Deployment scaling

- Scaling a Deployment changes the desired number of replicas.
- Pods are generally managed by controllers.
- Manually deleting a Deployment-managed Pod does not permanently reduce the desired replica count.

### 5. Difference between logs and describe

- `kubectl logs` displays application/container output.
- `kubectl describe` displays resource details and events.
- Both commands are essential for troubleshooting.

### 6. Why labels are important

Labels connect Kubernetes resources.

For example:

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
Service
```

The Deployment and ReplicaSet use selectors to manage Pods. A Service uses selectors to identify the Pods receiving traffic.

---

# 27. Practice Assignments for Students

Ask students to perform the following tasks using only CLI commands.

1. Create a Pod named `frontend` using the Nginx image.
2. Add labels `app=frontend`, `env=dev`, and `team=devops`.
3. Display all labels.
4. Change `env=dev` to `env=production`.
5. Remove the `team` label.
6. Filter Pods using `app=frontend`.
7. Create a Deployment named `payment` with three replicas.
8. Add a Deployment-level label `owner=payments`.
9. Add a Pod-template label `tier=backend`.
10. Scale the Deployment to five replicas.
11. Update its image.
12. Expose the Deployment using NodePort.
13. Check the Service endpoints.
14. Check application logs.
15. Enter a running Pod and execute Linux commands.
16. Add an annotation to the Deployment.
17. Restart the Deployment.
18. Check rollout history.
19. Perform a rollback.
20. Delete the Deployment and Service.

---

# Final Message for Students

A Kubernetes DevOps Engineer should be comfortable with both declarative YAML management and imperative CLI operations.

In production:

- YAML and Git are commonly used to define the desired state.
- `kubectl` is used to inspect, validate, troubleshoot, and perform approved operational tasks.
- GitOps tools such as Argo CD may manage the desired state and reconcile manual changes.
- Always understand the impact of commands before running them in production.

**Trainer's key advice:** Do not memorize commands without understanding them. For every command, understand what resource it changes, why we use it, what output we expect, and how to verify whether the operation succeeded.
==========================================

# Kubernetes Networking and Volumes – Complete Practical Training Notes

## Table of Contents

1. Kubernetes Networking
2. Multi-Container Pod
3. Kubernetes Deployment
4. Kubernetes Service – ClusterIP
5. Understanding Labels and Selectors
6. Kubernetes Networking Hands-on Commands
7. Kubernetes Volumes
8. EmptyDir Volume
9. HostPath Volume
10. Difference Between EmptyDir and HostPath
11. Troubleshooting Commands
12. Interview Questions

---

# PART 1: KUBERNETES NETWORKING

## 1. What is Kubernetes Networking?

Kubernetes networking allows communication between:

- Pod to Pod
- Container to Container
- Pod to Service
- Service to Service
- External users to Applications

### Kubernetes Networking Architecture

```text
                 User / Browser
                       |
                       |
                 Kubernetes Service
                       |
                 ClusterIP:80
                       |
             ---------------------
             |                   |
          Pod-1                 Pod-2
             |                   |
       Container-1         Container-1
             |                   |
          Port 80              Port 80
```

### Important Concepts

| Component | Purpose |
|---|---|
| Pod | Runs application containers |
| Container Port | Port exposed by the application container |
| Service | Provides stable networking to Pods |
| ClusterIP | Internal communication inside cluster |
| NodePort | Exposes application through a node port |
| LoadBalancer | Exposes application through an external load balancer |
| Labels | Identify and organize Kubernetes resources |
| Selectors | Select Pods based on labels |

---

# 2. Multi-Container Pod

## What is a Multi-Container Pod?

A Pod can contain one or multiple containers.

All containers inside the same Pod:

- Share the same network namespace.
- Share the same Pod IP address.
- Can communicate using localhost.
- Can share storage through volumes.
- Are scheduled together on the same Kubernetes node.

### Real-Time Example

Consider an application with two containers:

- Container 1: Ubuntu – runs a background process.
- Container 2: Apache HTTP Server – serves web traffic.

Both containers run inside the same Pod.

### YAML File: multi-container-pod.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: testpod
  labels:
    app: multi-container-demo

spec:
  containers:
    - name: c00
      image: ubuntu
      command:
        - /bin/bash
        - -c
        - "while true; do echo Hello-Bhupinder; sleep 5; done"

    - name: c01
      image: httpd
      ports:
        - containerPort: 80
```

### Explanation

- `apiVersion: v1` – Kubernetes core API.
- `kind: Pod` – Creates a Pod.
- `metadata.name` – Pod name.
- `containers` – Defines containers inside the Pod.
- `image: ubuntu` – Uses Ubuntu image.
- `command` – Keeps the Ubuntu container running.
- `image: httpd` – Uses Apache HTTP Server.
- `containerPort: 80` – Documents the port used by Apache.

**Important:** `containerPort` does not publish the port externally. It documents the container's intended listening port.

### Create Pod

```bash
kubectl apply -f multi-container-pod.yaml
```

### Verify Pod

```bash
kubectl get pods
```

```bash
kubectl describe pod testpod
```

### Check Containers

```bash
kubectl get pod testpod -o jsonpath='{.spec.containers[*].name}'
```

### Check Logs of Ubuntu Container

```bash
kubectl logs testpod -c c00
```

### Check Logs of Apache Container

```bash
kubectl logs testpod -c c01
```

### Execute Commands Inside Containers

Ubuntu:

```bash
kubectl exec -it testpod -c c00 -- /bin/bash
```

Apache:

```bash
kubectl exec -it testpod -c c01 -- /bin/sh
```

### Test Container-to-Container Communication

From the Ubuntu container:

```bash
kubectl exec testpod -c c00 -- curl http://localhost
```

Expected result: Apache default web page HTML.

If curl is not installed in Ubuntu:

```bash
apt-get update
apt-get install -y curl
```

**Trainer Explanation:**

Both containers share the same Pod IP. Therefore, the Ubuntu container can access Apache using localhost:80.

---

# 3. Kubernetes Deployment

## What is a Deployment?

A Deployment manages ReplicaSets and Pods.

It provides:

- Application replicas.
- Self-healing.
- Rolling updates.
- Rollbacks.
- Scaling.
- Declarative application management.

### Architecture

```text
          Deployment
               |
               |
           ReplicaSet
               |
        ----------------
        |              |
      Pod-1          Pod-2
        |              |
    Container       Container
      HTTPD           HTTPD
```

### YAML File: deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: mydeployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: deployment

  template:
    metadata:
      labels:
        app: deployment

    spec:
      containers:
        - name: c00
          image: httpd
          ports:
            - containerPort: 80
```

### Explanation

**1. apiVersion**

```yaml
apiVersion: apps/v1
```

Deployments use the apps/v1 API.

**2. kind**

```yaml
kind: Deployment
```

Defines a Deployment object.

**3. replicas**

```yaml
replicas: 2
```

Kubernetes maintains two desired Pod replicas.

**4. selector**

```yaml
selector:
  matchLabels:
    app: deployment
```

The Deployment uses this selector to identify the Pods it manages.

**5. template**

```yaml
template:
```

Defines the Pod template that the Deployment uses to create Pods.

**6. labels**

```yaml
labels:
  app: deployment
```

The labels must match the Deployment selector.

### Create Deployment

```bash
kubectl apply -f deployment.yaml
```

### Verify Deployment

```bash
kubectl get deployments
```

```bash
kubectl get replicasets
```

```bash
kubectl get pods --show-labels
```

### Scale Deployment

```bash
kubectl scale deployment mydeployment --replicas=4
```

### Verify Scaling

```bash
kubectl get pods
```

### Update Container Image

```bash
kubectl set image deployment/mydeployment c00=httpd:2.4
```

### Check Rollout Status

```bash
kubectl rollout status deployment/mydeployment
```

### Check Rollout History

```bash
kubectl rollout history deployment/mydeployment
```

### Rollback

```bash
kubectl rollout undo deployment/mydeployment
```

---

# 4. Kubernetes Service – ClusterIP

## What is a Service?

A Service provides a stable IP address and DNS name to access a group of Pods.

### Why Do We Need Services?

Consider the following situation:

- A Deployment creates three Pods.
- Pods may be deleted and recreated.
- Their IP addresses can change.
- Applications need a stable endpoint to communicate.

A Service solves this problem.

### Service Architecture

```text
             Client Application
                     |
                     |
               demoservice
              ClusterIP:80
                     |
             Service Selector
                app: deployment
                     |
          -----------------------
          |          |          |
        Pod-1      Pod-2      Pod-3
        Port 80    Port 80    Port 80
```

## YAML File: service.yaml

```yaml
apiVersion: v1
kind: Service

metadata:
  name: demoservice

spec:
  type: ClusterIP

  selector:
    app: deployment

  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
```

### Explanation

**1. type**

```yaml
type: ClusterIP
```

Creates an internal Service accessible within the Kubernetes cluster.

**2. selector**

```yaml
selector:
  app: deployment
```

Selects Pods having the label `app: deployment`.

**3. port**

```yaml
port: 80
```

The port exposed by the Service.

**4. targetPort**

```yaml
targetPort: 80
```

The destination port on the selected Pods.

### Important Difference

| Field | Meaning |
|---|---|
| port | Service port |
| targetPort | Container/application destination port |
| nodePort | Port exposed on Kubernetes nodes |

### Create Service

```bash
kubectl apply -f service.yaml
```

### Verify Service

```bash
kubectl get svc
```

```bash
kubectl describe svc demoservice
```

### Check Service Endpoints

```bash
kubectl get endpoints demoservice
```

Modern alternative:

```bash
kubectl get endpointslices
```

### Test Service

Start a temporary curl container:

```bash
kubectl run curl-test --image=curlimages/curl:latest -it --rm -- sh
```

Inside the container:

```bash
curl http://demoservice
```

You should receive the Apache default page.

You can also access the Service using its DNS name:

```text
http://demoservice
```

From another namespace:

```text
http://demoservice.default.svc.cluster.local
```

---

# 5. Understanding Labels and Selectors

## What are Labels?

Labels are key-value pairs attached to Kubernetes objects.

Example:

```yaml
labels:
  app: deployment
  environment: production
  team: devops
```

## What are Selectors?

Selectors identify Kubernetes objects based on their labels.

Example:

```yaml
selector:
  app: deployment
```

The Service selects all Pods matching this label.

### Practical Commands

Add label to a Pod:

```bash
kubectl label pod testpod environment=dev
```

Add label to a Deployment:

```bash
kubectl label deployment mydeployment team=devops
```

Update an existing label:

```bash
kubectl label pod testpod environment=production --overwrite
```

Remove a label:

```bash
kubectl label pod testpod environment-
```

Display labels:

```bash
kubectl get pods --show-labels
```

Filter Pods using labels:

```bash
kubectl get pods -l app=deployment
```

Filter using multiple labels:

```bash
kubectl get pods -l app=deployment,environment=production
```

**Important:** Adding or removing labels on a Deployment's own metadata does not automatically change the labels on its Pods. Pod labels come from `spec.template.metadata.labels`.

---

# 6. Kubernetes Networking Hands-on Commands

### Get Pod IP Addresses

```bash
kubectl get pods -o wide
```

### Get Service Details

```bash
kubectl get svc
```

### Get All Networking Resources

```bash
kubectl get pods,svc,endpoints
```

### Get Pod Details

```bash
kubectl describe pod testpod
```

### Get Service YAML

```bash
kubectl get svc demoservice -o yaml
```

### Get Pod YAML

```bash
kubectl get pod testpod -o yaml
```

### Port Forwarding

```bash
kubectl port-forward svc/demoservice 8080:80
```

Open browser:

```text
http://localhost:8080
```

### Delete Resources

```bash
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
kubectl delete -f multi-container-pod.yaml
```

---

# PART 2: KUBERNETES VOLUMES

# 7. What is a Volume in Kubernetes?

A Volume provides storage to containers running inside a Pod.

### Why Do We Need Volumes?

Containers have their own writable filesystem.

If a container restarts, files stored only in its container filesystem may be lost.

Volumes provide storage that can be shared between containers or maintained beyond an individual container restart.

### Types of Kubernetes Volumes

| Volume Type | Purpose |
|---|---|
| emptyDir | Temporary storage shared by containers in a Pod |
| hostPath | Mounts a directory or file from the Kubernetes node |
| PersistentVolume | Represents provisioned storage |
| PersistentVolumeClaim | Requests storage |
| ConfigMap | Provides configuration files/data |
| Secret | Provides sensitive configuration data |

---

# 8. EmptyDir Volume

## What is EmptyDir?

`emptyDir` is a temporary volume created when a Pod is assigned to a node.

It can be shared between multiple containers inside the same Pod.

### Important Points

- Created when the Pod is assigned to a node.
- Shared by containers in the same Pod.
- Data survives individual container restarts.
- Data is deleted when the Pod is removed from the node.
- It is not permanent storage.

### Real-Time Example

Imagine two containers:

- Container 1 writes files into `/tmp/xchange`.
- Container 2 reads the same files from `/tmp/data`.

Both paths point to the same volume.

### Architecture

```text
                 Kubernetes Pod
                       |
             Shared emptyDir Volume
                       |
             ---------------------
             |                   |
          Container 1         Container 2
             |                   |
        /tmp/xchange          /tmp/data
             |                   |
             ---------+---------
                      |
                 Shared Data
```

### YAML File: emptydir-pod.yaml

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: myvolemptydir

spec:
  containers:

    - name: c1
      image: busybox
      command:
        - sh
        - -c
        - "while true; do sleep 3600; done"

      volumeMounts:
        - name: xchange
          mountPath: /tmp/xchange

    - name: c2
      image: busybox
      command:
        - sh
        - -c
        - "while true; do sleep 3600; done"

      volumeMounts:
        - name: xchange
          mountPath: /tmp/data

  volumes:
    - name: xchange
      emptyDir: {}
```

### Explanation

**1. volumeMounts**

Defines where the volume is mounted inside the container.

Container 1:

```yaml
mountPath: /tmp/xchange
```

Container 2:

```yaml
mountPath: /tmp/data
```

**2. volumes**

Defines the actual volume.

```yaml
volumes:
  - name: xchange
    emptyDir: {}
```

Both containers use the same volume name.

### Create Pod

```bash
kubectl apply -f emptydir-pod.yaml
```

### Verify Pod

```bash
kubectl get pods
```

### Write Data from Container 1

```bash
kubectl exec myvolemptydir -c c1 -- sh -c 'echo "Hello from Container 1" > /tmp/xchange/demo.txt'
```

### Read Data from Container 2

```bash
kubectl exec myvolemptydir -c c2 -- cat /tmp/data/demo.txt
```

Expected Output:

```text
Hello from Container 1
```

### Write Data from Container 2

```bash
kubectl exec myvolemptydir -c c2 -- sh -c 'echo "Hello from Container 2" > /tmp/data/demo2.txt'
```

### Read Data from Container 1

```bash
kubectl exec myvolememptydir -c c1 -- cat /tmp/xchange/demo2.txt
```

Correct command:

```bash
kubectl exec myvolememptydir -c c1 -- cat /tmp/xchange/demo2.txt
```

Expected Output:

```text
Hello from Container 2
```

### Demonstrate Container Restart

Delete one container's process by restarting the Pod's container through a controlled failure experiment, or create a separate restart demonstration.

The important concept: an `emptyDir` volume survives a container restart while its Pod remains on the node.

### Demonstrate Pod Deletion

```bash
kubectl delete pod myvolememptydir
```

Recreate:

```bash
kubectl apply -f emptydir-pod.yaml
```

Check the file:

```bash
kubectl exec myvolememptydir -c c2 -- ls /tmp/data
```

The previous data is gone because a new Pod receives a new emptyDir volume.

---

# 9. HostPath Volume

## What is HostPath?

`hostPath` allows a Pod to access a directory or file from the Kubernetes worker node.

### Real-Time Example

Suppose a Kubernetes worker node has this directory:

```text
/tmp/data
```

A Pod mounts this directory inside its container:

```text
/tmp/hostpath
```

Any data written inside `/tmp/hostpath` is stored in the node's `/tmp/data` directory.

### Architecture

```text
             Kubernetes Worker Node
                       |
                  /tmp/data
                       |
                 HostPath Volume
                       |
                  Kubernetes Pod
                       |
                    Container
                       |
                 /tmp/hostpath
```

### YAML File: hostpath-pod.yaml

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: myvolhostpath

spec:
  containers:
    - name: testc
      image: busybox

      command:
        - sh
        - -c
        - "while true; do sleep 3600; done"

      volumeMounts:
        - name: testvolume
          mountPath: /tmp/hostpath

  volumes:
    - name: testvolume
      hostPath:
        path: /tmp/data
        type: DirectoryOrCreate
```

### Explanation

**1. hostPath**

```yaml
hostPath:
```

Connects the Pod to storage available on the Kubernetes node.

**2. path**

```yaml
path: /tmp/data
```

Specifies the directory on the node.

**3. type**

```yaml
type: DirectoryOrCreate
```

Creates the directory on the node if it does not already exist.

Other hostPath types:

| Type | Meaning |
|---|---|
| Directory | Directory must already exist |
| DirectoryOrCreate | Creates directory if missing |
| File | File must already exist |
| FileOrCreate | Creates file if missing |
| Socket | UNIX socket must exist |
| CharDevice | Character device must exist |
| BlockDevice | Block device must exist |
| Empty | No type checking |

### Create Pod

```bash
kubectl apply -f hostpath-pod.yaml
```

### Verify Pod

```bash
kubectl get pods -o wide
```

### Write Data Inside Container

```bash
kubectl exec myvolhostpath -- sh -c 'echo "Hello from Kubernetes HostPath" > /tmp/hostpath/demo.txt'
```

### Read Data Inside Container

```bash
kubectl exec myvolhostpath -- cat /tmp/hostpath/demo.txt
```

### Verify Data on Worker Node

First identify the node:

```bash
kubectl get pod myvolhostpath -o wide
```

If using Minikube:

```bash
minikube ssh
```

Inside Minikube:

```bash
sudo ls -l /tmp/data
```

```bash
sudo cat /tmp/data/demo.txt
```

Expected Output:

```text
Hello from Kubernetes HostPath
```

Exit:

```bash
exit
```

**Important:** If using Docker Desktop Kubernetes or another cluster, access the actual worker node filesystem using the environment-specific method. Do not assume the host operating system's `/tmp/data` is the same as the Kubernetes node's `/tmp/data`.

### HostPath Data Persistence

Delete the Pod:

```bash
kubectl delete pod myvolhostpath
```

Create it again:

```bash
kubectl apply -f hostpath-pod.yaml
```

Check the file:

```bash
kubectl exec myvolhostpath -- cat /tmp/hostpath/demo.txt
```

The data normally remains because it is stored on the node, not in the deleted Pod's container filesystem.

**Important:** HostPath is node-specific. If the Pod is scheduled on a different node, it may see a different directory. HostPath is generally not recommended for ordinary production application storage.

---

# 10. Difference Between EmptyDir and HostPath

| Feature | EmptyDir | HostPath |
|---|---|---|
| Storage location | Pod-associated storage on node | Specific node filesystem path |
| Shared between containers | Yes | Yes, when mounted |
| Survives container restart | Yes | Yes |
| Survives Pod deletion | No | Usually yes |
| Node-specific | Yes | Yes |
| Production use | Temporary data/cache | Special cases only |
| Example | Shared temporary files | Node log or system directory |

### Interview Explanation

**Question: What is the difference between EmptyDir and HostPath?**

Answer:

EmptyDir is a temporary volume created when a Pod is assigned to a node. It is useful for sharing files between containers in the same Pod. The data is deleted when the Pod is removed.

HostPath mounts an existing directory or file from the Kubernetes worker node into a container. Data can remain after Pod deletion, but it depends on the same node and its filesystem.

---

# 11. Troubleshooting Commands

### Check All Pods

```bash
kubectl get pods -o wide
```

### Check Pod Events

```bash
kubectl describe pod myvolemptydir
```

### Check Container Logs

```bash
kubectl logs myvolememptydir -c c1
```

### Execute Into Container

```bash
kubectl exec -it myvolememptydir -c c1 -- sh
```

### Check Mounted Volumes

```bash
kubectl describe pod myvolememptydir
```

### Get Volume Configuration

```bash
kubectl get pod myvolememptydir -o yaml
```

### Check Node Details

```bash
kubectl get nodes -o wide
```

### Check Pod Events

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

---

# 12. Interview Questions

**Q1. What is a Pod?**

A Pod is the smallest deployable unit in Kubernetes. It can contain one or multiple containers.

**Q2. Can multiple containers run inside one Pod?**

Yes. Multiple containers can run inside one Pod and share the same network namespace and Pod IP.

**Q3. How do containers communicate inside the same Pod?**

They communicate using localhost and different application ports.

**Q4. What is a Deployment?**

A Deployment manages ReplicaSets and provides declarative updates, scaling, and rollback capabilities for Pods.

**Q5. What is a Kubernetes Service?**

A Service provides a stable network endpoint to access a group of Pods.

**Q6. What is ClusterIP?**

ClusterIP is the default Service type. It exposes an application internally within the cluster.

**Q7. What is the difference between port and targetPort?**

Port is the Service port, whereas targetPort is the port on which the application listens inside the selected Pod.

**Q8. What are labels and selectors?**

Labels are key-value pairs attached to Kubernetes resources. Selectors identify resources based on those labels.

**Q9. What is EmptyDir?**

EmptyDir is temporary storage shared between containers in a Pod.

**Q10. What happens to EmptyDir when a Pod is deleted?**

Its data is permanently deleted with that Pod.

**Q11. What is HostPath?**

HostPath mounts a directory or file from the Kubernetes worker node into a Pod.

**Q12. Does HostPath survive Pod deletion?**

Normally yes, because its data is stored on the node. However, the Pod must access the same node and path.

**Q13. Is HostPath recommended for production?**

Generally no. It introduces node dependency and storage management challenges. PersistentVolumes and PersistentVolumeClaims are preferred for application storage.

**Q14. What is the difference between a Pod and a Deployment?**

A Pod runs containers. A Deployment manages Pods through ReplicaSets and provides scaling, self-healing, and rollout capabilities.

**Q15. What is the difference between ClusterIP, NodePort, and LoadBalancer?**

- ClusterIP: Internal cluster access.
- NodePort: Exposes the Service through a port on each node.
- LoadBalancer: Provisions or integrates with an external load balancer when supported.

---

# 13. Lab Cleanup

Delete networking resources:

```bash
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
kubectl delete -f multi-container-pod.yaml
```

Delete volume resources:

```bash
kubectl delete -f emptydir-pod.yaml
kubectl delete -f hostpath-pod.yaml
```

Verify:

```bash
kubectl get pods
kubectl get svc
```

---

# Final Trainer Summary

By completing these labs, students should understand:

1. How multiple containers work inside one Pod.
2. How containers communicate using localhost.
3. How Deployments manage application Pods.
4. How Services provide stable network access.
5. How labels and selectors connect Services to Pods.
6. How ClusterIP works.
7. How EmptyDir shares temporary storage.
8. How HostPath mounts node storage.
9. How to troubleshoot networking and volume issues.
10. How to explain Kubernetes networking and storage in interviews.

**Recommended next practical topics:**

- NodePort Service
- LoadBalancer Service
- Headless Service
- Kubernetes DNS
- PersistentVolume (PV)
- PersistentVolumeClaim (PVC)
- StorageClass
- Dynamic Volume Provisioning
- StatefulSet with Persistent Storage

**End of Kubernetes Networking and Volumes Training Notes.**
=============================================================
# Kubernetes Persistent Storage – Complete Practical Training

## PV | PVC | StorageClass | Static Provisioning | Dynamic Provisioning

**Level:** Intermediate to Advanced  
**Environment:** Ubuntu WSL + Minikube  
**Target Audience:** DevOps Engineers / Trainers / Kubernetes Interview Preparation

---

# TABLE OF CONTENTS

1. Kubernetes Storage Introduction
2. PersistentVolume (PV)
3. PersistentVolumeClaim (PVC)
4. StorageClass
5. Static Provisioning
6. Mount PVC Inside Pod
7. Data Persistence Demonstration
8. Intentional Failure – PVC Pending
9. Reclaim Policies
10. Dynamic Provisioning
11. Dynamic Provisioning Failure
12. Storage Troubleshooting Scenarios
13. Important Kubernetes Storage Commands
14. AWS EBS CSI StorageClass
15. Interview Questions
16. Final Lab Cleanup

---

# 1. KUBERNETES STORAGE INTRODUCTION

## Why Do We Need Persistent Storage?

Containers have their own writable filesystem.

If a container is restarted or deleted, data stored only in its writable filesystem may be lost.

Consider a real-time application:

- MySQL stores database records.
- Jenkins stores jobs and configurations.
- Prometheus stores monitoring metrics.
- Grafana stores dashboards.

If a Pod is deleted, these applications must not lose important data.

Kubernetes provides Persistent Storage to solve this problem.

## Three Important Components

| Component | Full Form | Purpose |
|---|---|---|
| PV | PersistentVolume | Represents storage available in the cluster |
| PVC | PersistentVolumeClaim | Requests storage |
| SC | StorageClass | Defines storage provisioning |

## Kubernetes Storage Architecture

```text
              Developer
                  |
                  |
                 PVC
           Storage Request
                  |
                  |
             StorageClass
                  |
                  |
          Storage Provisioner
                  |
                  |
            PersistentVolume
                  |
                  |
             Actual Storage
                  |
                  |
                  Pod
                  |
                  |
               Container
                  |
                 /data
```

---

# 2. PERSISTENTVOLUME (PV)

## What is PersistentVolume?

A PersistentVolume is a storage resource available in a Kubernetes cluster.

It is independent of an individual Pod's lifecycle.

Example:

```text
PV Name       : devops-static-pv
Storage       : 2Gi
Access Mode   : ReadWriteOnce
Reclaim Policy: Retain
```

## Important PV Fields

| Field | Explanation |
|---|---|
| capacity | Storage capacity |
| accessModes | Defines supported access mode |
| storageClassName | Identifies the StorageClass |
| persistentVolumeReclaimPolicy | Defines what happens after PVC deletion |
| hostPath | Uses a directory from the Kubernetes node |

---

# 3. PERSISTENTVOLUMECLAIM (PVC)

## What is PVC?

PersistentVolumeClaim is a request for storage made by a developer or application.

Example:

```text
Developer Request:

Storage: 1Gi
Access Mode: ReadWriteOnce
StorageClass: manual-static
```

Kubernetes searches for a matching PV.

If a suitable PV is available, Kubernetes binds the PVC to that PV.

## PV vs PVC

| PV | PVC |
|---|---|
| Represents storage | Requests storage |
| Created by administrator or provisioner | Created by developer/application |
| Provides capacity | Requests capacity |
| Storage resource | Storage claim |

---

# 4. STORAGECLASS

## What is StorageClass?

StorageClass provides a mechanism for dynamically provisioning storage.

Without dynamic provisioning:

1. Administrator creates PV manually.
2. Developer creates PVC.
3. Kubernetes binds PVC to PV.

With dynamic provisioning:

1. Administrator configures StorageClass.
2. Developer creates PVC.
3. Storage provisioner automatically creates storage.
4. Kubernetes creates a PV.
5. PVC becomes Bound.

## Static vs Dynamic Provisioning

| Static Provisioning | Dynamic Provisioning |
|---|---|
| PV created manually | PV created automatically |
| Administrator prepares storage | Provisioner creates storage |
| PVC binds to an existing PV | PVC triggers provisioning |
| Manual PV management | Automated provisioning |

---

# 5. HANDS-ON LAB ENVIRONMENT

Check your Minikube cluster.

```bash
kubectl get nodes
kubectl get storageclass
kubectl get pv
kubectl get pvc -A
```

Create a separate working directory.

```bash
mkdir -p ~/kubernetes-storage-labs
cd ~/kubernetes-storage-labs
```

IMPORTANT:

Do not modify your existing `demo-pv`, `demo-pvc`, or existing EKS workloads during this lab.

---

# LAB 1: STATIC PROVISIONING

## Step 1: Create PersistentVolume

Create a YAML file.

```bash
vi static-pv.yaml
```

### static-pv.yaml

```yaml
apiVersion: v1
kind: PersistentVolume

metadata:
  name: devops-static-pv

spec:
  capacity:
    storage: 2Gi

  volumeMode: Filesystem

  accessModes:
    - ReadWriteOnce

  persistentVolumeReclaimPolicy: Retain

  storageClassName: manual-static

  hostPath:
    path: /mnt/data/devops-static
    type: DirectoryOrCreate
```

### Explanation

**capacity**

```yaml
capacity:
  storage: 2Gi
```

Provides 2 GiB storage capacity.

**accessModes**

```yaml
accessModes:
  - ReadWriteOnce
```

Allows read-write mounting from one node at a time.

**persistentVolumeReclaimPolicy**

```yaml
persistentVolumeReclaimPolicy: Retain
```

Preserves the underlying storage when the PVC is deleted.

**storageClassName**

```yaml
storageClassName: manual-static
```

Identifies the StorageClass associated with this manually created PV.

**hostPath**

```yaml
hostPath:
  path: /mnt/data/devops-static
  type: DirectoryOrCreate
```

Uses a directory on the Kubernetes node.

### Create PV

```bash
kubectl apply -f static-pv.yaml
```

### Verify PV

```bash
kubectl get pv
```

Expected:

```text
NAME              CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS
devops-static-pv  2Gi        RWO            Retain           Available
```

The PV is now available.

---

## Step 2: Create PersistentVolumeClaim

Create:

```bash
vi static-pvc.yaml
```

### static-pvc.yaml

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: devops-static-pvc

spec:
  accessModes:
    - ReadWriteOnce

  storageClassName: manual-static

  resources:
    requests:
      storage: 1Gi
```

### Explanation

The developer requests 1 GiB of storage.

The PV provides 2 GiB.

Both use the same StorageClass.

Therefore, Kubernetes can bind them.

### Create PVC

```bash
kubectl apply -f static-pvc.yaml
```

### Verify PVC

```bash
kubectl get pvc
```

### Verify PV

```bash
kubectl get pv
```

Expected:

```text
NAME               CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM
devops-static-pv   2Gi        RWO            Retain           Bound    default/devops-static-pvc
```

PVC:

```text
NAME               STATUS   VOLUME
devops-static-pvc  Bound    devops-static-pv
```

### What Happened?

```text
        PersistentVolume
        devops-static-pv
             2Gi
               |
               |
        Kubernetes Binding
               |
               |
      PersistentVolumeClaim
        devops-static-pvc
              1Gi
               |
               |
             Bound
```

---

# LAB 2: MOUNT PVC INSIDE A POD

## Step 1: Create Application Pod

```bash
vi storage-pod.yaml
```

### storage-pod.yaml

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: storage-demo-pod

spec:
  containers:
    - name: application
      image: busybox

      command:
        - sh
        - -c
        - "while true; do sleep 3600; done"

      volumeMounts:
        - name: application-storage
          mountPath: /data

  volumes:
    - name: application-storage
      persistentVolumeClaim:
        claimName: devops-static-pvc
```

### Explanation

`volumeMounts` defines where the volume is mounted inside the container.

```yaml
mountPath: /data
```

The application accesses storage through `/data`.

`persistentVolumeClaim` connects the Pod to the PVC.

### Create Pod

```bash
kubectl apply -f storage-pod.yaml
```

Verify:

```bash
kubectl get pods
kubectl describe pod storage-demo-pod
kubectl get pvc
```

---

# LAB 3: DATA PERSISTENCE DEMONSTRATION

This is the most important demonstration.

## Step 1: Write Data

```bash
kubectl exec storage-demo-pod -- sh -c 'echo "Hello Kubernetes Persistent Storage" > /data/demo.txt'
```

Read:

```bash
kubectl exec storage-demo-pod -- cat /data/demo.txt
```

Expected:

```text
Hello Kubernetes Persistent Storage
```

Create another file:

```bash
kubectl exec storage-demo-pod -- sh -c 'echo "DevOps Production Application Data" > /data/application.log'
```

Verify:

```bash
kubectl exec storage-demo-pod -- ls -l /data
```

## Step 2: Delete Pod

```bash
kubectl delete pod storage-demo-pod
```

Check:

```bash
kubectl get pods
kubectl get pvc
kubectl get pv
```

The Pod is deleted, but the PV and PVC remain.

## Step 3: Recreate Pod

```bash
kubectl apply -f storage-pod.yaml
```

Wait:

```bash
kubectl wait --for=condition=Ready pod/storage-demo-pod --timeout=120s
```

Read the old data:

```bash
kubectl exec storage-demo-pod -- cat /data/demo.txt
```

Expected:

```text
Hello Kubernetes Persistent Storage
```

Read the second file:

```bash
kubectl exec storage-demo-pod -- cat /data/application.log
```

Expected:

```text
DevOps Production Application Data
```

### Trainer Explanation

The Pod was deleted and recreated.

But the data remained.

Why?

Because the data is stored in the PersistentVolume, not in the container's writable filesystem.

---

# LAB 4: INTENTIONAL FAILURE – PVC PENDING

## Real-Time Scenario

A developer requests a StorageClass that does not exist.

Available PV:

```text
StorageClass: manual-static
```

Developer requests:

```text
StorageClass: wrong-storage
```

Kubernetes cannot find a matching PV or provisioner.

Therefore, the PVC remains Pending.

## Step 1: Create Wrong PVC

```bash
vi wrong-pvc.yaml
```

### wrong-pvc.yaml

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: wrong-storage-pvc

spec:
  accessModes:
    - ReadWriteOnce

  storageClassName: wrong-storage

  resources:
    requests:
      storage: 1Gi
```

Apply:

```bash
kubectl apply -f wrong-pvc.yaml
```

## Step 2: Verify PVC

```bash
kubectl get pvc
```

Expected:

```text
NAME               STATUS
wrong-storage-pvc  Pending
```

## Step 3: Troubleshoot

```bash
kubectl describe pvc wrong-storage-pvc
```

Check the Events section.

Possible message:

```text
Warning ProvisioningFailed

storageclass.storage.k8s.io "wrong-storage" not found
```

Exact message depends on the cluster and provisioner.

## Step 4: Root Cause Analysis

Problem:

PVC remains Pending.

Root Cause:

The requested StorageClass does not exist and no matching static PV is available.

Solution:

Use the correct StorageClass.

## Step 5: Fix

Delete incorrect PVC:

```bash
kubectl delete pvc wrong-storage-pvc
```

Create:

```bash
vi fixed-pvc.yaml
```

### fixed-pvc.yaml

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: fixed-storage-pvc

spec:
  accessModes:
    - ReadWriteOnce

  storageClassName: manual-static

  resources:
    requests:
      storage: 1Gi
```

Apply:

```bash
kubectl apply -f fixed-pvc.yaml
```

Verify:

```bash
kubectl get pvc
kubectl get pv
```

Expected:

```text
fixed-storage-pvc   Bound
```

---

# LAB 5: RECLAIM POLICY

## What is Reclaim Policy?

Reclaim policy determines what happens after a PVC is deleted.

### 1. Retain

```yaml
persistentVolumeReclaimPolicy: Retain
```

- PV is retained.
- Underlying storage is preserved.
- PV usually becomes Released.
- Administrator must inspect and clean or recover the volume before reuse.

### 2. Delete

```yaml
persistentVolumeReclaimPolicy: Delete
```

- PV is deleted.
- Underlying storage is deleted if supported by the provisioner.

### 3. Recycle

Historically, this cleaned the contents of the volume and made it available again.

Recycle is deprecated and should not be used in modern Kubernetes configurations.

## Retain Practical Demonstration

Check PV:

```bash
kubectl get pv
```

Delete PVC:

```bash
kubectl delete pvc devops-static-pvc
```

Check PV:

```bash
kubectl get pv
```

Expected:

```text
devops-static-pv   Released
```

Why Released?

Because the PVC was deleted, but the PV reclaim policy is Retain.

The PV is not automatically available for another claim.

The administrator must inspect the data and prepare the volume for reuse.

---

# LAB 6: STORAGECLASS

## Step 1: Check Existing StorageClass

```bash
kubectl get storageclass
```

Your Minikube cluster already has a standard StorageClass.

Inspect:

```bash
kubectl describe storageclass standard
```

Get YAML:

```bash
kubectl get storageclass standard -o yaml
```

Example:

```text
NAME                 PROVISIONER
standard (default)   k8s.io/minikube-hostpath
```

The exact provisioner depends on your Minikube configuration.

IMPORTANT:

Minikube's hostPath provisioner is useful for learning dynamic provisioning. It is not equivalent to production cloud storage.

---

# LAB 7: DYNAMIC PROVISIONING

## What is Dynamic Provisioning?

Dynamic provisioning automatically creates storage when a PVC requests storage through a StorageClass.

### Architecture

```text
          Developer
              |
              |
             PVC
             1Gi
              |
              |
        StorageClass
           standard
              |
              |
          Provisioner
              |
              |
        Actual Storage
              |
              |
          Automatic PV
              |
              |
           PVC Bound
```

## Step 1: Create Dynamic PVC

```bash
vi dynamic-pvc.yaml
```

### dynamic-pvc.yaml

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: dynamic-storage-pvc

spec:
  accessModes:
    - ReadWriteOnce

  storageClassName: standard

  resources:
    requests:
      storage: 1Gi
```

Explanation:

The developer requests 1Gi storage using the existing standard StorageClass.

## Step 2: Apply PVC

```bash
kubectl apply -f dynamic-pvc.yaml
```

Verify:

```bash
kubectl get pvc
```

```bash
kubectl get pv
```

Expected:

```text
PVC:
dynamic-storage-pvc   Bound

PV:
pvc-xxxxxxxx-xxxx-xxxx   1Gi   RWO   Delete   Bound
```

The PV name is automatically generated.

### What Happened Internally?

1. Developer created PVC.
2. Kubernetes identified the StorageClass.
3. StorageClass identified the provisioner.
4. Provisioner created storage.
5. Kubernetes created PV.
6. PVC became Bound.

This is Dynamic Provisioning.

---

# LAB 8: MOUNT DYNAMIC STORAGE INSIDE POD

Create:

```bash
vi dynamic-storage-pod.yaml
```

### dynamic-storage-pod.yaml

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: dynamic-storage-pod

spec:
  containers:
    - name: application
      image: busybox

      command:
        - sh
        - -c
        - "while true; do sleep 3600; done"

      volumeMounts:
        - name: application-data
          mountPath: /app/data

  volumes:
    - name: application-data
      persistentVolumeClaim:
        claimName: dynamic-storage-pvc
```

Apply:

```bash
kubectl apply -f dynamic-storage-pod.yaml
```

Verify:

```bash
kubectl get pods
```

Write data:

```bash
kubectl exec dynamic-storage-pod -- sh -c 'echo "Dynamic Provisioning Successful" > /app/data/test.txt'
```

Read:

```bash
kubectl exec dynamic-storage-pod -- cat /app/data/test.txt
```

Expected:

```text
Dynamic Provisioning Successful
```

Delete Pod:

```bash
kubectl delete pod dynamic-storage-pod
```

Recreate:

```bash
kubectl apply -f dynamic-storage-pod.yaml
```

Read data:

```bash
kubectl exec dynamic-storage-pod -- cat /app/data/test.txt
```

Expected:

```text
Dynamic Provisioning Successful
```

Data remains because the Pod uses persistent storage.

---

# LAB 9: DYNAMIC PROVISIONING FAILURE

## Scenario

Developer creates a PVC with an incorrect StorageClass.

Create:

```bash
vi dynamic-wrong-pvc.yaml
```

### dynamic-wrong-pvc.yaml

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: dynamic-wrong-pvc

spec:
  accessModes:
    - ReadWriteOnce

  storageClassName: wrong-standard

  resources:
    requests:
      storage: 1Gi
```

Apply:

```bash
kubectl apply -f dynamic-wrong-pvc.yaml
```

Verify:

```bash
kubectl get pvc
```

Expected:

```text
dynamic-wrong-pvc   Pending
```

## Troubleshooting

```bash
kubectl describe pvc dynamic-wrong-pvc
```

Check StorageClasses:

```bash
kubectl get sc
```

Check events:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Root Cause

The requested StorageClass does not exist.

### Fix

Delete:

```bash
kubectl delete pvc dynamic-wrong-pvc
```

Create:

```bash
vi dynamic-fixed-pvc.yaml
```

### dynamic-fixed-pvc.yaml

```yaml
apiVersion: v1
kind: PersistentVolumeClaim

metadata:
  name: dynamic-fixed-pvc

spec:
  accessModes:
    - ReadWriteOnce

  storageClassName: standard

  resources:
    requests:
      storage: 1Gi
```

Apply:

```bash
kubectl apply -f dynamic-fixed-pvc.yaml
```

Verify:

```bash
kubectl get pvc
kubectl get pv
```

Expected:

```text
dynamic-fixed-pvc   Bound
```

---

# LAB 10: ADDITIONAL STORAGE TROUBLESHOOTING

## Scenario 1: PVC Pending Due to Insufficient Capacity

PV capacity:

```text
2Gi
```

PVC request:

```text
10Gi
```

The 2Gi PV cannot satisfy the 10Gi request.

Troubleshoot:

```bash
kubectl describe pvc <pvc-name>
```

Fix:

Create a sufficiently large PV or request a smaller storage size.

## Scenario 2: Access Mode Mismatch

PV:

```yaml
accessModes:
  - ReadWriteOnce
```

PVC:

```yaml
accessModes:
  - ReadWriteMany
```

The PV cannot satisfy the PVC request.

Fix:

Use a compatible PV or storage backend.

## Scenario 3: PVC Bound But Pod Pending

Check:

```bash
kubectl describe pod <pod-name>
```

Possible reasons:

- Volume attachment problems.
- Node scheduling constraints.
- Storage topology mismatch.
- Volume mount errors.
- Permission issues.

Check events:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

For CSI-backed volumes, check CSI controller and node plugin logs.

## Scenario 4: Read-Only Filesystem

Check:

```yaml
volumeMounts:
  - name: storage
    mountPath: /data
    readOnly: true
```

The mount is read-only.

Remove `readOnly: true` if write access is required and supported.

---

# 11. IMPORTANT KUBERNETES STORAGE COMMANDS

## PV Commands

```bash
kubectl get pv
kubectl describe pv <pv-name>
kubectl get pv <pv-name> -o yaml
```

## PVC Commands

```bash
kubectl get pvc
kubectl get pvc -A
kubectl describe pvc <pvc-name>
kubectl get pvc <pvc-name> -o yaml
```

## StorageClass Commands

```bash
kubectl get sc
kubectl describe sc <storageclass-name>
kubectl get sc <storageclass-name> -o yaml
```

## Pod Volume Commands

```bash
kubectl get pods -o wide
kubectl describe pod <pod-name>
kubectl get pod <pod-name> -o yaml
```

## Event Commands

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

---

# 12. IMPORTANT PRODUCTION CONCEPTS

## Access Modes

| Access Mode | Meaning |
|---|---|
| ReadWriteOnce | Read-write mounting from one node at a time |
| ReadOnlyMany | Read-only mounting from multiple nodes |
| ReadWriteMany | Read-write mounting from multiple nodes |
| ReadWriteOncePod | Read-write mounting by one Pod |

Important:

Access mode support depends on the storage backend and volume driver.

ReadWriteOnce does not necessarily mean only one Pod can use the volume. Multiple Pods on the same node can potentially mount it.

## Volume Expansion

Some StorageClasses support volume expansion.

Check:

```bash
kubectl get sc standard -o yaml
```

Look for:

```yaml
allowVolumeExpansion: true
```

If supported, increase PVC storage:

```bash
kubectl patch pvc dynamic-storage-pvc -p '{"spec":{"resources":{"requests":{"storage":"2Gi"}}}}'
```

Verify:

```bash
kubectl get pvc
```

Important:

- StorageClass must support expansion.
- Storage driver must support expansion.
- Filesystem expansion may need additional steps.
- Shrinking PVC capacity is generally not supported.

## Default StorageClass

Check:

```bash
kubectl get sc
```

The default StorageClass is marked:

```text
(default)
```

If a PVC omits `storageClassName`, Kubernetes can use the default StorageClass.

Important distinction:

```yaml
storageClassName: ""
```

Explicitly requests no StorageClass. It is not the same as omitting the field.

## Stateful Applications

Persistent storage is important for:

- MySQL
- PostgreSQL
- MongoDB
- Jenkins
- Prometheus
- Grafana

For example, Jenkins requires persistent storage for:

- Jobs
- Plugins
- Credentials
- Configuration
- Build history

---

# 13. AWS EKS – EBS CSI STORAGECLASS

In AWS EKS, AWS EBS CSI is commonly used for persistent block storage.

### Architecture

```text
              Developer
                  |
                  |
                 PVC
                 20Gi
                  |
                  |
             StorageClass
                 gp3
                  |
                  |
             AWS EBS CSI
                Driver
                  |
                  |
                AWS EBS
                 Volume
                  |
                  |
            PersistentVolume
                  |
                  |
                 Pod
```

### Example AWS EBS StorageClass

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass

metadata:
  name: ebs-gp3

provisioner: ebs.csi.aws.com

volumeBindingMode: WaitForFirstConsumer

allowVolumeExpansion: true

parameters:
  type: gp3
  encrypted: "true"

reclaimPolicy: Delete
```

### Explanation

`provisioner` identifies the EBS CSI driver.

`type: gp3` requests AWS gp3 block storage.

`encrypted: "true"` requests encrypted storage.

`WaitForFirstConsumer` delays provisioning until a consuming Pod is scheduled, helping select compatible topology.

### Important Production Requirements

1. Install AWS EBS CSI driver.
2. Configure IAM permissions.
3. Verify CSI controller and node components.
4. Ensure EKS nodes and EBS volume have compatible Availability Zones.
5. Create a PVC referencing the ebs-gp3 StorageClass.

IMPORTANT:

This is an AWS EKS configuration, not a Minikube configuration.

EBS is block storage generally attached to one EC2 node at a time.

For shared multi-node read-write file storage, consider Amazon EFS with its CSI driver.

---

# 14. INTERVIEW QUESTIONS AND ANSWERS

**Q1. What is PersistentVolume?**

PV is a Kubernetes storage resource that represents storage available to applications.

**Q2. What is PersistentVolumeClaim?**

PVC is a request for storage made by a developer or application.

**Q3. What is StorageClass?**

StorageClass defines storage provisioning behavior and connects PVC requests to a storage provisioner.

**Q4. Difference between PV and PVC?**

PV represents available storage. PVC requests storage.

**Q5. What is static provisioning?**

An administrator manually creates PVs before developers request storage.

**Q6. What is dynamic provisioning?**

A provisioner automatically creates storage based on PVC requests through a StorageClass.

**Q7. What happens if we delete a Pod?**

The Pod is deleted, but data remains in its persistent volume as long as the underlying storage is retained.

**Q8. What happens if we delete a PVC?**

The result depends on the PV reclaim policy.

**Q9. Difference between Retain and Delete?**

Retain preserves underlying storage for manual recovery or cleanup. Delete removes the PV and, when supported, its underlying storage.

**Q10. Why does PVC remain Pending?**

Possible reasons:

- Wrong StorageClass.
- Insufficient PV capacity.
- Access mode mismatch.
- No matching PV.
- Provisioner failure.
- Storage backend problems.

**Q11. Can multiple Pods use the same PVC?**

Yes, depending on access modes, storage backend, topology and volume driver capabilities.

**Q12. What is ReadWriteOnce?**

Allows read-write mounting from one node at a time. It does not strictly mean one Pod.

**Q13. What is ReadWriteMany?**

Allows read-write mounting from multiple nodes when supported by the storage backend.

**Q14. What is volumeBindingMode?**

Controls when PV binding and dynamic provisioning happen.

Common values:

- Immediate
- WaitForFirstConsumer

**Q15. Why use WaitForFirstConsumer?**

It delays provisioning or binding until the consuming Pod is scheduled. This helps select storage compatible with the Pod's topology requirements.

**Q16. How do you troubleshoot PVC Pending?**

I check kubectl describe pvc, StorageClass configuration, PV capacity, access modes, events and provisioner logs.

**Q17. How do you increase PVC storage?**

If supported by the StorageClass and storage driver, update the PVC storage request to a larger capacity.

**Q18. Which storage solution is used in AWS EKS?**

AWS EBS with the EBS CSI driver is commonly used for block storage. Amazon EFS can provide shared file storage.

**Q19. Difference between EmptyDir and PersistentVolume?**

EmptyDir is temporary Pod-associated storage. PersistentVolume provides storage that can survive Pod deletion and recreation.

---

# 15. FINAL LAB CLEANUP

Delete Pods:

```bash
kubectl delete -f storage-pod.yaml
kubectl delete -f dynamic-storage-pod.yaml
```

Delete PVCs:

```bash
kubectl delete -f fixed-pvc.yaml
kubectl delete -f dynamic-fixed-pvc.yaml
kubectl delete -f dynamic-pvc.yaml
```

Delete static PV:

```bash
kubectl delete -f static-pv.yaml
```

Verify:

```bash
kubectl get pods
kubectl get pvc
kubectl get pv
```

IMPORTANT:

- The static PV uses Retain. Its underlying data may remain on the Minikube node.
- Dynamic storage may be deleted according to its reclaim policy.
- Do not delete existing demo-pv or demo-pvc.
- Do not delete existing StorageClasses.
- Inspect Released PVs and retained data before cleaning up.

---

# 16. FINAL TRAINER SUMMARY

After completing this training, students should understand:

1. PersistentVolume.
2. PersistentVolumeClaim.
3. StorageClass.
4. Static Provisioning.
5. Dynamic Provisioning.
6. PVC and PV binding.
7. Mounting PVC inside Pods.
8. Data persistence after Pod deletion.
9. Reclaim policies.
10. PVC Pending troubleshooting.
11. Storage provisioner troubleshooting.
12. AWS EBS CSI fundamentals.

## NEXT ADVANCED PRACTICAL TOPICS

1. StatefulSet with PersistentVolumeClaim.
2. MySQL Deployment with Persistent Storage.
3. PostgreSQL StatefulSet with PVC.
4. EBS CSI Driver on AWS EKS.
5. EFS CSI Driver on AWS EKS.
6. Volume Expansion.
7. Volume Snapshot and Restore.
8. Backup and Disaster Recovery.

**END OF KUBERNETES PERSISTENT STORAGE TRAINING NOTES.**
=================================
# Kubernetes Persistent Volumes (PV), Persistent Volume Claims (PVC), EBS and Liveness Probes

## 1. Persistent Volume (PV)

### What is a Persistent Volume?

A Persistent Volume (PV) is a storage resource in a Kubernetes cluster.

It provides storage to applications running inside Pods.

Normally, when a Pod is deleted, the data stored inside its container filesystem may be lost.

To avoid this problem, Kubernetes provides persistent storage using PV and PVC.

### Real-time example

Imagine an e-commerce application.

- A database Pod stores customer information.
- The Pod crashes or gets deleted.
- Kubernetes creates a new Pod.
- The application must still access the old customer data.

If the data is stored only inside the container, it may be lost.

If the data is stored on a Persistent Volume, the replacement Pod can access the same persistent storage.

### PV architecture

```text
                 Kubernetes Cluster
                         |
                         |
                Persistent Volume
                         |
                  Persistent Storage
                         |
                    EBS Volume
                         |
                Persistent Data
```

### Important PV concepts

| Field | Explanation |
|---|---|
| capacity | Storage size |
| accessModes | How the volume can be mounted |
| persistentVolumeReclaimPolicy | What happens when PVC is deleted |
| storageClassName | Storage class associated with the PV |
| volumeMode | Filesystem or Block |

### Access modes

| Access Mode | Meaning |
|---|---|
| ReadWriteOnce (RWO) | Can be mounted read-write by one node at a time |
| ReadOnlyMany (ROX) | Can be mounted read-only by multiple nodes |
| ReadWriteMany (RWX) | Can be mounted read-write by multiple nodes |
| ReadWriteOncePod (RWOP) | Can be mounted read-write by one Pod, if supported |

**Important:** RWO means one node, not necessarily one Pod. Multiple Pods on the same node may be able to use an RWO volume, depending on the storage driver and filesystem.

---

## 2. Persistent Volume Claim (PVC)

### What is a PVC?

A Persistent Volume Claim is a request for storage made by a user or application.

Think of it this way:

- PV = Storage available in the cluster.
- PVC = Request for storage.
- Pod = Application that consumes the storage.

### Real-time example

A DevOps engineer creates a 10Gi storage volume.

An application needs 5Gi storage.

The application creates a PVC requesting 5Gi.

Kubernetes searches for a suitable PV and binds the PVC to it.

### PV and PVC architecture

```text
                  Kubernetes Cluster
                          |
                          |
                 Persistent Volume
                       (10Gi)
                          |
                          |
                  Persistent Volume
                       Claim
                       (5Gi)
                          |
                          |
                      Pod
                          |
                          |
                   Container
                          |
                          |
                  /data directory
```

### Important point

A PVC is not the actual storage device. It is a request for storage.

Kubernetes binds a suitable PV to the PVC based on storage capacity, access modes, storage class and other requirements.

---

## 3. Static Provisioning using AWS EBS (Legacy Demonstration)

**Important:** This example demonstrates the older in-tree AWS EBS volume integration. It is useful for understanding the original PV/PVC concept, but `awsElasticBlockStore` is deprecated in modern Kubernetes. For a new EKS environment, use the EBS CSI driver and StorageClass dynamic provisioning, covered later.

### Step 1: Create an EBS volume

1. Open AWS Console.
2. Navigate to EC2.
3. Select Elastic Block Store → Volumes.
4. Click Create Volume.
5. Select the required size, for example 1GiB.
6. Select the Availability Zone where the Kubernetes worker node is running.
7. Create the volume.

**Important:** An EBS volume is AZ-specific. The volume must be attached to a compatible EC2 node in the same Availability Zone.

Copy the EBS Volume ID.

Example:

```text
vol-0123456789abcdef0
```

### Step 2: Create a PV YAML file

File name:

```bash
vi ebs-pv.yaml
```

YAML:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: myebsvol
spec:
  capacity:
    storage: 1Gi

  volumeMode: Filesystem

  accessModes:
    - ReadWriteOnce

  persistentVolumeReclaimPolicy: Retain

  storageClassName: ""

  awsElasticBlockStore:
    volumeID: vol-0123456789abcdef0
    fsType: ext4
```

Replace the example volume ID with your actual EBS volume ID.

### Step 3: Apply the PV

```bash
kubectl apply -f ebs-pv.yaml
```

Check:

```bash
kubectl get pv
```

Expected output:

```text
NAME       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM
myebsvol   1Gi        RWO            Retain           Available
```

### Step 4: Create a PVC YAML file

File name:

```bash
vi ebs-pvc.yaml
```

YAML:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: myebsvolclaim
spec:
  storageClassName: ""
  accessModes:
    - ReadWriteOnce

  resources:
    requests:
      storage: 1Gi
```

### Step 5: Apply the PVC

```bash
kubectl apply -f ebs-pvc.yaml
```

Check:

```bash
kubectl get pvc
```

Expected output:

```text
NAME            STATUS   VOLUME     CAPACITY   ACCESS MODES
myebsvolclaim   Bound    myebsvol   1Gi        RWO
```

Check PV:

```bash
kubectl get pv
```

Expected status:

```text
STATUS: Bound
```

### What happened?

1. We created an EBS volume manually.
2. We created a Persistent Volume referencing that EBS volume.
3. We created a PVC requesting 1Gi storage.
4. Kubernetes found a matching PV.
5. Kubernetes bound the PVC to the PV.

---

## 4. Use PVC inside a Deployment

Now we will attach the PVC to a Pod created by a Deployment.

### Step 1: Create Deployment YAML

File name:

```bash
vi pv-deployment.yaml
```

YAML:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pvdeploy

spec:
  replicas: 1

  selector:
    matchLabels:
      app: mypv

  template:
    metadata:
      labels:
        app: mypv

    spec:
      containers:
        - name: shell
          image: ubuntu
          command:
            - /bin/bash
            - -c
            - sleep 10000

          volumeMounts:
            - name: mypd
              mountPath: /tmp/persistent

      volumes:
        - name: mypd
          persistentVolumeClaim:
            claimName: myebsvolclaim
```

### Understanding the YAML

**Deployment**

```yaml
kind: Deployment
```

Creates and manages Pods.

**Replicas**

```yaml
replicas: 1
```

Creates one Pod.

**Selector**

```yaml
selector:
  matchLabels:
    app: mypv
```

Tells the Deployment which Pods it manages.

**Container**

```yaml
containers:
  - name: shell
    image: ubuntu
```

Creates an Ubuntu container.

**Volume mount**

```yaml
volumeMounts:
  - name: mypd
    mountPath: /tmp/persistent
```

Mounts persistent storage inside the container at `/tmp/persistent`.

**Volume definition**

```yaml
volumes:
  - name: mypd
    persistentVolumeClaim:
      claimName: myebsvolclaim
```

Connects the Pod to the PVC.

### Step 2: Apply Deployment

```bash
kubectl apply -f pv-deployment.yaml
```

Check:

```bash
kubectl get deployments
kubectl get pods -o wide
```

### Step 3: Enter inside the container

```bash
kubectl exec -it deployment/pvdeploy -- /bin/bash
```

Check the mount:

```bash
df -h
```

Navigate to the persistent directory:

```bash
cd /tmp/persistent
```

Create a file:

```bash
echo "Hello Kubernetes Persistent Storage" > test.txt
```

Read the file:

```bash
cat test.txt
```

Expected output:

```text
Hello Kubernetes Persistent Storage
```

Exit:

```bash
exit
```

### Step 4: Delete the Pod

Find the Pod:

```bash
kubectl get pods
```

Delete it:

```bash
kubectl delete pod <pod-name>
```

The Deployment controller creates a replacement Pod.

Check:

```bash
kubectl get pods -w
```

Enter the new Pod:

```bash
kubectl exec -it deployment/pvdeploy -- /bin/bash
```

Check the file:

```bash
cat /tmp/persistent/test.txt
```

Expected output:

```text
Hello Kubernetes Persistent Storage
```

### What did we learn?

Even though the original Pod was deleted, the data remained on persistent storage.

The replacement Pod mounted the same PVC and accessed the old data.

**Production note:** For modern EKS, use the Amazon EBS CSI driver instead of the legacy `awsElasticBlockStore` volume source.

---

## 5. Reclaim Policy

The reclaim policy determines what happens to the underlying storage when a PVC is deleted and released.

| Policy | Meaning |
|---|---|
| Retain | Keeps the storage for manual recovery or cleanup |
| Delete | Deletes the storage asset when supported by the provisioner |
| Recycle | Deprecated; do not use in modern Kubernetes |

### Retain example

```yaml
persistentVolumeReclaimPolicy: Retain
```

If the PVC is deleted:

- The PV usually becomes Released.
- The underlying storage is retained.
- An administrator must handle recovery or cleanup.

Check:

```bash
kubectl get pv
```

Describe:

```bash
kubectl describe pv myebsvol
```

---

## 6. Dynamic Provisioning using StorageClass

### What is Dynamic Provisioning?

In static provisioning, an administrator manually creates the storage and PV.

In dynamic provisioning, Kubernetes creates storage automatically through a StorageClass and a storage provisioner.

### Static vs Dynamic Provisioning

| Static Provisioning | Dynamic Provisioning |
|---|---|
| Admin creates storage manually | Storage is provisioned automatically |
| Admin creates PV | Provisioner creates PV |
| PVC binds to existing PV | PVC triggers storage provisioning |
| More manual work | Less manual work |

### Dynamic provisioning architecture

```text
              Developer creates PVC
                       |
                       |
                 StorageClass
                       |
                       |
               Storage Provisioner
                       |
                       |
                Storage Backend
                       |
                       |
                 New PV Created
                       |
                       |
                 PVC becomes Bound
                       |
                       |
                   Pod uses it
```

### Important AWS EKS note

For modern EKS, install and configure the Amazon EBS CSI driver, including its required IAM permissions, before using an EBS StorageClass.

Example StorageClass:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-gp3
provisioner: ebs.csi.aws.com

parameters:
  type: gp3
  fsType: ext4

volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true

reclaimPolicy: Delete
```

Save:

```bash
vi ebs-gp3-storageclass.yaml
```

Apply:

```bash
kubectl apply -f ebs-gp3-storageclass.yaml
```

Check:

```bash
kubectl get storageclass
```

### Create a dynamic PVC

File name:

```bash
vi dynamic-pvc.yaml
```

YAML:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-ebs-pvc

spec:
  accessModes:
    - ReadWriteOnce

  storageClassName: ebs-gp3

  resources:
    requests:
      storage: 5Gi
```

Apply:

```bash
kubectl apply -f dynamic-pvc.yaml
```

Check:

```bash
kubectl get pvc
```

**Note:** With `WaitForFirstConsumer`, the PVC may remain Pending until a Pod using it is scheduled. This is expected behavior.

### Create a Pod using the dynamic PVC

File name:

```bash
vi dynamic-pod.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: dynamic-storage-pod

spec:
  containers:
    - name: ubuntu
      image: ubuntu
      command:
        - /bin/bash
        - -c
        - sleep 10000

      volumeMounts:
        - name: storage
          mountPath: /data

  volumes:
    - name: storage
      persistentVolumeClaim:
        claimName: dynamic-ebs-pvc
```

Apply:

```bash
kubectl apply -f dynamic-pod.yaml
```

Check:

```bash
kubectl get pods
kubectl get pvc
kubectl get pv
```

Expected result after successful provisioning:

```text
PVC: Bound
PV:  Created
Pod: Running
```

Check the storage from inside the Pod:

```bash
kubectl exec -it dynamic-storage-pod -- /bin/bash
```

```bash
df -h
```

```bash
echo "Dynamic provisioning test" > /data/test.txt
cat /data/test.txt
```

### Important EBS limitations

- EBS volumes are AZ-specific.
- EBS normally supports ReadWriteOnce, not shared multi-node ReadWriteMany.
- Use EFS when multiple nodes need shared ReadWriteMany storage.
- The EBS CSI driver must be installed and correctly configured.
- A PVC may remain Pending if no compatible node or storage provisioner is available.

---

# PART 2: KUBERNETES HEALTH CHECKS AND LIVENESS PROBES

## 7. What is a Health Check?

A health check is a mechanism used to determine whether an application running inside a container is healthy.

Kubernetes provides three main types of probes:

1. Liveness Probe
2. Readiness Probe
3. Startup Probe

### Why do we need health checks?

Imagine an application running inside a container.

The container is running, but the application is stuck.

Kubernetes may see the container as Running even though the application is not responding.

Health checks help Kubernetes understand the actual application health.

---

## 8. Liveness Probe

### What is a Liveness Probe?

A Liveness Probe checks whether a container is still alive and functioning.

If the liveness probe repeatedly fails, Kubernetes restarts the container.

### Real-time example

Imagine a Java application running inside a Kubernetes Pod.

The container is running, but the Java application is stuck because of an internal issue.

The liveness probe checks the application.

If the check fails repeatedly, Kubernetes restarts the container.

### Liveness Probe architecture

```text
                  Kubernetes
                       |
                       |
                 Liveness Probe
                       |
                       |
              Is application healthy?
                       |
                 +-----+-----+
                 |           |
                YES          NO
                 |           |
              Continue    Failure threshold
              Running         reached?
                             |
                         Container
                          Restart
```

---

## 9. Liveness Probe using Exec Command

### Step 1: Create Pod YAML

File name:

```bash
vi liveness-pod.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mylivenessprobe
  labels:
    test: liveness

spec:
  containers:
    - name: liveness
      image: ubuntu

      args:
        - /bin/sh
        - -c
        - touch /tmp/healthy; sleep 1000

      livenessProbe:
        exec:
          command:
            - cat
            - /tmp/healthy

        initialDelaySeconds: 5
        periodSeconds: 5
        timeoutSeconds: 2
        failureThreshold: 3
```

### Step 2: Apply YAML

```bash
kubectl apply -f liveness-pod.yaml
```

Check:

```bash
kubectl get pods
```

Expected output:

```text
NAME              READY   STATUS    RESTARTS
mylivenessprobe   1/1     Running   0
```

### Step 3: Understand the configuration

**Exec command**

```yaml
exec:
  command:
    - cat
    - /tmp/healthy
```

Kubernetes executes this command inside the container.

If the file exists and `cat` succeeds, the probe succeeds.

If the file does not exist, the command fails and the probe fails.

**initialDelaySeconds**

```yaml
initialDelaySeconds: 5
```

Kubernetes waits 5 seconds after the container starts before beginning the probe.

**periodSeconds**

```yaml
periodSeconds: 5
```

Kubernetes performs the probe every 5 seconds.

**timeoutSeconds**

```yaml
timeoutSeconds: 2
```

The probe must complete within 2 seconds.

**failureThreshold**

```yaml
failureThreshold: 3
```

Three consecutive failures cause the liveness probe to restart the container.

---

## 10. Intentional Failure: Liveness Probe

Now we will intentionally remove the health file.

Enter the container:

```bash
kubectl exec -it mylivenessprobe -- /bin/sh
```

Remove the file:

```bash
rm -f /tmp/healthy
```

Exit:

```bash
exit
```

Watch the Pod:

```bash
kubectl get pod mylivenessprobe -w
```

Check restart count:

```bash
kubectl get pod mylivenessprobe
```

You should observe the container restarting after the configured consecutive failures.

### Step 11: Troubleshooting

Check Pod details:

```bash
kubectl describe pod mylivenessprobe
```

Look at the Events section.

You may see messages similar to:

```text
Warning  Unhealthy  Liveness probe failed
Normal   Killing    Container failed liveness probe, will be restarted
```

Check logs:

```bash
kubectl logs mylivenessprobe
```

For previous container logs:

```bash
kubectl logs mylivenessprobe --previous
```

### Root Cause Analysis (RCA)

| Problem | Root Cause |
|---|---|
| Liveness probe failed | Health file was removed |
| Container restarted | Probe failed repeatedly |
| Restart count increased | Kubernetes restarted the container |

### Fix

Recreate the Pod using the original YAML:

```bash
kubectl delete pod mylivenessprobe
kubectl apply -f liveness-pod.yaml
```

Check:

```bash
kubectl get pods
```

---

## 12. Other Types of Kubernetes Probes

### Readiness Probe

Readiness determines whether a container is ready to receive traffic.

If readiness fails:

- The container is not restarted just because of that failure.
- The Pod is marked not ready.
- The Pod is removed from the ready endpoints of its Service.

Example:

```yaml
readinessProbe:
  exec:
    command:
      - cat
      - /tmp/healthy
  initialDelaySeconds: 5
  periodSeconds: 5
```

### Startup Probe

Startup Probe checks whether an application has finished starting.

It is useful for slow-starting applications.

Example:

```yaml
startupProbe:
  exec:
    command:
      - cat
      - /tmp/healthy
  initialDelaySeconds: 5
  periodSeconds: 5
  failureThreshold: 30
```

### Comparison

| Probe | Purpose | What happens when it fails? |
|---|---|---|
| Liveness | Checks whether the application is alive | Container is restarted after threshold |
| Readiness | Checks whether the application can receive traffic | Pod becomes not ready |
| Startup | Checks whether the application has started | Container is restarted after threshold |

---

## 13. Common Troubleshooting Commands

### Persistent Storage

```bash
kubectl get pv
kubectl get pvc
kubectl get storageclass
kubectl describe pv myebsvol
kubectl describe pvc myebsvolclaim
kubectl get events --sort-by=.metadata.creationTimestamp
```

### Deployment and Pod

```bash
kubectl get deployments
kubectl get pods -o wide
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl exec -it <pod-name> -- /bin/bash
```

### Liveness Probe

```bash
kubectl get pods -w
kubectl describe pod mylivenessprobe
kubectl logs mylivenessprobe
kubectl logs mylivenessprobe --previous
```

---

## 14. Interview Questions and Answers

**Q1. What is a Persistent Volume?**

A Persistent Volume is a storage resource in a Kubernetes cluster that provides persistent storage to applications.

**Q2. What is a Persistent Volume Claim?**

A PVC is a request for storage made by an application or user.

**Q3. What is the difference between PV and PVC?**

PV represents available storage. PVC represents a request for storage.

**Q4. What is StorageClass?**

StorageClass defines how storage should be dynamically provisioned.

**Q5. What is dynamic provisioning?**

Dynamic provisioning automatically creates storage when a PVC requests it.

**Q6. What is static provisioning?**

Static provisioning means an administrator manually creates the storage and PV before a PVC requests it.

**Q7. What happens when a Pod using a PVC is deleted?**

The Pod is deleted, but the PVC and underlying persistent data normally remain. A replacement Pod can mount the same claim.

**Q8. What is the difference between ReadWriteOnce and ReadWriteMany?**

ReadWriteOnce allows read-write mounting by one node at a time. ReadWriteMany allows read-write mounting from multiple nodes when supported by the storage system.

**Q9. What is a reclaim policy?**

It determines what happens to the storage asset after its PVC is deleted and the PV is released.

**Q10. What is a Liveness Probe?**

A Liveness Probe checks whether an application is still alive. If it repeatedly fails, Kubernetes restarts the container.

**Q11. What is a Readiness Probe?**

A Readiness Probe checks whether an application can receive traffic.

**Q12. What is a Startup Probe?**

A Startup Probe checks whether an application has completed its startup process.

**Q13. What is the difference between Liveness and Readiness?**

Liveness determines whether a container should be restarted. Readiness determines whether a Pod should receive traffic.

**Q14. Why do we use EBS CSI driver in EKS?**

The EBS CSI driver integrates Amazon EBS storage with Kubernetes and allows Kubernetes to provision and manage EBS volumes.

**Q15. Why can an EBS PVC remain Pending?**

Possible reasons include a missing CSI driver, missing IAM permissions, unavailable compatible Availability Zone, insufficient capacity or an incorrect StorageClass.

---

## 15. Lab Cleanup

Only delete resources created by this guide.

For the legacy static EBS demonstration:

```bash
kubectl delete -f pv-deployment.yaml
kubectl delete -f ebs-pvc.yaml
```

Check the PV:

```bash
kubectl get pv
```

Because the reclaim policy is Retain, the PV and EBS volume may remain. Inspect them before manually cleaning up.

For the dynamic EBS demonstration:

```bash
kubectl delete -f dynamic-pod.yaml
kubectl delete -f dynamic-pvc.yaml
```

If the StorageClass uses reclaim policy Delete, the dynamically provisioned EBS volume is normally deleted after the claim is released. Verify the PV and AWS volume state before considering cleanup complete.

Delete the StorageClass only if you created it for this lab and no other PVC depends on it:

```bash
kubectl delete -f ebs-gp3-storageclass.yaml
```

Delete the liveness Pod:

```bash
kubectl delete -f liveness-pod.yaml
```

---

# Final Trainer Summary

In this training session, we covered:

1. Persistent Volume (PV).
2. Persistent Volume Claim (PVC).
3. Static provisioning.
4. AWS EBS volume integration.
5. Using PVC inside a Deployment.
6. Persistent data validation after Pod deletion.
7. Reclaim policies.
8. StorageClass.
9. Dynamic provisioning using EBS CSI.
10. Liveness Probe.
11. Intentional failure and troubleshooting.
12. Readiness and Startup Probes.

**Trainer's real-time explanation:**

"In production, we should not store important application data inside the container filesystem. We use persistent storage so that application data survives Pod deletion and recreation. We use PV and PVC to connect Kubernetes workloads to storage. We use StorageClass and CSI drivers to automate storage provisioning. We also use health probes to monitor application health and keep workloads reliable."

===============================================

# Kubernetes Advanced Concepts – Trainer Notes and Hands-on Labs

## Topics Covered

1. ConfigMap
2. ConfigMap as Environment Variables
3. ConfigMap as Volume
4. Secrets
5. Secrets as Volumes
6. Secrets as Environment Variables
7. Namespaces
8. Pod creation inside Namespace
9. Resource Requests and Limits
10. ResourceQuota
11. LimitRange
12. CPU and Memory Defaults
13. Metrics Server
14. Horizontal Pod Autoscaler (HPA)
15. Kubernetes Jobs
16. Parallel Jobs
17. CronJobs
18. Troubleshooting and Interview Questions

---

# PART 1: CONFIGMAP

## 1. What is a ConfigMap?

A ConfigMap is a Kubernetes object used to store non-sensitive configuration data as key-value pairs.

Instead of hardcoding application configuration inside a container image, we can store configuration separately in a ConfigMap.

### Real-time example

Imagine an application deployed in three environments:

- Development
- Testing
- Production

The application uses different database URLs in each environment.

Instead of building three different Docker images, we can use one Docker image and provide different configurations through ConfigMaps.

### Example

Development:

```text
DB_HOST=dev-db.example.com
```

Testing:

```text
DB_HOST=test-db.example.com
```

Production:

```text
DB_HOST=prod-db.example.com
```

### Why do we use ConfigMaps?

- Separate configuration from application images.
- Reuse the same container image across environments.
- Manage configuration centrally.
- Change application configuration without rebuilding the image.

**Important:** ConfigMaps are not designed to store passwords, tokens, or other sensitive information. Use Secrets for those values.

---

## 2. Create a ConfigMap

We can create ConfigMaps using the imperative command or YAML.

### Method 1: Imperative command

Create a ConfigMap:

```bash
kubectl create configmap mymap \
  --from-literal=APP_NAME=ShoppingApp \
  --from-literal=APP_ENV=development
```

Check:

```bash
kubectl get configmaps
```

Describe:

```bash
kubectl describe configmap mymap
```

View YAML:

```bash
kubectl get configmap mymap -o yaml
```

Expected data:

```text
APP_NAME: ShoppingApp
APP_ENV: development
```

### Method 2: Create ConfigMap using YAML

Create a file:

```bash
vi configmap.yaml
```

YAML:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mymap

data:
  APP_NAME: ShoppingApp
  APP_ENV: development
  sample.conf: |
    server.port=8080
    database.name=shopdb
```

Apply:

```bash
kubectl apply -f configmap.yaml
```

Check:

```bash
kubectl get configmap mymap
```

---

## 3. Mount ConfigMap as a Volume

### What does this mean?

We can mount ConfigMap data inside a container as files.

For example:

```text
ConfigMap
   |
   | sample.conf
   |
   v
Pod
   |
   v
Container
   |
   v
/tmp/config/sample.conf
```

### Step 1: Create Pod YAML

File:

```bash
vi configmap-volume-pod.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myvolconfig

spec:
  containers:
    - name: c1
      image: busybox
      command:
        - /bin/sh
        - -c
        - while true; do echo Technical-Guftgu; sleep 5; done

      volumeMounts:
        - name: testconfigmap
          mountPath: /tmp/config
          readOnly: true

  volumes:
    - name: testconfigmap
      configMap:
        name: mymap
        items:
          - key: sample.conf
            path: sample.conf
```

**Important:** The ConfigMap name must match the ConfigMap created earlier, and `sample.conf` must exist as a key.

### Step 2: Apply Pod

```bash
kubectl apply -f configmap-volume-pod.yaml
```

Check:

```bash
kubectl get pods
```

### Step 3: Enter the container

```bash
kubectl exec -it myvolconfig -- /bin/sh
```

Check the mounted file:

```bash
ls -l /tmp/config
```

Read:

```bash
cat /tmp/config/sample.conf
```

Expected output:

```text
server.port=8080
database.name=shopdb
```

### What happened?

1. We created a ConfigMap.
2. We created a Pod.
3. We attached the ConfigMap using a volume.
4. Kubernetes exposed the ConfigMap key as a file.
5. The container accessed that file.

**Note:** ConfigMap volumes are read-only. Updates to a ConfigMap can eventually appear in mounted files, but applications may need to reload the configuration. ConfigMap values consumed as environment variables do not update automatically in an already-running container.

---

## 4. Use ConfigMap as Environment Variables

Instead of mounting configuration as files, we can inject ConfigMap values into container environment variables.

### Step 1: Create Pod YAML

File:

```bash
vi configmap-env-pod.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myenvconfig

spec:
  containers:
    - name: c1
      image: busybox
      command:
        - /bin/sh
        - -c
        - while true; do echo Technical-Guftgu; sleep 5; done

      env:
        - name: MYENV
          valueFrom:
            configMapKeyRef:
              name: mymap
              key: APP_NAME
```

### Step 2: Apply

```bash
kubectl apply -f configmap-env-pod.yaml
```

Check:

```bash
kubectl get pods
```

### Step 3: Verify Environment Variable

```bash
kubectl exec -it myenvconfig -- printenv MYENV
```

Expected output:

```text
ShoppingApp
```

### Inject all ConfigMap keys

We can also inject all eligible ConfigMap keys as environment variables using `envFrom`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-envfrom-demo

spec:
  containers:
    - name: app
      image: busybox
      command: ["/bin/sh", "-c", "env; sleep 3600"]

      envFrom:
        - configMapRef:
            name: mymap
```

Check:

```bash
kubectl exec -it configmap-envfrom-demo -- printenv APP_NAME
```

---

# PART 2: SECRETS

## 5. What is a Secret?

A Secret is a Kubernetes object used to store sensitive information.

Examples:

- Database passwords
- API tokens
- Application credentials
- TLS certificates
- Registry authentication credentials

### ConfigMap vs Secret

| ConfigMap | Secret |
|---|---|
| Stores non-sensitive configuration | Stores sensitive configuration |
| Plain text data | Data is Base64 encoded in the standard YAML representation |
| Used for URLs, application settings | Used for passwords, tokens and certificates |
| Not intended for confidential values | Intended for sensitive values |

**Important security point:** Base64 is encoding, not encryption. Configure encryption at rest, restrict RBAC access, and avoid committing Secret manifests containing real credentials to Git.

---

## 6. Create a Secret

### Method 1: Imperative command

```bash
kubectl create secret generic mysecret \
  --from-literal=username=admin \
  --from-literal=password=MyDemoPassword123
```

Check:

```bash
kubectl get secrets
```

Describe:

```bash
kubectl describe secret mysecret
```

View YAML:

```bash
kubectl get secret mysecret -o yaml
```

The values are Base64 encoded in the YAML output.

Decode a value:

```bash
kubectl get secret mysecret -o jsonpath='{.data.username}' | base64 -d
```

Expected:

```text
admin
```

Do not display real passwords in terminal recordings, logs or shared screenshots.

### Method 2: YAML

Create:

```bash
vi secret.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysecret

type: Opaque

stringData:
  username: admin
  password: MyDemoPassword123
```

Apply:

```bash
kubectl apply -f secret.yaml
```

`stringData` accepts plain text input. Kubernetes stores the Secret data in its encoded representation.

---

## 7. Mount Secret as a Volume

### Step 1: Create Pod YAML

File:

```bash
vi secret-volume-pod.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myvolsecret

spec:
  containers:
    - name: c1
      image: busybox
      command:
        - /bin/sh
        - -c
        - while true; do echo Technical-Guftgu; sleep 5; done

      volumeMounts:
        - name: testsecret
          mountPath: /tmp/mysecrets
          readOnly: true

  volumes:
    - name: testsecret
      secret:
        secretName: mysecret
```

### Step 2: Apply

```bash
kubectl apply -f secret-volume-pod.yaml
```

Check:

```bash
kubectl get pods
```

### Step 3: Verify inside container

```bash
kubectl exec -it myvolsecret -- /bin/sh
```

Check:

```bash
ls -l /tmp/mysecrets
```

Read username:

```bash
cat /tmp/mysecrets/username
```

Expected:

```text
admin
```

Read password only in this controlled lab:

```bash
cat /tmp/mysecrets/password
```

### What happened?

Kubernetes mounted each Secret key as a file inside the container.

The files are read-only by default.

---

## 8. Use Secret as Environment Variables

Create:

```bash
vi secret-env-pod.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-env-demo

spec:
  containers:
    - name: app
      image: busybox
      command:
        - /bin/sh
        - -c
        - sleep 3600

      env:
        - name: DB_USERNAME
          valueFrom:
            secretKeyRef:
              name: mysecret
              key: username

        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysecret
              key: password
```

Apply:

```bash
kubectl apply -f secret-env-pod.yaml
```

Verify username:

```bash
kubectl exec -it secret-env-demo -- printenv DB_USERNAME
```

Do not print actual production passwords to terminal output.

---

# PART 3: NAMESPACES

## 9. What is a Namespace?

A Namespace is a logical separation mechanism inside a Kubernetes cluster.

It helps organize resources and separate environments or teams.

### Real-time example

Imagine a company has three environments:

- Development
- Testing
- Production

Instead of creating three Kubernetes clusters, the company can use separate namespaces within one cluster when appropriate.

```text
                 Kubernetes Cluster
                         |
          +--------------+--------------+
          |              |              |
        dev             test           prod
          |              |              |
       Pods            Pods           Pods
       Services        Services       Services
       ConfigMaps      ConfigMaps     ConfigMaps
```

### Why use Namespaces?

- Separate application environments.
- Organize team resources.
- Apply ResourceQuotas.
- Apply namespace-specific policies.
- Control access using RBAC.

---

## 10. Create a Namespace

### Method 1: Command

```bash
kubectl create namespace dev
```

Check:

```bash
kubectl get namespaces
```

### Method 2: YAML

File:

```bash
vi namespace.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
  labels:
    environment: development
```

Apply:

```bash
kubectl apply -f namespace.yaml
```

Check:

```bash
kubectl get ns
```

---

## 11. Create a Pod inside a Namespace

File:

```bash
vi pod.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: testpod
  namespace: dev

spec:
  containers:
    - name: c00
      image: ubuntu
      command:
        - /bin/bash
        - -c
        - while true; do echo Technical Guftgu; sleep 5; done

  restartPolicy: Never
```

Apply:

```bash
kubectl apply -f pod.yaml
```

Check:

```bash
kubectl get pods -n dev
```

Describe:

```bash
kubectl describe pod testpod -n dev
```

Logs:

```bash
kubectl logs testpod -n dev
```

### Create a Pod without writing namespace in YAML

```bash
kubectl run nginx --image=nginx -n dev
```

---

## 12. Change the Default Namespace in kubectl Context

By default, kubectl uses the `default` namespace.

We can change the current context's default namespace.

Check current context:

```bash
kubectl config current-context
```

Set namespace:

```bash
kubectl config set-context \
  --current \
  --namespace=dev
```

Check:

```bash
kubectl config view --minify | grep namespace
```

Now:

```bash
kubectl get pods
```

will show Pods in the `dev` namespace by default.

To return to default:

```bash
kubectl config set-context \
  --current \
  --namespace=default
```

**Important:** This changes your local kubectl context configuration. It does not move existing resources between namespaces.

---

# PART 4: RESOURCE REQUESTS AND LIMITS

## 13. What are Resource Requests?

A resource request tells Kubernetes how much CPU or memory a container needs.

The scheduler uses requests when deciding which worker node can run the Pod.

### Example

```yaml
resources:
  requests:
    memory: "64Mi"
    cpu: "100m"
```

Meaning:

- Memory request: 64 MiB.
- CPU request: 100 millicores.

100m CPU means 0.1 CPU core.

## 14. What are Resource Limits?

A resource limit defines the maximum CPU or memory a container is allowed to use.

Example:

```yaml
resources:
  limits:
    memory: "128Mi"
    cpu: "200m"
```

Meaning:

- Memory limit: 128 MiB.
- CPU limit: 200 millicores.

### Requests vs Limits

| Requests | Limits |
|---|---|
| Used for scheduling | Enforced at runtime |
| Minimum resource reservation for scheduling | Maximum permitted resource usage |
| Helps scheduler select nodes | Helps control resource consumption |
| CPU and memory | CPU and memory |

### CPU units

| Value | Meaning |
|---|---|
| 100m | 0.1 CPU |
| 250m | 0.25 CPU |
| 500m | 0.5 CPU |
| 1000m | 1 CPU |
| 2000m | 2 CPUs |

---

## 15. Create a Pod with Requests and Limits

File:

```bash
vi resources-pod.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: resources

spec:
  containers:
    - name: resource
      image: nginx

      resources:
        requests:
          memory: "64Mi"
          cpu: "100m"

        limits:
          memory: "128Mi"
          cpu: "200m"
```

Apply:

```bash
kubectl apply -f resources-pod.yaml
```

Check:

```bash
kubectl get pods
```

Describe:

```bash
kubectl describe pod resources
```

Find the Requests and Limits section.

---

# PART 5: RESOURCE QUOTA

## 16. What is ResourceQuota?

ResourceQuota limits the total resource consumption allowed in a Namespace.

### Real-time example

A company has a shared Kubernetes cluster.

The development team should not consume all the cluster resources.

The administrator can create a ResourceQuota for the development namespace.

Example:

```text
Development Namespace
  |
  |-- Maximum CPU requests: 200m
  |-- Maximum CPU limits: 400m
  |-- Maximum memory requests: 200Mi
  |-- Maximum memory limits: 400Mi
```

### Step 1: Create ResourceQuota

File:

```bash
vi resourcequota.yaml
```

YAML:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: myquota
  namespace: dev

spec:
  hard:
    requests.cpu: "200m"
    limits.cpu: "400m"
    requests.memory: "200Mi"
    limits.memory: "400Mi"
```

### Step 2: Apply

```bash
kubectl apply -f resourcequota.yaml
```

Check:

```bash
kubectl get resourcequota -n dev
```

Describe:

```bash
kubectl describe resourcequota myquota -n dev
```

### Step 3: Create a Pod within the quota

File:

```bash
vi quota-pod.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: quota-demo
  namespace: dev

spec:
  containers:
    - name: nginx
      image: nginx

      resources:
        requests:
          cpu: "100m"
          memory: "64Mi"

        limits:
          cpu: "200m"
          memory: "128Mi"
```

Apply:

```bash
kubectl apply -f quota-pod.yaml
```

Check:

```bash
kubectl get pods -n dev
kubectl describe resourcequota myquota -n dev
```

### Step 4: Intentional Failure

Create another Pod that requests more resources than the remaining quota permits.

File:

```bash
vi quota-failure-pod.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: quota-failure
  namespace: dev

spec:
  containers:
    - name: nginx
      image: nginx

      resources:
        requests:
          cpu: "200m"
          memory: "128Mi"

        limits:
          cpu: "300m"
          memory: "256Mi"
```

Apply:

```bash
kubectl apply -f quota-failure-pod.yaml
```

Expected behavior:

The API server rejects the Pod if its requested quota exceeds the remaining quota.

Possible error:

```text
exceeded quota
```

Check:

```bash
kubectl describe resourcequota myquota -n dev
```

### Troubleshooting

```bash
kubectl get resourcequota -n dev
kubectl describe resourcequota myquota -n dev
kubectl get events -n dev --sort-by=.metadata.creationTimestamp
```

**Important:** When a ResourceQuota requires CPU and memory requests or limits, Pods must specify the required resource fields. Quotas apply to the namespace, not individually to each Pod.

---

# PART 6: LIMIT RANGE

## 17. What is LimitRange?

LimitRange is used to define minimum, maximum and default resource values for containers or Pods inside a Namespace.

### ResourceQuota vs LimitRange

| ResourceQuota | LimitRange |
|---|---|
| Controls total namespace consumption | Controls individual container/Pod resource constraints |
| Limits aggregate CPU and memory | Defines min/max/default resources |
| Example: Namespace maximum 4 CPUs | Example: Container maximum 1 CPU |

### Real-time example

A company wants every container in the development namespace to have:

- Default CPU request: 500m.
- Default CPU limit: 1 CPU.
- Maximum memory: 1Gi.
- Minimum memory: 500Mi.

LimitRange can enforce these policies.

### Step 1: Create LimitRange

File:

```bash
vi cpu-limit-range.yaml
```

YAML:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: cpu-limit-range
  namespace: dev

spec:
  limits:
    - type: Container

      default:
        cpu: "1"

      defaultRequest:
        cpu: "500m"
```

Apply:

```bash
kubectl apply -f cpu-limit-range.yaml
```

Check:

```bash
kubectl get limitrange -n dev
```

Describe:

```bash
kubectl describe limitrange cpu-limit-range -n dev
```

### Step 2: Create a Pod without CPU settings

File:

```bash
vi default-cpu-pod.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: default-cpu-demo

spec:
  containers:
    - name: nginx
      image: nginx
```

Apply:

```bash
kubectl apply -f default-cpu-pod.yaml
```

Check:

```bash
kubectl describe pod default-cpu-demo -n dev
```

Kubernetes applies the LimitRange defaults to the container.

Expected:

```text
Requests:
  cpu: 500m

Limits:
  cpu: 1
```

---

## 18. CPU LimitRange Demonstration

Your original example had two Pods. We can demonstrate how default values are applied.

### Pod 1: Only CPU limit specified

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: default-cpu-demo-2
  namespace: dev

spec:
  containers:
    - name: nginx
      image: nginx

      resources:
        limits:
          cpu: "1"
```

Apply:

```bash
kubectl apply -f cpu2.yaml
```

Because the CPU request is not specified, the LimitRange default request may be applied.

### Pod 2: Only CPU request specified

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: default-cpu-demo-3
  namespace: dev

spec:
  containers:
    - name: nginx
      image: nginx

      resources:
        requests:
          cpu: "750m"
```

Apply:

```bash
kubectl apply -f cpu3.yaml
```

The default CPU limit may be applied from the LimitRange.

Check:

```bash
kubectl describe pod default-cpu-demo-2 -n dev
kubectl describe pod default-cpu-demo-3 -n dev
```

**Important:** A LimitRange default request or limit is applied when the corresponding value is omitted. If a limit is specified without a request and no LimitRange default request applies, Kubernetes normally defaults the request to the limit.

---

## 19. Memory Minimum and Maximum using LimitRange

File:

```bash
vi mem-limit-range.yaml
```

YAML:

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: mem-min-max-demo-lr
  namespace: dev

spec:
  limits:
    - type: Container

      max:
        memory: 1Gi

      min:
        memory: 500Mi
```

Apply:

```bash
kubectl apply -f mem-limit-range.yaml
```

### Create a Pod within the allowed range

File:

```bash
vi memory-pod.yaml
```

YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: constraints-mem-demo
  namespace: dev

spec:
  containers:
    - name: nginx
      image: nginx

      resources:
        limits:
          memory: "800Mi"

        requests:
          memory: "600Mi"
```

Apply:

```bash
kubectl apply -f memory-pod.yaml
```

This should be accepted because both memory values are within the configured range.

### Intentional failure

Try requesting more than the maximum.

Example:

```yaml
resources:
  requests:
    memory: "600Mi"
  limits:
    memory: "2Gi"
```

Kubernetes should reject the Pod because its memory limit exceeds the LimitRange maximum.

### Troubleshooting

```bash
kubectl describe limitrange mem-min-max-demo-lr -n dev
kubectl get events -n dev --sort-by=.metadata.creationTimestamp
```

---

# PART 7: METRICS SERVER

## 20. What is Metrics Server?

Metrics Server collects resource usage information from Kubernetes nodes and Pods.

It provides CPU and memory metrics through the Kubernetes Metrics API.

It is commonly used by:

- kubectl top
- Horizontal Pod Autoscaler (HPA)

### Architecture

```text
              Kubernetes Cluster
                      |
                      |
                Metrics Server
                      |
            +---------+---------+
            |                   |
        Worker Node 1       Worker Node 2
            |                   |
          Kubelet             Kubelet
            |                   |
        Pod Metrics          Pod Metrics
```

### Check Metrics Server

```bash
kubectl get deployment metrics-server -n kube-system
```

If it is already installed, check:

```bash
kubectl top nodes
kubectl top pods -A
```

If you are using Minikube, you can enable its addon:

```bash
minikube addons enable metrics-server
```

Check:

```bash
kubectl get pods -n kube-system
```

For EKS, install the official Metrics Server using its maintained installation instructions.

Official project:

https://github.com/kubernetes-sigs/metrics-server

**Important:** Metrics Server provides resource usage metrics. It is not a full monitoring system like Prometheus and Grafana.

---

# PART 8: HORIZONTAL POD AUTOSCALER (HPA)

## 21. What is HPA?

HPA automatically increases or decreases the number of Pod replicas based on observed metrics.

For example:

If CPU utilization increases, Kubernetes can increase the number of Pods.

If CPU utilization decreases, Kubernetes can reduce the number of Pods, subject to configured minimum and maximum replicas.

### Real-time example

Imagine an e-commerce website.

During normal hours:

```text
3 Pods
```

During a festival sale:

```text
High traffic
     |
     v
CPU utilization increases
     |
     v
HPA detects high CPU
     |
     v
Replicas increase
     |
     v
More Pods handle traffic
```

### Important requirements

- Metrics Server or another supported metrics API must be available.
- The Deployment should have CPU resource requests for CPU utilization-based scaling.
- The Deployment should be managed by a controller such as a Deployment.

---

## 22. Create Deployment for HPA

File:

```bash
vi hpa-deployment.yaml
```

YAML:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mydeploy

spec:
  replicas: 1

  selector:
    matchLabels:
      name: deployment

  template:
    metadata:
      labels:
        name: deployment

    spec:
      containers:
        - name: c00
          image: httpd

          ports:
            - containerPort: 80

          resources:
            requests:
              cpu: 200m

            limits:
              cpu: 500m
```

Apply:

```bash
kubectl apply -f hpa-deployment.yaml
```

Check:

```bash
kubectl get deployments
kubectl get pods
```

## 23. Create HPA using kubectl

```bash
kubectl autoscale deployment mydeploy \
  --cpu-percent=20 \
  --min=1 \
  --max=10
```

Check:

```bash
kubectl get hpa
```

Describe:

```bash
kubectl describe hpa mydeploy
```

**Explanation:**

| Parameter | Meaning |
|---|---|
| cpu-percent=20 | Target average CPU utilization |
| min=1 | Minimum number of Pods |
| max=10 | Maximum number of Pods |

CPU utilization is calculated relative to the CPU requests of the containers.

### Create HPA using YAML

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: mydeploy-hpa

spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: mydeploy

  minReplicas: 1
  maxReplicas: 10

  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 20
```

Apply:

```bash
kubectl apply -f hpa.yaml
```

### Monitor HPA

```bash
kubectl get hpa -w
```

Check Pods:

```bash
kubectl get pods -w
```

### Important HPA point

HPA does not immediately create Pods simply because it exists. It needs valid metrics and the target metric must exceed the configured threshold.

If metrics are unavailable, HPA may show `<unknown>`.

---

# PART 9: KUBERNETES JOBS

## 24. What is a Job?

A Job is a Kubernetes resource used to run a task that should complete successfully.

Unlike a normal application Deployment, which continuously maintains running Pods, a Job runs work until the required number of successful completions is reached.

### Real-time examples

- Database backup
- Database migration
- Report generation
- Batch processing
- Data cleanup
- One-time maintenance tasks

### Deployment vs Job

| Deployment | Job |
|---|---|
| Runs continuous workloads | Runs finite tasks |
| Maintains desired running replicas | Tracks successful completions |
| Used for web applications and services | Used for batch tasks and one-time work |

---

## 25. Create a Simple Job

File:

```bash
vi job.yaml
```

YAML:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: testjob

spec:
  template:
    metadata:
      labels:
        app: testjob

    spec:
      containers:
        - name: counter
          image: busybox
          command:
            - /bin/sh
            - -c
            - echo Technical-Guftgu; sleep 5

      restartPolicy: Never
```

Apply:

```bash
kubectl apply -f job.yaml
```

Check:

```bash
kubectl get jobs
kubectl get pods
```

Expected Job status:

```text
NAME      COMPLETIONS
testjob   1/1
```

Check logs:

```bash
kubectl logs job/testjob
```

Expected:

```text
Technical-Guftgu
```

### Understanding restartPolicy

Jobs support:

- Never
- OnFailure

`Always` is not valid for a Job Pod template.

---

## 26. Parallel Jobs

A Job can execute multiple Pods in parallel.

### Real-time example

Imagine we need to process 5 independent files.

Instead of processing all files one by one, we can run multiple workers simultaneously.

### YAML

File:

```bash
vi parallel-job.yaml
```

YAML:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: parallel-job

spec:
  completions: 5
  parallelism: 5

  template:
    spec:
      containers:
        - name: counter
          image: busybox
          command:
            - /bin/sh
            - -c
            - echo Processing task; sleep 10

      restartPolicy: Never
```

Apply:

```bash
kubectl apply -f parallel-job.yaml
```

Check:

```bash
kubectl get jobs
kubectl get pods
```

Expected:

```text
NAME           COMPLETIONS
parallel-job   5/5
```

### Important fields

| Field | Meaning |
|---|---|
| completions | Total successful tasks required |
| parallelism | Maximum number of Pods running at the same time |
| activeDeadlineSeconds | Maximum allowed active duration for the Job |

### Job timeout example

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: timeout-job

spec:
  parallelism: 5
  completions: 5
  activeDeadlineSeconds: 10

  template:
    spec:
      containers:
        - name: counter
          image: busybox
          command:
            - /bin/sh
            - -c
            - echo Processing; sleep 20

      restartPolicy: Never
```

If the Job exceeds its active deadline, Kubernetes terminates it and marks it failed.

**Note:** `activeDeadlineSeconds` applies to the overall active duration of the Job, not separately to each Pod.

---

# PART 10: CRONJOBS

## 27. What is a CronJob?

A CronJob creates Jobs on a repeating schedule.

It is similar to Linux cron.

### Real-time examples

- Daily database backup.
- Weekly cleanup.
- Every-minute health report.
- Monthly billing process.
- Scheduled data processing.

### Linux Cron vs Kubernetes CronJob

Linux:

```bash
* * * * * command
```

Kubernetes:

```yaml
schedule: "* * * * *"
```

Both use cron-style scheduling expressions.

---

## 28. CronJob YAML

**Important:** Your original example used `batch/v1beta1`. That API is deprecated and removed from modern Kubernetes versions. Use `batch/v1`.

File:

```bash
vi cronjob.yaml
```

YAML:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: bhupi

spec:
  schedule: "* * * * *"

  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: bhupi
              image: busybox
              command:
                - /bin/sh
                - -c
                - echo Technical-Guftgu; sleep 5

          restartPolicy: Never
```

Apply:

```bash
kubectl apply -f cronjob.yaml
```

Check:

```bash
kubectl get cronjobs
```

Wait for the scheduled execution:

```bash
kubectl get jobs -w
```

Check Pods:

```bash
kubectl get pods
```

Check Job logs:

```bash
kubectl logs job/<job-name>
```

### Understanding the schedule

```text
* * * * *
| | | | |
| | | | +---- Day of week
| | | +------ Month
| | +-------- Day of month
| +---------- Hour
+------------ Minute
```

Examples:

| Schedule | Meaning |
|---|---|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every 5 minutes |
| `0 * * * *` | Every hour |
| `0 2 * * *` | Every day at 2 AM |
| `0 0 * * 0` | Every Sunday at midnight |
| `0 9 * * 1-5` | Weekdays at 9 AM |

### CronJob concurrency policies

Kubernetes supports three concurrency policies:

| Policy | Meaning |
|---|---|
| Allow | Allows concurrent Jobs |
| Forbid | Skips a new Job if the previous Job is still running |
| Replace | Replaces the currently running Job with a new one |

Example:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: safe-cronjob

spec:
  schedule: "*/5 * * * *"
  concurrencyPolicy: Forbid

  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: task
              image: busybox
              command: ["/bin/sh", "-c", "echo Scheduled task; sleep 10"]

          restartPolicy: Never
```

### Suspend CronJob

Pause future scheduling:

```bash
kubectl patch cronjob bhupi -p '{"spec":{"suspend":true}}'
```

Resume:

```bash
kubectl patch cronjob bhupi -p '{"spec":{"suspend":false}}'
```

---

# PART 11: IMPORTANT TROUBLESHOOTING COMMANDS

## ConfigMap

```bash
kubectl get configmaps
kubectl describe configmap mymap
kubectl get configmap mymap -o yaml
kubectl get pods
kubectl describe pod myvolconfig
kubectl logs myvolconfig
```

## Secrets

```bash
kubectl get secrets
kubectl describe secret mysecret
kubectl get secret mysecret -o yaml
kubectl describe pod myvolsecret
```

## Namespaces

```bash
kubectl get namespaces
kubectl get pods -A
kubectl get pods -n dev
kubectl describe namespace dev
```

## Resources and Quotas

```bash
kubectl describe pod resources
kubectl get resourcequota -A
kubectl describe resourcequota myquota -n dev
kubectl get limitrange -A
kubectl describe limitrange cpu-limit-range -n dev
```

## Metrics and HPA

```bash
kubectl top nodes
kubectl top pods -A
kubectl get hpa -A
kubectl describe hpa mydeploy
```

## Jobs and CronJobs

```bash
kubectl get jobs
kubectl describe job testjob
kubectl get cronjobs
kubectl describe cronjob bhupi
kubectl get pods
kubectl logs job/testjob
```

## Events

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

---

# PART 12: INTERVIEW QUESTIONS AND ANSWERS

### Q1. What is ConfigMap?

ConfigMap is a Kubernetes object used to store non-sensitive application configuration as key-value pairs.

### Q2. How can we use ConfigMap inside a Pod?

We can use ConfigMap as environment variables or mount it as a volume.

### Q3. What is the difference between ConfigMap and Secret?

ConfigMap stores non-sensitive configuration. Secret is designed for sensitive values such as passwords and tokens.

### Q4. Is Base64 encryption?

No. Base64 is an encoding mechanism, not encryption.

### Q5. What is a Namespace?

Namespace provides logical isolation and organization of Kubernetes resources inside a cluster.

### Q6. What is ResourceQuota?

ResourceQuota controls the total resource consumption allowed inside a Namespace.

### Q7. What is LimitRange?

LimitRange defines default, minimum and maximum resource values for containers or Pods in a Namespace.

### Q8. What is the difference between ResourceQuota and LimitRange?

ResourceQuota controls aggregate resource usage in a namespace. LimitRange controls individual resource constraints and defaults.

### Q9. What is a CPU request?

CPU request tells the Kubernetes scheduler how much CPU a container needs for scheduling.

### Q10. What is a CPU limit?

CPU limit defines the maximum CPU usage allowed for a container. CPU can be throttled when the container reaches the limit.

### Q11. What happens when a container exceeds its memory limit?

The container can be terminated due to an out-of-memory condition, commonly shown as OOMKilled.

### Q12. What is Metrics Server?

Metrics Server collects CPU and memory usage metrics from Kubernetes nodes and Pods.

### Q13. What is HPA?

Horizontal Pod Autoscaler automatically adjusts the number of Pod replicas based on observed metrics.

### Q14. Why do we configure CPU requests for HPA?

CPU utilization-based HPA calculates utilization relative to CPU requests. Without valid requests, CPU utilization may be unavailable for scaling.

### Q15. What is a Job?

A Job runs a task until the required number of successful completions is achieved.

### Q16. What is a CronJob?

CronJob creates Jobs according to a scheduled time expression.

### Q17. What is the difference between Job and CronJob?

Job executes a finite task. CronJob schedules Jobs repeatedly according to a cron expression.

### Q18. What is parallelism in a Job?

Parallelism specifies the maximum number of Job Pods that can run simultaneously.

### Q19. What is completions in a Job?

Completions specifies how many successful task executions are required.

### Q20. What is activeDeadlineSeconds?

It specifies the maximum active duration allowed for a Job.

---

# PART 13: CLEANUP

**Important:** Run cleanup only for resources created by this training. Do not delete namespaces or resources that contain other workloads.

### ConfigMaps and Secrets

```bash
kubectl delete pod myvolconfig myenvconfig -n default
kubectl delete pod myvolsecret secret-env-demo -n default
kubectl delete configmap mymap
kubectl delete secret mysecret
```

### Namespace resources

```bash
kubectl delete pod testpod -n dev
kubectl delete namespace dev
```

Deleting a Namespace deletes the resources inside it. Make sure it is dedicated to this lab.

### ResourceQuota and LimitRange

These are already removed when their namespace is deleted. If you created them in another namespace:

```bash
kubectl delete resourcequota myquota -n dev
kubectl delete limitrange cpu-limit-range -n dev
kubectl delete limitrange mem-min-max-demo-lr -n dev
```

### HPA

```bash
kubectl delete hpa mydeploy
kubectl delete deployment mydeploy
```

### Jobs and CronJobs

```bash
kubectl delete job testjob
kubectl delete job parallel-job
kubectl delete job timeout-job
kubectl delete cronjob bhupi
kubectl delete cronjob safe-cronjob
```

### Verify

```bash
kubectl get all -A
```

---

# FINAL TRAINER SUMMARY

| Topic | Real-time Purpose |
|---|---|
| ConfigMap | Store application configuration |
| Secret | Store sensitive configuration |
| Namespace | Separate teams and environments |
| Resource Requests | Help scheduler select a suitable node |
| Resource Limits | Control container resource consumption |
| ResourceQuota | Control total namespace resource usage |
| LimitRange | Set per-container or Pod resource constraints |
| Metrics Server | Collect CPU and memory metrics |
| HPA | Automatically scale Pod replicas |
| Job | Execute finite tasks |
| CronJob | Schedule recurring tasks |

## Production DevOps Scenario

Imagine an e-commerce application deployed on Kubernetes.

1. ConfigMap stores application environment configuration.
2. Secret stores database credentials.
3. Namespace separates Development, QA and Production.
4. ResourceQuota prevents one team from consuming all resources.
5. LimitRange enforces CPU and memory defaults.
6. Metrics Server provides resource metrics.
7. HPA scales application replicas during high traffic.
8. Jobs perform database migrations and batch processing.
9. CronJobs perform scheduled backups and cleanup tasks.

**Trainer's final explanation:**

"In production Kubernetes environments, we should not hardcode application configuration or credentials inside container images. We use ConfigMaps and Secrets. We use Namespaces to organize workloads, ResourceQuota and LimitRange to control resource consumption, Metrics Server and HPA for autoscaling, and Jobs and CronJobs for batch and scheduled workloads. These concepts help us build scalable, manageable and reliable Kubernetes platforms."
