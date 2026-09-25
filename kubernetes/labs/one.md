# Lab 1 — Deploy Hotstar Application on Local Minikube

## 1. Lab Overview

In this lab, we deploy a Java/Tomcat-based Hotstar application into a **local Kubernetes cluster using Minikube**.

We will use:

* Docker Hub image
* Kubernetes Deployment
* Kubernetes Service
* Minikube
* kubectl
* Port forwarding
* Browser access

### Application Image

```text
dockerperala/hotstar
```

### Application Port

```text
8080
```

### Application Context Path

```text
/hotstar/
```

### Kubernetes Resources

```text
Deployment  →  hotstar-deployment
Service     →  hotstar-service
```

---

# 2. What We Are Building

The final architecture looks like this:

```text
                         Docker Hub
                            |
                            | dockerperala/hotstar
                            ↓
                  Kubernetes Deployment
                   hotstar-deployment
                            |
                 replicas: 2
                    /             \
                   /               \
                  ↓                 ↓
        ┌─────────────────┐   ┌─────────────────┐
        │   Hotstar Pod   │   │   Hotstar Pod   │
        │                 │   │                 │
        │ Tomcat :8080    │   │ Tomcat :8080    │
        │ /hotstar/       │   │ /hotstar/       │
        └────────┬────────┘   └────────┬────────┘
                 \                     /
                  \                   /
                   └───────┬─────────┘
                           ↓
                  hotstar-service
                       :8080
                           |
                           ↓
                       NodePort
                       :30080
                           |
                           ↓
                  Kubernetes / Minikube
```

For our browser testing, we additionally used:

```text
Windows Browser
      |
      | localhost:8080
      ↓
     WSL
      |
      | kubectl port-forward
      ↓
hotstar-service:8080
      |
      ↓
Hotstar Pod:8080
      |
      ↓
Tomcat
      |
      ↓
/hotstar/
```

---

# 3. Why Do We Need Deployment?

A Pod can run our application, but in real Kubernetes usage we normally don't create individual application Pods manually.

A Deployment manages the Pods for us.

Our Deployment is configured with:

```yaml
replicas: 2
```

That means Kubernetes maintains **two Hotstar Pods**.

If one Pod fails, the Deployment can create another Pod.

### Simple trainer explanation

Tell students:

> "Deployment is responsible for maintaining the required number of application Pods."

For our lab:

```text
Desired Pods = 2

Pod 1 → Running
Pod 2 → Running
```

---

# 4. Why Do We Need a Service?

Pods are temporary.

Pod IP addresses can change when Pods are recreated.

Therefore, clients should not directly depend on Pod IP addresses.

A Kubernetes Service provides a stable way to reach the application Pods.

Our Service:

```text
hotstar-service
```

selects Pods using:

```yaml
selector:
  app: hotstar
```

Our Pods have:

```yaml
labels:
  app: hotstar
```

Therefore:

```text
Service selector
      |
      ↓
app: hotstar
      |
      ↓
Hotstar Pods
```

---

# 5. Lab Prerequisites

Make sure the following are installed:

```bash
minikube version
kubectl version --client
docker --version
```

Start Minikube:

```bash
minikube start
```

Check the cluster:

```bash
kubectl get nodes
```

Expected:

```text
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   ...   ...
```

---

# 6. Create Lab Directory

Create the lab directory:

```bash
mkdir -p ~/k8s/lab
```

Move into it:

```bash
cd ~/k8s/lab
```

Check:

```bash
pwd
```

Expected:

```text
/home/<username>/k8s/lab
```

> Important: Do not type the `$` symbol shown in Linux examples.
> `$` represents the shell prompt.

Correct:

```bash
cd ~/k8s/lab
```

Incorrect:

```bash
cd ~/k8s/lab$
```

---

# 7. Create Deployment YAML

Create:

```text
deployment.yaml
```

Command:

```bash
vi deployment.yaml
```

Add:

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

---

# 8. Deployment YAML Explanation

## apiVersion

```yaml
apiVersion: apps/v1
```

Tells Kubernetes which API version is being used.

For Deployment, we use:

```text
apps/v1
```

---

## kind

```yaml
kind: Deployment
```

Tells Kubernetes that this YAML creates a Deployment.

---

## metadata

```yaml
metadata:
  name: hotstar-deployment
```

The Deployment name is:

```text
hotstar-deployment
```

We use this name with kubectl commands.

Example:

```bash
kubectl get deployment hotstar-deployment
```

---

## replicas

```yaml
replicas: 2
```

Kubernetes should maintain two Pods.

```text
Deployment
    |
    +---- Pod 1
    |
    +---- Pod 2
```

---

## selector

```yaml
selector:
  matchLabels:
    app: hotstar
```

The Deployment manages Pods having:

```text
app=hotstar
```

---

## Pod labels

```yaml
labels:
  app: hotstar
```

This label is extremely important.

Our Service will later use the same label.

```text
Deployment
     |
     ↓
app=hotstar
     |
     ↓
Pods
```

---

## Container name

```yaml
name: hotstar-container
```

Name of the container inside the Pod.

---

## Docker image

```yaml
image: dockerperala/hotstar
```

Kubernetes pulls the application image from Docker Hub.

---

## Container port

```yaml
containerPort: 8080
```

Our Tomcat application listens on port:

```text
8080
```

Important:

> `containerPort` does not expose the application outside the Pod by itself.

We need a Service for Kubernetes networking.

---

# 9. Create Deployment

Run:

```bash
kubectl apply -f deployment.yaml
```

Expected:

```text
deployment.apps/hotstar-deployment created
```

---

# 10. Verify Deployment

Run:

```bash
kubectl get deployments
```

Expected:

```text
NAME                  READY   UP-TO-DATE   AVAILABLE
hotstar-deployment    2/2     2            2
```

Check Pods:

```bash
kubectl get pods
```

Expected:

```text
NAME                                      READY   STATUS
hotstar-deployment-xxxxxxxxxx-xxxxx       1/1     Running
hotstar-deployment-xxxxxxxxxx-xxxxx       1/1     Running
```

The exact Pod names will be different.

---

# 11. Check Pod Logs

Get application logs:

```bash
kubectl logs deployment/hotstar-deployment
```

Our application showed:

```text
Apache Tomcat/9.0.122
```

and:

```text
Starting ProtocolHandler ["http-nio-8080"]
```

and:

```text
Deploying web application archive
[/usr/local/tomcat/webapps/hotstar.war]
```

and:

```text
Deployment of web application archive
[/usr/local/tomcat/webapps/hotstar.war] has finished
```

and:

```text
Server startup in [13540] milliseconds
```

This confirmed:

```text
Tomcat started
      ↓
Port 8080 listening
      ↓
hotstar.war deployed
      ↓
Application started
```

---

# 12. Create Service YAML

Create:

```text
service.yaml
```

Command:

```bash
vi service.yaml
```

Add:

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

---

# 13. Service YAML Explanation

## apiVersion

```yaml
apiVersion: v1
```

Services use:

```text
v1
```

---

## kind

```yaml
kind: Service
```

Tells Kubernetes that we are creating a Service.

---

## Service name

```yaml
metadata:
  name: hotstar-service
```

Service name:

```text
hotstar-service
```

---

# 14. Service Selector

```yaml
selector:
  app: hotstar
```

This tells Kubernetes:

> Send traffic to Pods having the label `app=hotstar`.

Our Deployment creates Pods with:

```yaml
labels:
  app: hotstar
```

Therefore:

```text
hotstar-service
      |
      | selector: app=hotstar
      ↓
┌───────────────┐
│ Hotstar Pod 1 │
└───────────────┘

┌───────────────┐
│ Hotstar Pod 2 │
└───────────────┘
```

---

# 15. Understand Service Ports

Our configuration:

```yaml
ports:
  - port: 8080
    targetPort: 8080
    nodePort: 30080
```

There are three important ports.

## port

```yaml
port: 8080
```

The port exposed by the Kubernetes Service.

---

## targetPort

```yaml
targetPort: 8080
```

The port where the application is running inside the Pod.

Our Tomcat application listens on:

```text
8080
```

---

## nodePort

```yaml
nodePort: 30080
```

The Service is exposed through NodePort:

```text
30080
```

So conceptually:

```text
Client
  |
  ↓
NodePort :30080
  |
  ↓
Service :8080
  |
  ↓
Pod :8080
  |
  ↓
Tomcat
```

---

# 16. Create Service

Run:

```bash
kubectl apply -f service.yaml
```

Expected:

```text
service/hotstar-service created
```

---

# 17. Verify Service

Run:

```bash
kubectl get services
```

Expected similar output:

```text
NAME              TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)
hotstar-service   NodePort   10.x.x.x        <none>        8080:30080/TCP
```

The important part:

```text
8080:30080/TCP
```

means:

```text
Service Port = 8080
NodePort      = 30080
```

---

# 18. Verify Service Endpoints

Run:

```bash
kubectl get endpoints hotstar-service
```

We got:

```text
NAME              ENDPOINTS
hotstar-service   10.244.0.14:8080,10.244.0.15:8080
```

This is very important.

It proves that the Service found the two Hotstar Pods.

Flow:

```text
hotstar-service
       |
       ↓
selector: app=hotstar
       |
       ↓
10.244.0.14:8080
10.244.0.15:8080
```

Modern Kubernetes also provides EndpointSlice:

```bash
kubectl get endpointslice \
  -l kubernetes.io/service-name=hotstar-service
```

---

# 19. Error We Got — NodePort Already Allocated

When we first created the Service, we received:

```text
The Service "hotstar-service" is invalid:
spec.ports[0].nodePort: Invalid value: 30080:
provided port is already allocated
```

## Why did this happen?

Another Service was already using:

```text
NodePort 30080
```

We checked:

```bash
kubectl get services -A
```

We found:

```text
nginx-service   NodePort   80:30080/TCP
```

Therefore:

```text
nginx-service
      |
      ↓
NodePort 30080
```

was already using the port.

Kubernetes does not allow two NodePort Services to use the same NodePort.

---

# 20. How We Solved the NodePort Error

We deleted the old Service:

```bash
kubectl delete service nginx-service
```

Expected:

```text
service "nginx-service" deleted
```

Then we created Hotstar Service again:

```bash
kubectl apply -f service.yaml
```

This time:

```text
service/hotstar-service created
```

### Important Lesson

Before choosing a fixed NodePort, check existing Services:

```bash
kubectl get services -A
```

If `30080` is already used, either:

1. Choose another NodePort, or
2. Delete the old Service if it is no longer required.

---

# 21. First Application Test — Root URL

We initially tested:

```bash
kubectl exec -it <hotstar-pod> -- \
curl -I http://localhost:8080
```

Result:

```text
HTTP/1.1 404
```

At first this looked like an application problem.

But the Tomcat logs showed:

```text
Deploying web application archive
[/usr/local/tomcat/webapps/hotstar.war]
```

This gave us an important clue.

The WAR file was named:

```text
hotstar.war
```

Therefore the Tomcat application context was:

```text
/hotstar/
```

---

# 22. Correct Application URL

We tested:

```bash
kubectl exec -it <hotstar-pod> -- \
curl -I http://localhost:8080/hotstar/
```

Result:

```text
HTTP/1.1 200
```

This proved the application itself was working.

### Important Lesson

A:

```text
404
```

does not automatically mean:

> "Application is down."

Always check the correct application context path.

For this application:

```text
/
```

returned:

```text
404
```

while:

```text
/hotstar/
```

returned:

```text
200
```

---

# 23. Second Test — Local WSL Port 8080

We also tried:

```bash
wget -S -O - http://localhost:8080
```

from the WSL host.

It returned:

```text
Connection refused
```

## Why?

Because:

```text
localhost:8080
```

on WSL means:

```text
WSL machine itself
```

It does **not** automatically mean:

```text
Hotstar Pod :8080
```

The application was listening inside the Kubernetes Pod, not directly on the WSL host.

Therefore this was expected.

---

# 24. Port Forwarding

To make the Kubernetes Service accessible through our local machine, we used:

```bash
kubectl port-forward service/hotstar-service 8080:8080
```

Output:

```text
Forwarding from 127.0.0.1:8080 -> 8080
Forwarding from [::1]:8080 -> 8080
```

This means:

```text
Local machine :8080
       |
       ↓
kubectl port-forward
       |
       ↓
hotstar-service :8080
       |
       ↓
Hotstar Pod :8080
```

---

# 25. Important Port-Forward Rule

The terminal running:

```bash
kubectl port-forward service/hotstar-service 8080:8080
```

must remain open.

Do not press:

```text
CTRL+C
```

while you want to use the port-forward.

If you stop the command, the forwarding stops.

---

# 26. Test Through Port Forward

Open a **second terminal**.

Run:

```bash
curl -I http://127.0.0.1:8080/hotstar/
```

We received:

```text
HTTP/1.1 200
```

This proved:

```text
Local WSL
   ↓
localhost:8080
   ↓
kubectl port-forward
   ↓
hotstar-service
   ↓
Hotstar Pod
   ↓
Tomcat
   ↓
/hotstar/
   ↓
HTTP 200
```

---

# 27. Access From Windows Browser

Because our Minikube uses the Docker driver on WSL, we used port forwarding for reliable local browser access.

Keep this command running:

```bash
kubectl port-forward service/hotstar-service 8080:8080
```

Then open Windows Chrome/Edge.

Use:

```text
http://localhost:8080/hotstar/
```

or:

```text
http://127.0.0.1:8080/hotstar/
```

Our application successfully opened in the Windows browser.

---

# 28. Why We Used Port Forwarding

Port forwarding is especially useful during local development and learning.

It gives us a simple path:

```text
Windows Browser
      |
      | localhost:8080
      ↓
WSL
      |
      ↓
kubectl port-forward
      |
      ↓
Kubernetes Service
      |
      ↓
Pod
      |
      ↓
Tomcat
```

It avoids having to troubleshoot external network access while we are learning the Kubernetes application flow.

---

# 29. NodePort vs Port Forward

These are different concepts.

### NodePort

Our YAML contains:

```yaml
nodePort: 30080
```

This exposes the Service through a Kubernetes node port.

Conceptually:

```text
Node :30080
      ↓
Service :8080
      ↓
Pod :8080
```

### Port Forward

Our command:

```bash
kubectl port-forward service/hotstar-service 8080:8080
```

creates a temporary local tunnel:

```text
localhost:8080
      ↓
Service:8080
      ↓
Pod:8080
```

### Important

The port:

```text
36239
```

that Minikube previously displayed with:

```bash
minikube service hotstar-service --url
```

was a **local tunnel port generated by Minikube**.

It was NOT our Kubernetes NodePort.

Our Kubernetes NodePort remained:

```text
30080
```

---

# 30. Minikube Service URL

Another way to expose a NodePort Service locally is:

```bash
minikube service hotstar-service --url
```

With the Docker driver on Linux/WSL, Minikube may display something like:

```text
http://127.0.0.1:36239
```

and display a message indicating that the terminal needs to remain open.

This is normal.

The generated:

```text
36239
```

is different from:

```text
30080
```

Do not change the Service YAML to:

```yaml
nodePort: 36239
```

just because Minikube printed that URL.

---

# 31. Complete Troubleshooting Flow

When the application does not open, don't immediately change YAML.

Troubleshoot layer by layer.

## Step 1 — Check Minikube

```bash
minikube status
```

---

## Step 2 — Check Nodes

```bash
kubectl get nodes
```

Expected:

```text
Ready
```

---

## Step 3 — Check Deployment

```bash
kubectl get deployment hotstar-deployment
```

---

## Step 4 — Check Pods

```bash
kubectl get pods
```

Expected:

```text
Running
```

---

## Step 5 — Check Logs

```bash
kubectl logs deployment/hotstar-deployment
```

Look for:

```text
Tomcat started
```

and:

```text
Starting ProtocolHandler ["http-nio-8080"]
```

---

## Step 6 — Test Application Inside Pod

First get Pod name:

```bash
kubectl get pods
```

Then:

```bash
kubectl exec -it <pod-name> -- \
curl -I http://localhost:8080/hotstar/
```

Expected:

```text
HTTP/1.1 200
```

If this works, the application is running.

---

## Step 7 — Check Service

```bash
kubectl get service hotstar-service
```

---

## Step 8 — Check Endpoints

```bash
kubectl get endpoints hotstar-service
```

Expected:

```text
10.x.x.x:8080
10.x.x.x:8080
```

If endpoints are empty:

```text
Service
   ↓
No Pods found
```

Check the labels and selector.

---

## Step 9 — Port Forward

```bash
kubectl port-forward service/hotstar-service 8080:8080
```

Keep this terminal open.

---

## Step 10 — Test Locally

From another terminal:

```bash
curl -I http://127.0.0.1:8080/hotstar/
```

Expected:

```text
HTTP/1.1 200
```

---

## Step 11 — Browser

Open:

```text
http://localhost:8080/hotstar/
```

---

# 32. Complete Application Flow

The final working flow from our lab was:

```text
                    ┌─────────────────────┐
                    │     Docker Hub      │
                    │                     │
                    │ dockerperala/       │
                    │ hotstar             │
                    └──────────┬──────────┘
                               │
                               ↓
                    ┌─────────────────────┐
                    │     Deployment      │
                    │ hotstar-deployment  │
                    │                     │
                    │ replicas: 2         │
                    └──────────┬──────────┘
                               │
                    ┌──────────┴──────────┐
                    ↓                     ↓
          ┌─────────────────┐   ┌─────────────────┐
          │    Pod 1        │   │    Pod 2        │
          │                 │   │                 │
          │ Tomcat :8080    │   │ Tomcat :8080    │
          │ hotstar.war     │   │ hotstar.war     │
          └────────┬────────┘   └────────┬────────┘
                   │                     │
                   └──────────┬──────────┘
                              ↓
                    ┌─────────────────────┐
                    │       Service       │
                    │  hotstar-service    │
                    │                     │
                    │      :8080         │
                    └──────────┬──────────┘
                               │
                               ↓
                    ┌─────────────────────┐
                    │      NodePort       │
                    │       :30080        │
                    └─────────────────────┘
```

For our browser test:

```text
┌───────────────────────┐
│ Windows Chrome / Edge │
└───────────┬───────────┘
            │
            │ localhost:8080
            ↓
┌───────────────────────┐
│         WSL           │
└───────────┬───────────┘
            │
            ↓
┌───────────────────────┐
│ kubectl port-forward  │
│       :8080           │
└───────────┬───────────┘
            │
            ↓
┌───────────────────────┐
│   hotstar-service     │
│        :8080          │
└───────────┬───────────┘
            │
            ↓
┌───────────────────────┐
│      Hotstar Pod      │
│        :8080          │
└───────────┬───────────┘
            │
            ↓
┌───────────────────────┐
│        Tomcat         │
│     /hotstar/         │
└───────────┬───────────┘
            │
            ↓
       HTTP 200
```

---

# 33. Files Created in This Lab

Our lab directory:

```text
~/k8s/lab/
```

contains:

```text
lab/
├── deployment.yaml
└── service.yaml
```

---

# 34. Final Deployment YAML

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

---

# 35. Final Service YAML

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

---

# 36. Quick Start — Future Reuse

If you open this README in the future and want to deploy the same application again, follow these steps.

## Start Minikube

```bash
minikube start
```

## Go to lab directory

```bash
cd ~/k8s/lab
```

## Apply Deployment

```bash
kubectl apply -f deployment.yaml
```

## Apply Service

```bash
kubectl apply -f service.yaml
```

## Verify

```bash
kubectl get pods
kubectl get deployment
kubectl get service
kubectl get endpoints hotstar-service
```

Wait until Pods show:

```text
Running
```

Then check:

```bash
kubectl logs deployment/hotstar-deployment
```

Test application:

```bash
kubectl exec -it <pod-name> -- \
curl -I http://localhost:8080/hotstar/
```

Expected:

```text
HTTP/1.1 200
```

Start port forwarding:

```bash
kubectl port-forward service/hotstar-service 8080:8080
```

Keep that terminal open.

From another terminal:

```bash
curl -I http://127.0.0.1:8080/hotstar/
```

Expected:

```text
HTTP/1.1 200
```

Then open the Windows browser:

```text
http://localhost:8080/hotstar/
```

---

# 37. Cleanup

When the lab is finished:

```bash
kubectl delete -f service.yaml
```

Then:

```bash
kubectl delete -f deployment.yaml
```

Verify:

```bash
kubectl get pods
kubectl get services
kubectl get deployments
```

If you want to stop Minikube:

```bash
minikube stop
```

To completely delete the local Minikube cluster:

```bash
minikube delete
```

> `minikube stop` stops the cluster but keeps it.
>
> `minikube delete` removes the Minikube cluster.

---

# 38. Important Lessons From Lab 1

### Lesson 1 — Deployment creates and manages Pods

```text
Deployment → Pods
```

### Lesson 2 — Labels and selectors connect Kubernetes resources

```text
Pod label:
app=hotstar

Service selector:
app=hotstar
```

They must match.

### Lesson 3 — containerPort does not expose the application externally

```text
containerPort: 8080
```

only documents/configures the container port.

A Service is needed for Kubernetes networking.

### Lesson 4 — Service provides stable networking

```text
Service → Pods
```

The Service can continue working even when individual Pods are recreated.

### Lesson 5 — NodePort must be unique

We received:

```text
provided port is already allocated
```

because another Service was already using:

```text
30080
```

### Lesson 6 — 404 does not always mean application failure

We discovered:

```text
/
```

returned:

```text
404
```

while:

```text
/hotstar/
```

returned:

```text
200
```

because the WAR was:

```text
hotstar.war
```

### Lesson 7 — Port forwarding is temporary

```bash
kubectl port-forward service/hotstar-service 8080:8080
```

works only while the command is running.

### Lesson 8 — Troubleshoot layer by layer

Always follow:

```text
Minikube
   ↓
Node
   ↓
Deployment
   ↓
Pod
   ↓
Application
   ↓
Service
   ↓
Endpoints
   ↓
Port Forward / NodePort
   ↓
Browser
```

---

# 39. Lab 1 Final Status

```text
✅ Minikube running
✅ Docker Hub image pulled
✅ Deployment created
✅ 2 replicas running
✅ Tomcat started
✅ hotstar.war deployed
✅ Application listening on 8080
✅ Service created
✅ NodePort configured
✅ Service selector working
✅ Endpoints populated
✅ Application context identified as /hotstar/
✅ Port forwarding tested
✅ Windows browser access tested
✅ HTTP 200 confirmed
```

## Final Browser URL

```text
http://localhost:8080/hotstar/
```

---

# 40. One-Minute Trainer Explanation

When teaching this lab to students, explain it like this:

> "We have a Hotstar application available as a Docker image on Docker Hub. Kubernetes cannot directly manage the Docker image, so we create a Deployment. The Deployment creates two Pods. Each Pod runs our Tomcat application on port 8080.
>
> Pods are temporary, so we create a Service. The Service uses the `app=hotstar` selector to find our Pods and provides stable networking.
>
> We configured the Service as NodePort with port 30080.
>
> During troubleshooting, we found that port 30080 was already being used by the nginx Service, so Kubernetes rejected our Service. We deleted the old nginx Service and created Hotstar Service successfully.
>
> When we tested `/`, Tomcat returned 404. We checked the logs and found that the application was deployed as `hotstar.war`, so the correct context path was `/hotstar/`. Testing `/hotstar/` returned HTTP 200.
>
> Because we are running Minikube with the Docker driver on WSL, we used `kubectl port-forward` to make the Service available locally. Then we accessed `http://localhost:8080/hotstar/` from the Windows browser.
>
> So our complete flow is Docker Hub → Deployment → Pods → Service → Port Forward → Browser."

---

# Lab 1 Complete

**Application:** Hotstar

**Image:** `dockerperala/hotstar`

**Replicas:** `2`

**Container/Tomcat Port:** `8080`

**Service Port:** `8080`

**NodePort:** `30080`

**Application Context:** `/hotstar/`

**Local Browser URL:**

```text
http://localhost:8080/hotstar/
```

**Port Forward Command:**

```bash
kubectl port-forward service/hotstar-service 8080:8080
```

**Validation:**

```text
HTTP/1.1 200 ✅
```

**Status: LAB 1 SUCCESSFULLY COMPLETED ✅**
