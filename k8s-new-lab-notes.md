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

# KUBERNETES PRACTICAL TEACHING NOTES – ADVANCED BASICS (2026)

**Trainer:** Rakesh  
**Platform:** Ubuntu / WSL / Minikube  
**Tools:** Docker, kubectl, Minikube  
**Level:** Beginner to Intermediate  
**Purpose:** Kubernetes Practical Classroom Demonstration

---

# TOPICS COVERED

1. Kubernetes Services – ClusterIP, NodePort, LoadBalancer
2. ConfigMaps
3. Secrets
4. Liveness and Readiness Probes
5. Init Containers
6. Resource Requests and Limits
7. Namespaces
8. Persistent Volumes and Persistent Volume Claims
9. StatefulSets
10. DaemonSets

---

# 1. KUBERNETES SERVICES

## 1.1 EXAMPLE OF CLUSTERIP SERVICE

**Concept:** ClusterIP is the default Kubernetes Service type. It exposes an application internally within the Kubernetes cluster.

### STEP 1: CREATE DEPLOYMENT

**File: nginx-deployment.yaml**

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
          image: nginx:1.27
          ports:
            - containerPort: 80
```

Apply:

```bash
kubectl apply -f nginx-deployment.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get pods
```

### STEP 2: CREATE CLUSTERIP SERVICE

**File: clusterip-service.yaml**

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
    - name: http
      port: 80
      targetPort: 80
      protocol: TCP
```

Apply:

```bash
kubectl apply -f clusterip-service.yaml
```

Verify:

```bash
kubectl get services
kubectl describe service nginx-clusterip
kubectl get endpointslices
```

Test application from inside the cluster:

```bash
kubectl run test-client --image=curlimages/curl:latest -it --rm --restart=Never -- curl http://nginx-clusterip
```

**Explanation:**

- type: ClusterIP – Internal communication.
- selector – Selects matching Pods using labels.
- port – Service port.
- targetPort – Container application port.

**Real-time example:** Backend microservices communicating with each other inside Kubernetes.

---

## 1.2 EXAMPLE OF NODEPORT SERVICE

**Concept:** NodePort exposes an application through a port on the Kubernetes nodes.

**File: nodeport-service.yaml**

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
    - name: http
      port: 80
      targetPort: 80
      nodePort: 30080
      protocol: TCP
```

Apply:

```bash
kubectl apply -f nodeport-service.yaml
```

Verify:

```bash
kubectl get services
kubectl describe service nginx-nodeport
```

Get Minikube IP:

```bash
minikube ip
```

Access application:

```bash
curl http://$(minikube ip):30080
```

Alternative:

```bash
minikube service nginx-nodeport
```

**Explanation:**

- port: 80 – Service port.
- targetPort: 80 – Container port.
- nodePort: 30080 – Node access port.
- Default NodePort range: 30000–32767.

**Real-time example:** Accessing applications using node IP and port.

---

## 1.3 EXAMPLE OF LOADBALANCER SERVICE

**Concept:** LoadBalancer exposes an application through an external load balancer provided by a cloud provider.

**File: loadbalancer-service.yaml**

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
    - name: http
      port: 80
      targetPort: 80
      protocol: TCP
```

Apply:

```bash
kubectl apply -f loadbalancer-service.yaml
```

Verify:

```bash
kubectl get services
kubectl describe service nginx-loadbalancer
```

### MINIKUBE LOADBALANCER DEMO

Open another terminal:

```bash
minikube tunnel
```

Keep the terminal running.

In the original terminal:

```bash
kubectl get services
```

Access the external IP:

```bash
curl http://<EXTERNAL-IP>
```

**Explanation:**

- LoadBalancer requests an external load balancer.
- AWS, Azure and GCP support cloud load balancer integrations.
- Minikube tunnel provides local LoadBalancer access for demonstration.
- On AWS EKS, the AWS Load Balancer Controller is commonly used for ALB-based Ingress.

### DIFFERENCE BETWEEN SERVICES

| Service | Purpose |
|---|---|
| ClusterIP | Internal communication |
| NodePort | Access using node IP and port |
| LoadBalancer | External load balancer |

---

# 2. CONFIGMAPS

## 2.1 EXAMPLE OF CONFIGMAP

**Concept:** ConfigMap stores non-sensitive application configuration separately from the application image.

### STEP 1: CREATE CONFIGMAP

**File: configmap.yaml**

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: app-config

data:
  APP_NAME: "DevOpsFactory"
  APP_ENV: "development"
  APP
