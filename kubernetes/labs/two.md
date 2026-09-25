# Lab 2 — Deploy Hotstar Application on AWS EKS

## 1. Lab Overview

In Lab 1, we deployed the Hotstar application on a local Kubernetes cluster using **Minikube**.

In this lab, we will deploy the **same Hotstar application** on a real **AWS EKS cluster**.

We will use:

* AWS EKS
* AWS IAM
* AWS VPC
* Kubernetes
* kubectl
* Docker Hub
* Kubernetes Deployment
* Kubernetes Service
* AWS Load Balancer
* Browser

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
Deployment → hotstar-deployment
Service    → hotstar-service
```

---

# 2. What Is Different From Lab 1?

In Lab 1:

```text
Developer Laptop
      |
      ↓
Minikube
      |
      ↓
Hotstar Pods
```

In this lab:

```text
Internet
    |
    ↓
AWS Load Balancer
    |
    ↓
AWS EKS
    |
    ↓
Hotstar Pods
```

This is the major difference.

### Minikube

We used:

```yaml
type: NodePort
```

and local:

```bash
kubectl port-forward
```

### AWS EKS

We will use:

```yaml
type: LoadBalancer
```

AWS will provision an external load balancer for the Kubernetes Service.

Therefore, we don't need `kubectl port-forward` for normal browser access.

---

# 3. Final AWS Architecture

```text
                         Internet
                            |
                            |
                            ↓
                ┌──────────────────────┐
                │    AWS Load Balancer  │
                │                      │
                │  External Endpoint   │
                └──────────┬───────────┘
                           |
                           ↓
                ┌──────────────────────┐
                │      AWS EKS         │
                │     Kubernetes       │
                │       Cluster        │
                └──────────┬───────────┘
                           |
                    Kubernetes Service
                    hotstar-service
                       Port 8080
                           |
              ┌────────────┴────────────┐
              ↓                         ↓
    ┌─────────────────┐       ┌─────────────────┐
    │   Hotstar Pod   │       │   Hotstar Pod   │
    │                 │       │                 │
    │ Tomcat :8080    │       │ Tomcat :8080    │
    │ /hotstar/       │       │ /hotstar/       │
    └─────────────────┘       └─────────────────┘
```

---

# 4. Complete Application Flow

```text
Docker Hub
    |
    | dockerperala/hotstar
    ↓
EKS Deployment
    |
    | replicas: 2
    ↓
┌─────────────────┐     ┌─────────────────┐
│   Hotstar Pod   │     │   Hotstar Pod   │
│                 │     │                 │
│ Tomcat :8080    │     │ Tomcat :8080    │
│ /hotstar/       │     │ /hotstar/       │
└────────┬────────┘     └────────┬────────┘
         \                       /
          \                     /
           └─────────┬─────────┘
                     ↓
              Kubernetes Service
               hotstar-service
                    :8080
                     |
                     ↓
              AWS Load Balancer
                     |
                     ↓
                  Internet
                     |
                     ↓
              Browser
```

---

# 5. AWS EKS Architecture

A typical EKS architecture looks like:

```text
                         AWS Cloud
                            |
             ┌──────────────┴──────────────┐
             |                             |
             ↓                             ↓
          VPC                           IAM
             |                             |
       ┌─────┴─────┐                       |
       |           |                       |
       ↓           ↓                       |
   Public       Private                    |
   Subnets      Subnets                    |
                   |                       |
                   ↓                       |
              EKS Nodes                    |
                   |                       |
                   ↓                       |
              EKS Cluster                  |
                   |                       |
                   ↓                       |
             Hotstar Pods <────────────────┘
```

For a production-style EKS setup, worker nodes are normally placed in private subnets and public load balancers are placed in public subnets.

---

# 6. Prerequisites

Install/configure:

```bash
aws --version
kubectl version --client
eksctl version
```

You should also have:

```text
AWS Account
AWS CLI
AWS credentials
kubectl
eksctl
```

---

# 7. Configure AWS CLI

Check AWS CLI:

```bash
aws --version
```

Configure credentials:

```bash
aws configure
```

Provide:

```text
AWS Access Key ID
AWS Secret Access Key
Default region
Output format
```

For this lab we can use:

```text
ap-south-1
```

Verify:

```bash
aws sts get-caller-identity
```

Expected output contains:

```text
Account
Arn
UserId
```

This confirms that your AWS CLI can communicate with AWS.

---

# 8. Set AWS Region

Set the region:

```bash
export AWS_REGION=ap-south-1
```

Verify:

```bash
echo $AWS_REGION
```

Expected:

```text
ap-south-1
```

---

# 9. Create Lab Directory

Create:

```bash
mkdir -p ~/k8s/eks-hotstar-lab
```

Move into it:

```bash
cd ~/k8s/eks-hotstar-lab
```

Verify:

```bash
pwd
```

---

# 10. Create EKS Cluster

For a learning lab, `eksctl` provides a simple way to create EKS.

Example:

```bash
eksctl create cluster \
  --name hotstar-eks \
  --region ap-south-1 \
  --nodes 2 \
  --node-type t3.medium
```

This creates AWS infrastructure required for the EKS cluster.

Depending on your `eksctl` version and AWS environment, the exact resources and defaults may vary.

---

# 11. What Happens During EKS Creation?

Conceptually:

```text
eksctl
   |
   ↓
AWS VPC
   |
   ↓
Subnets
   |
   ↓
Security Groups
   |
   ↓
IAM Roles
   |
   ↓
EKS Control Plane
   |
   ↓
Worker Nodes
```

EKS manages the Kubernetes control plane.

Your worker nodes run the application workloads.

---

# 12. Verify EKS Cluster

Run:

```bash
aws eks list-clusters --region ap-south-1
```

Expected:

```text
hotstar-eks
```

Check cluster:

```bash
aws eks describe-cluster \
  --name hotstar-eks \
  --region ap-south-1
```

---

# 13. Configure kubectl

Run:

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name hotstar-eks
```

Expected:

```text
Added new context ...
```

This configures your local `kubectl` to communicate with EKS.

---

# 14. Verify Kubernetes Connection

Run:

```bash
kubectl get nodes
```

Expected:

```text
NAME                         STATUS   ROLES
ip-xxx-xxx-xxx-xxx...        Ready    <none>
ip-xxx-xxx-xxx-xxx...        Ready    <none>
```

The nodes should show:

```text
Ready
```

---

# 15. Check Current Kubernetes Context

Run:

```bash
kubectl config current-context
```

You should see an EKS context similar to:

```text
arn:aws:eks:ap-south-1:ACCOUNT_ID:cluster/hotstar-eks
```

This is important.

Before applying Kubernetes YAML, always make sure you are connected to the correct cluster.

---

# 16. Important Safety Check

Before running:

```bash
kubectl apply
```

always run:

```bash
kubectl config current-context
```

For this lab, confirm that the context points to:

```text
hotstar-eks
```

Why?

Because `kubectl` sends commands to whatever cluster is currently configured.

You don't want to accidentally deploy to another cluster.

---

# 17. Deployment YAML

Create:

```text
deployment.yaml
```

Use:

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

# 18. Deployment YAML Explanation

This is intentionally the same Deployment YAML used in Lab 1.

```yaml
replicas: 2
```

means:

```text
Deployment
   |
   +---- Hotstar Pod 1
   |
   +---- Hotstar Pod 2
```

The Pods have:

```yaml
labels:
  app: hotstar
```

The Deployment selector:

```yaml
selector:
  matchLabels:
    app: hotstar
```

matches those Pods.

The container uses:

```yaml
image: dockerperala/hotstar
```

and the application listens on:

```text
8080
```

---

# 19. Apply Deployment

Run:

```bash
kubectl apply -f deployment.yaml
```

Expected:

```text
deployment.apps/hotstar-deployment created
```

---

# 20. Verify Deployment

Run:

```bash
kubectl get deployments
```

Expected:

```text
NAME                 READY   UP-TO-DATE   AVAILABLE
hotstar-deployment   2/2     2            2
```

---

# 21. Check Pods

Run:

```bash
kubectl get pods -o wide
```

Expected:

```text
NAME                                  READY   STATUS    IP
hotstar-deployment-xxxxxxxxxx-xxxxx   1/1     Running   10.x.x.x
hotstar-deployment-xxxxxxxxxx-xxxxx   1/1     Running   10.x.x.x
```

Wait until both Pods show:

```text
Running
```

---

# 22. Check Application Logs

Run:

```bash
kubectl logs deployment/hotstar-deployment
```

Look for:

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

This confirms Tomcat has started and the WAR has been deployed.

---

# 23. Test Application Inside Pod

Get the Pod name:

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

This proves:

```text
Pod
 ↓
Tomcat
 ↓
Port 8080
 ↓
Hotstar application
 ↓
HTTP 200
```

---

# 24. Important Application Context Path

Do not test only:

```text
http://localhost:8080/
```

Our application is deployed as:

```text
hotstar.war
```

Therefore the application context is:

```text
/hotstar/
```

Correct:

```text
http://localhost:8080/hotstar/
```

Inside the Pod:

```bash
curl -I http://localhost:8080/hotstar/
```

Expected:

```text
HTTP/1.1 200
```

---

# 25. Service YAML for AWS EKS

This is where we make an important change from Lab 1.

In Minikube we used:

```yaml
type: NodePort
```

For AWS EKS we use:

```yaml
type: LoadBalancer
```

Create:

```text
service.yaml
```

Use:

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

---

# 26. Service YAML Explanation

## Service type

```yaml
type: LoadBalancer
```

This asks the cloud provider to create an external load balancer for the Service.

In AWS, the Kubernetes cloud integration will provision the required AWS load-balancing resources according to the cluster configuration.

---

## Service port

```yaml
port: 80
```

The external Service listens on port:

```text
80
```

---

## Target port

```yaml
targetPort: 8080
```

The application is still running inside the Pod on:

```text
8080
```

Therefore:

```text
AWS Load Balancer
       |
       ↓
Service :80
       |
       ↓
Pod :8080
```

---

# 27. Why Did We Change NodePort to LoadBalancer?

### Lab 1 — Minikube

```yaml
type: NodePort
```

Flow:

```text
Browser
   ↓
Minikube NodePort
   ↓
Service
   ↓
Pod
```

We additionally used:

```bash
kubectl port-forward
```

for browser access.

### Lab 2 — EKS

```yaml
type: LoadBalancer
```

Flow:

```text
Internet
   ↓
AWS Load Balancer
   ↓
Service
   ↓
Pod
```

This is much closer to a real cloud deployment.

---

# 28. Apply Service

Run:

```bash
kubectl apply -f service.yaml
```

Expected:

```text
service/hotstar-service created
```

---

# 29. Check Service

Run:

```bash
kubectl get service hotstar-service
```

Initially you may see:

```text
NAME              TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)
hotstar-service   LoadBalancer   10.x.x.x        <pending>     80:xxxxx/TCP
```

`EXTERNAL-IP` may initially show:

```text
<pending>
```

This is normal while AWS is provisioning the load balancer.

---

# 30. Wait for AWS Load Balancer

Run:

```bash
kubectl get service hotstar-service -w
```

Wait until the external address appears.

For AWS it may look like a DNS hostname rather than a traditional IP address.

Example format:

```text
xxxxx.ap-south-1.elb.amazonaws.com
```

Do not copy this example literally.

Use the actual value returned by your cluster.

Press:

```text
CTRL+C
```

after the external address appears.

---

# 31. Get Load Balancer Address

Run:

```bash
kubectl get service hotstar-service
```

Or:

```bash
kubectl get service hotstar-service \
  -o wide
```

You should see something similar to:

```text
NAME              TYPE           CLUSTER-IP   EXTERNAL-IP
hotstar-service   LoadBalancer   10.x.x.x     xxxxx.elb.amazonaws.com
```

---

# 32. Get Only the External Address

Run:

```bash
kubectl get service hotstar-service \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

If AWS returns a hostname, save it mentally as:

```text
LOAD_BALANCER_HOSTNAME
```

---

# 33. Test With curl

Run:

```bash
curl -I http://<LOAD_BALANCER_HOSTNAME>/hotstar/
```

Expected:

```text
HTTP/1.1 200
```

The exact headers may vary.

---

# 34. Open From Browser

Open:

```text
http://<LOAD_BALANCER_HOSTNAME>/hotstar/
```

Example format:

```text
http://xxxxx.ap-south-1.elb.amazonaws.com/hotstar/
```

Use your actual AWS Load Balancer hostname.

The Hotstar application should open in the browser.

---

# 35. Final EKS Browser Flow

```text
                  Internet
                     |
                     ↓
        ┌─────────────────────────┐
        │    AWS Load Balancer    │
        │                         │
        │  DNS hostname           │
        └────────────┬────────────┘
                     |
                     ↓
        ┌─────────────────────────┐
        │ Kubernetes Service      │
        │ hotstar-service         │
        │ Port 80                 │
        └────────────┬────────────┘
                     |
              selector:
              app=hotstar
                     |
            ┌────────┴────────┐
            ↓                 ↓
     ┌─────────────┐   ┌─────────────┐
     │ Hotstar Pod │   │ Hotstar Pod │
     │ Tomcat:8080 │   │ Tomcat:8080 │
     └─────────────┘   └─────────────┘
```

---

# 36. Complete EKS Application Flow

```text
Developer
    |
    | kubectl apply
    ↓
AWS EKS
    |
    ↓
Deployment
    |
    ↓
2 Hotstar Pods
    |
    | app=hotstar
    ↓
Service
    |
    | type=LoadBalancer
    ↓
AWS Load Balancer
    |
    ↓
Internet
    |
    ↓
Browser
    |
    ↓
/hotstar/
    |
    ↓
HTTP 200
```

---

# 37. Error Scenario — Service External IP Pending

You may initially see:

```text
EXTERNAL-IP   <pending>
```

Do not immediately delete and recreate the Service.

Check:

```bash
kubectl describe service hotstar-service
```

Look at:

```text
Events
```

Also check:

```bash
kubectl get events --sort-by=.lastTimestamp
```

Check AWS resources and cluster status if provisioning remains pending.

---

# 38. Error Scenario — Application Returns 404

If:

```bash
curl -I http://<LOAD_BALANCER_HOSTNAME>/
```

returns:

```text
404
```

test:

```bash
curl -I http://<LOAD_BALANCER_HOSTNAME>/hotstar/
```

Remember:

```text
/
```

is not necessarily the application URL.

Our application context is:

```text
/hotstar/
```

---

# 39. Error Scenario — Pods Are Not Running

Check:

```bash
kubectl get pods
```

If you see:

```text
Pending
```

or:

```text
CrashLoopBackOff
```

run:

```bash
kubectl describe pod <pod-name>
```

Then:

```bash
kubectl logs <pod-name>
```

---

# 40. Error Scenario — Service Has No Endpoints

Run:

```bash
kubectl get endpoints hotstar-service
```

If you see:

```text
ENDPOINTS
<none>
```

check:

```bash
kubectl get pods --show-labels
```

Our Pods must have:

```text
app=hotstar
```

Service:

```yaml
selector:
  app: hotstar
```

Pod label and Service selector must match.

---

# 41. Important Troubleshooting Flow

When the application does not open:

```text
             Application Not Working
                       |
                       ↓
                Check EKS Nodes
                       |
                       ↓
                Check Deployment
                       |
                       ↓
                  Check Pods
                       |
                       ↓
                Check Pod Logs
                       |
                       ↓
             Test localhost:8080
                inside Pod
                       |
                       ↓
              HTTP 200 expected
                       |
                       ↓
              Check Service
                       |
                       ↓
             Check Endpoints
                       |
                       ↓
          Check LoadBalancer status
                       |
                       ↓
             Check AWS Events
                       |
                       ↓
             Test Load Balancer
                       |
                       ↓
              Browser /hotstar/
```

---

# 42. Commands for Daily Verification

## Cluster

```bash
kubectl get nodes
```

## Deployments

```bash
kubectl get deployments
```

## Pods

```bash
kubectl get pods
```

## Pods with IP

```bash
kubectl get pods -o wide
```

## Services

```bash
kubectl get services
```

## Endpoints

```bash
kubectl get endpoints hotstar-service
```

## Logs

```bash
kubectl logs deployment/hotstar-deployment
```

## Describe Pod

```bash
kubectl describe pod <pod-name>
```

## Describe Service

```bash
kubectl describe service hotstar-service
```

---

# 43. Minikube vs EKS

| Feature         | Minikube Lab           | AWS EKS Lab            |
| --------------- | ---------------------- | ---------------------- |
| Kubernetes      | Minikube               | AWS EKS                |
| Environment     | Local                  | AWS Cloud              |
| Application     | Hotstar                | Hotstar                |
| Image           | `dockerperala/hotstar` | `dockerperala/hotstar` |
| Replicas        | 2                      | 2                      |
| Container Port  | 8080                   | 8080                   |
| Service Type    | NodePort               | LoadBalancer           |
| NodePort        | 30080                  | Not required           |
| Port Forward    | Used                   | Not required           |
| External Access | Local                  | AWS Load Balancer      |
| Browser URL     | localhost              | AWS LB DNS             |
| Infrastructure  | Laptop/WSL             | AWS                    |

---

# 44. Why Port Forwarding Is Not Required in EKS

In Lab 1 we used:

```bash
kubectl port-forward service/hotstar-service 8080:8080
```

because we were working with local Minikube.

In EKS:

```yaml
type: LoadBalancer
```

creates an externally reachable AWS load-balancing path.

Therefore:

```text
Internet
   ↓
AWS Load Balancer
   ↓
Service
   ↓
Pod
```

Port forwarding is useful for debugging in EKS, but it is not required for normal browser access.

You can still use it when debugging:

```bash
kubectl port-forward service/hotstar-service 8080:80
```

Then:

```text
http://localhost:8080/hotstar/
```

But this is a temporary debugging connection, not the normal production access path.

---

# 45. Kubernetes Resource Relationship

```text
Deployment
    |
    | creates/manages
    ↓
Pods
    |
    | labels
    ↓
app=hotstar
    ↑
    |
Service selector
    |
    ↓
Service
    |
    ↓
LoadBalancer
    |
    ↓
Internet
```

Remember:

> Deployment manages Pods.
> Service provides stable networking to Pods.
> LoadBalancer provides external cloud access.

---

# 46. Useful kubectl Commands

### Watch Pods

```bash
kubectl get pods -w
```

### Watch Service

```bash
kubectl get service hotstar-service -w
```

### Watch Deployment

```bash
kubectl get deployment hotstar-deployment -w
```

### Get all resources

```bash
kubectl get all
```

### Get everything in the namespace

```bash
kubectl get all -o wide
```

---

# 47. Validate the Complete Deployment

Run:

```bash
kubectl get nodes
```

Then:

```bash
kubectl get deployment hotstar-deployment
```

Then:

```bash
kubectl get pods -o wide
```

Then:

```bash
kubectl get service hotstar-service
```

Then:

```bash
kubectl get endpoints hotstar-service
```

Then:

```bash
kubectl logs deployment/hotstar-deployment
```

Finally:

```bash
curl -I http://<LOAD_BALANCER_HOSTNAME>/hotstar/
```

Expected:

```text
HTTP/1.1 200
```

Then open:

```text
http://<LOAD_BALANCER_HOSTNAME>/hotstar/
```

in the browser.

---

# 48. Cleanup

This is very important for AWS because AWS resources can cost money.

First delete the Kubernetes Service:

```bash
kubectl delete -f service.yaml
```

This removes the Kubernetes LoadBalancer Service and allows the associated AWS load-balancing resources to be cleaned up according to the cluster's AWS load-balancer integration.

Delete the Deployment:

```bash
kubectl delete -f deployment.yaml
```

Verify:

```bash
kubectl get pods
kubectl get services
kubectl get deployments
```

---

# 49. Delete EKS Cluster

If this is a temporary learning cluster and you no longer need it:

```bash
eksctl delete cluster \
  --name hotstar-eks \
  --region ap-south-1
```

Wait for the deletion to complete.

Verify:

```bash
aws eks list-clusters \
  --region ap-south-1
```

The cluster should no longer appear.

---

# 50. AWS Cost Warning

EKS is an AWS cloud service.

Unlike Minikube, AWS resources can generate charges.

For a learning lab, always clean up resources after completing the exercise.

Check:

```text
EKS
EC2
Load Balancer
Elastic IP
NAT Gateway
EBS
VPC-related resources
```

depending on how your cluster was created.

Do not assume that deleting only the Pods removes all AWS resources.

---

# 51. Complete Lab File Structure

Our directory:

```text
~/k8s/eks-hotstar-lab/
```

contains:

```text
eks-hotstar-lab/
├── deployment.yaml
├── service.yaml
└── README.md
```

---

# 52. Final Deployment YAML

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

# 53. Final EKS Service YAML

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

---

# 54. Quick Start — Future Reuse

If you open this README in the future, follow this sequence.

## Step 1 — Configure AWS

```bash
aws sts get-caller-identity
```

## Step 2 — Connect to EKS

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name hotstar-eks
```

## Step 3 — Verify context

```bash
kubectl config current-context
```

## Step 4 — Check nodes

```bash
kubectl get nodes
```

All nodes should be:

```text
Ready
```

## Step 5 — Go to lab

```bash
cd ~/k8s/eks-hotstar-lab
```

## Step 6 — Deploy application

```bash
kubectl apply -f deployment.yaml
```

## Step 7 — Create LoadBalancer Service

```bash
kubectl apply -f service.yaml
```

## Step 8 — Verify Pods

```bash
kubectl get pods
```

Wait for:

```text
Running
```

## Step 9 — Verify Service

```bash
kubectl get service hotstar-service
```

Wait for the external address.

## Step 10 — Get Load Balancer hostname

```bash
kubectl get service hotstar-service \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

## Step 11 — Test

```bash
curl -I http://<LOAD_BALANCER_HOSTNAME>/hotstar/
```

Expected:

```text
HTTP/1.1 200
```

## Step 12 — Browser

Open:

```text
http://<LOAD_BALANCER_HOSTNAME>/hotstar/
```

---

# 55. Lab 2 — Interview Understanding

### Q1. Why use Deployment?

Deployment manages the desired number of Pods and helps maintain application availability.

---

### Q2. Why use Service?

Pods are temporary and their IP addresses can change. Service provides stable networking and selects Pods using labels.

---

### Q3. Why did we use LoadBalancer in EKS?

Because we want AWS to provide an external load-balancing endpoint for browser/Internet access.

---

### Q4. What is targetPort?

`targetPort` is the port where the application is running inside the Pod.

Our application:

```text
targetPort: 8080
```

---

### Q5. Why is Service port 80 while application port is 8080?

The external Service can listen on port 80 while forwarding traffic to the application's port 8080.

```text
Client
  ↓
Service :80
  ↓
Pod :8080
```

---

### Q6. Why didn't we use NodePort?

EKS can use a cloud LoadBalancer Service to provide external access, so NodePort is not required for this lab.

---

### Q7. Why didn't we use port-forward?

Because the AWS LoadBalancer provides the external access path.

Port forwarding is still useful for debugging.

---

### Q8. What happens if one Pod fails?

The Deployment detects that the desired replica count is not satisfied and Kubernetes works to create/recover a replacement Pod.

---

### Q9. How does Service know which Pods belong to Hotstar?

Using:

```yaml
selector:
  app: hotstar
```

The Pods have:

```yaml
labels:
  app: hotstar
```

---

### Q10. What was the application URL?

```text
/hotstar/
```

because the WAR file was:

```text
hotstar.war
```

---

# 56. Lab 2 — Trainer Explanation

When teaching this lab to students:

> "In Lab 1, we deployed Hotstar on our laptop using Minikube. That was useful for understanding Kubernetes fundamentals.
>
> Now we are moving the same Kubernetes application to AWS EKS.
>
> Our Docker image does not change. Our Deployment also does not change. The major change is how we expose the application.
>
> In Minikube, we used a NodePort Service and port forwarding for browser access.
>
> In EKS, we use a LoadBalancer Service. AWS provides an external load-balancing endpoint. Traffic comes from the Internet to the AWS Load Balancer, then to the Kubernetes Service, and finally to one of our Hotstar Pods.
>
> The Pods still run Tomcat on port 8080. The Service listens on port 80 and forwards traffic to targetPort 8080.
>
> We also learned how to troubleshoot layer by layer: first check the EKS nodes, then Deployment, Pods, application logs, Service, endpoints, LoadBalancer, and finally browser access.
>
> This is the basic path from a Docker image to an application running on a real AWS Kubernetes platform."

---

# 57. Lab 2 Final Architecture

```text
                    ┌─────────────────┐
                    │    Docker Hub   │
                    │                 │
                    │ dockerperala/   │
                    │ hotstar         │
                    └────────┬────────┘
                             |
                             ↓
                    ┌─────────────────┐
                    │   EKS Cluster   │
                    │                 │
                    │   Deployment    │
                    └────────┬────────┘
                             |
                         replicas: 2
                             |
                  ┌──────────┴──────────┐
                  ↓                     ↓
          ┌───────────────┐     ┌───────────────┐
          │  Hotstar Pod  │     │  Hotstar Pod  │
          │               │     │               │
          │ Tomcat :8080  │     │ Tomcat :8080  │
          │ /hotstar/     │     │ /hotstar/     │
          └───────┬───────┘     └───────┬───────┘
                  \                     /
                   \                   /
                    └────────┬────────┘
                             ↓
                    ┌─────────────────┐
                    │ Kubernetes      │
                    │ Service         │
                    │                 │
                    │ LoadBalancer    │
                    │ Port 80         │
                    └────────┬────────┘
                             |
                             ↓
                    ┌─────────────────┐
                    │ AWS Load        │
                    │ Balancer        │
                    └────────┬────────┘
                             |
                             ↓
                         Internet
                             |
                             ↓
                         Browser
                             |
                             ↓
                      /hotstar/
                             |
                             ↓
                          HTTP 200
```

---

# 58. Lab 2 Completion Checklist

```text
☐ AWS CLI configured
☐ AWS identity verified
☐ EKS cluster created
☐ kubectl connected to EKS
☐ EKS nodes Ready
☐ Deployment created
☐ 2 Hotstar Pods running
☐ Tomcat started
☐ hotstar.war deployed
☐ Application tested inside Pod
☐ Service created
☐ LoadBalancer provisioned
☐ Service endpoints populated
☐ LoadBalancer hostname obtained
☐ curl returned HTTP 200
☐ Hotstar opened in browser
☐ AWS resources cleaned up
```

---

# Lab 2 Complete

**Application:** Hotstar

**Docker Image:** `dockerperala/hotstar`

**Kubernetes Platform:** AWS EKS

**Replicas:** `2`

**Container Port:** `8080`

**Service Type:** `LoadBalancer`

**Service Port:** `80`

**Target Port:** `8080`

**Application Context:** `/hotstar/`

**Port Forwarding:** Not required for normal browser access

**External Access:**

```text
AWS Load Balancer
```

**Application URL:**

```text
http://<AWS-LOAD-BALANCER-HOSTNAME>/hotstar/
```

**Expected Result:**

```text
HTTP 200 ✅
```

**Status: LAB 2 — AWS EKS DEPLOYMENT COMPLETE ✅**
