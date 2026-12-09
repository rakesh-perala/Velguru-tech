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
