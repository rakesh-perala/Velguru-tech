# 🚀 Hotstar EKS Kubernetes — Production Troubleshooting Labs

> **Project:** Hotstar Application on AWS EKS
> **Namespace:** `default`
> **AWS Region:** `ap-south-1`
> **Application:** Hotstar Spring Boot/Tomcat application
> **Container Port:** `8080`
> **Deployment:** `hotstar-deployment`
> **Service:** `hotstar-service`
> **Docker Image:** `dockerperala/hotstar`

---

# 🧠 Our Learning Philosophy

We are not learning Kubernetes by only running successful commands.

We are intentionally creating problems, observing Kubernetes behavior, finding evidence, identifying the Root Cause, fixing the problem, and validating recovery.

> ## 🔥 ERROR IS NOT FAILURE — ERROR IS THE LAB.

Our learning pattern:

```text
Theory
   ↓
Why?
   ↓
Hands-on
   ↓
Intentional Error
   ↓
Observe
   ↓
kubectl get
   ↓
kubectl describe
   ↓
Events / Logs
   ↓
Root Cause Analysis
   ↓
Fix
   ↓
Validation
   ↓
Production Best Practice
```

---

# 📚 Labs Completed So Far

```text
LAB 01 → Kubernetes Deployment
LAB 02 → Scaling Out: 2 → 3
LAB 03 → Scaling Out: 3 → 5
LAB 04 → Scaling In: 5 → 2
LAB 05 → Self-Healing
LAB 06 → Rolling Update
LAB 07 → Intentional Bad Image
LAB 08 → Rollout Troubleshooting
LAB 09 → Rollback
LAB 10 → Readiness Probe
LAB 11 → Intentional Readiness Failure
LAB 12 → Readiness RCA & Recovery
LAB 13 → Liveness Probe Configuration
LAB 14 → Liveness YAML Error ← CURRENT CHECKPOINT
```

---

# 🏗️ Current Architecture

```text
                         INTERNET
                            |
                            v
                  AWS Load Balancer :80
                            |
                            v
                 Kubernetes Service
                  hotstar-service
                         :80
                            |
                       targetPort
                          8080
                            |
             +--------------+--------------+
             |                             |
             v                             v
       Hotstar Pod 1                Hotstar Pod 2
       :8080                        :8080
             |                             |
             v                             v
          Tomcat                        Tomcat
             |                             |
             v                             v
         /hotstar/                     /hotstar/
             |                             |
             +-------------+---------------+
                           |
                           v
                      HTTP 200
```

---

# 📁 Project Files

Our current Kubernetes repository contains:

```text
eks-hotstar-lab/
│
├── deployment.yaml
├── service.yaml
├── Jenkinsfile
│
└── EKS_Terraform/
```

---

# 📄 File 1 — deployment.yaml

The Deployment controls the Hotstar Pods.

Basic responsibilities:

```text
Deployment
   |
   +-- Desired replicas
   |
   +-- Pod template
   |
   +-- Container image
   |
   +-- Container port
   |
   +-- Readiness probe
   |
   +-- Liveness probe
   |
   +-- Rolling update behavior
```

Current application container:

```yaml
containers:
  - name: hotstar-container
    image: dockerperala/hotstar
    ports:
      - containerPort: 8080
```

---

# 📄 File 2 — service.yaml

The Service exposes the application.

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

Traffic flow:

```text
Internet
   ↓
AWS LoadBalancer :80
   ↓
Service :80
   ↓
Pod :8080
   ↓
Tomcat
   ↓
/hotstar/
```

---

# 🧪 LAB 01 — Deployment Baseline

Before doing scaling or troubleshooting, we need a healthy application.

Command:

```bash
kubectl get deployment hotstar-deployment
```

Healthy state:

```text
READY
2/2
```

Meaning:

```text
Desired Pods = 2
Ready Pods   = 2
```

---

# 🧪 LAB 02 — Scaling Out: 2 → 3

## Why?

Scaling out means increasing the number of Pods.

Example:

```text
2 Pods
  ↓
3 Pods
```

Useful when:

```text
Traffic increases
Application load increases
More availability is required
```

Command:

```bash
kubectl scale deployment hotstar-deployment --replicas=3
```

### REAL OUTPUT

```text
NAME                 READY   UP-TO-DATE   AVAILABLE   AGE
hotstar-deployment   3/3     3            3           14m
```

Pods observed:

```text
hotstar-deployment-8459ff5fb9-25gbr   1/1 Running 0
hotstar-deployment-8459ff5fb9-cnszb   1/1 Running 0
hotstar-deployment-8459ff5fb9-whn54   1/1 Running 0
```

Important observation:

```text
3 desired
3 current
3 ready
3 available
```

---

# 🧪 LAB 03 — Scaling Out: 3 → 5

Command:

```bash
kubectl scale deployment hotstar-deployment --replicas=5
```

### REAL OUTPUT

```text
hotstar-deployment   5/5   5   5
```

Pods:

```text
hotstar-deployment-8459ff5fb9-25gbr   1/1 Running 0
hotstar-deployment-8459ff5fb9-cnszb   1/1 Running 0
hotstar-deployment-8459ff5fb9-qjc67   1/1 Running 0
hotstar-deployment-8459ff5fb9-tphr2   1/1 Running 0
hotstar-deployment-8459ff5fb9-whn54   1/1 Running 0
```

ReplicaSet:

```text
hotstar-deployment-8459ff5fb9   5   5   5
```

---

# 🧪 LAB 04 — Scaling In: 5 → 2

Scaling in means reducing the number of Pods.

Command:

```bash
kubectl scale deployment hotstar-deployment --replicas=2
```

### REAL OUTPUT

```text
hotstar-deployment   2/2   2   2
```

Remaining Pods:

```text
hotstar-deployment-8459ff5fb9-tphr2   1/1 Running 0
hotstar-deployment-8459ff5fb9-whn54   1/1 Running 0
```

ReplicaSet:

```text
hotstar-deployment-8459ff5fb9   2   2   2
```

## Important Production Observation

Both remaining Pods happened to be on:

```text
ip-172-31-23-175.ap-south-1.compute.internal
```

This teaches an important concept:

> **Replica count does not automatically guarantee that replicas are distributed across different nodes or Availability Zones.**

Later we will learn:

```text
Pod Anti-Affinity
Topology Spread Constraints
PodDisruptionBudget
Multi-AZ design
```

---

# 🧪 LAB 05 — Kubernetes Self-Healing

Now we intentionally deleted a healthy Pod.

Command:

```bash
kubectl delete pod hotstar-deployment-8459ff5fb9-tphr2
```

Kubernetes noticed:

```text
Desired = 2
Current = 1
```

Therefore the ReplicaSet created another Pod.

### REAL OUTPUT

Replacement:

```text
hotstar-deployment-8459ff5fb9-qvjdl   1/1 Running 0
hotstar-deployment-8459ff5fb9-whn54   1/1 Running 0
```

Important observation:

```text
Old Pod deleted
      ↓
ReplicaSet detects missing replica
      ↓
New Pod created
      ↓
New Pod scheduled
      ↓
Container starts
      ↓
Readiness succeeds
      ↓
Desired state restored
```

---

# 🧠 Important Self-Healing Concept

Kubernetes does NOT try to preserve the exact deleted Pod.

It preserves the **desired state**.

Example:

```text
Desired:
2 Pods

Actual:
1 Pod

        ↓

ReplicaSet creates replacement

        ↓

Actual:
2 Pods
```

The replacement Pod received an IP that had previously been used by another Pod.

This is normal.

> Pod IP addresses are ephemeral.

---

# 🧪 LAB 06 — Rolling Update

A Deployment normally performs a rolling update instead of immediately deleting all old Pods.

Concept:

```text
Old Version
    |
    | create new Pod
    v
New Version
    |
    | become Ready
    v
Traffic gradually moves
    |
    v
Old Pod removed
```

This gives us controlled application updates.

---

# 🧪 LAB 07 — Intentional Bad Image

Now we intentionally introduced an invalid image tag.

Command:

```bash
kubectl set image deployment/hotstar-deployment \
hotstar-container=dockerperala/hotstar:DOES-NOT-EXIST
```

### REAL OUTPUT

```text
deployment.apps/hotstar-deployment image updated
```

Notice:

> The command itself succeeded.

Why?

Because Kubernetes accepted the Deployment change.

The problem happens later when the kubelet tries to pull the image.

---

# 🔥 Observed Failure

Deployment:

```text
hotstar-deployment   2/2   1   2
```

Pods:

```text
hotstar-deployment-8459ff5fb9-qvjdl   1/1 Running          0
hotstar-deployment-8459ff5fb9-whn54   1/1 Running          0
hotstar-deployment-85b97b6746-qnh5t   0/1 ImagePullBackOff 0
```

ReplicaSets:

```text
hotstar-deployment-8459ff5fb9   2   2   2
hotstar-deployment-85b97b6746   1   1   0
```

---

# 🧠 Why Did Kubernetes Keep the Old Pods?

Because the new Pod was not healthy.

```text
Old ReplicaSet
       |
       +-- Pod 1 → Healthy
       +-- Pod 2 → Healthy

New ReplicaSet
       |
       +-- Pod 3 → ImagePullBackOff
```

Kubernetes did not blindly destroy all healthy Pods.

This is one of the major benefits of a RollingUpdate strategy.

---

# 🔎 LAB 08 — Troubleshooting ImagePullBackOff

Command:

```bash
kubectl describe pod hotstar-deployment-85b97b6746-qnh5t
```

Important evidence:

```text
Image:
dockerperala/hotstar:DOES-NOT-EXIST
```

Events:

```text
Pulling image "dockerperala/hotstar:DOES-NOT-EXIST"

Failed to pull image

not found

Error: ErrImagePull

Error: ImagePullBackOff
```

---

# 🧠 RCA — Bad Image

## Problem

New Pod entered:

```text
ImagePullBackOff
```

## Evidence

```text
dockerperala/hotstar:DOES-NOT-EXIST
```

was not available in the registry.

## Root Cause

> The Deployment was configured with an image tag that does not exist in the container registry.

## Not the Root Cause

It was NOT:

```text
Scheduler problem
Node problem
Application startup problem
Readiness problem
Tomcat problem
```

The Pod was successfully scheduled.

The failure happened while pulling the image.

---

# 🧪 LAB 09 — Rollback

We used:

```bash
kubectl rollout undo deployment/hotstar-deployment
```

Kubernetes restored the previous working Deployment version.

Then:

```bash
kubectl rollout status deployment/hotstar-deployment
```

### REAL OUTPUT

```text
deployment "hotstar-deployment" successfully rolled out
```

Healthy Pods:

```text
hotstar-deployment-8459ff5fb9-qvjdl   1/1 Running 0
hotstar-deployment-8459ff5fb9-whn54   1/1 Running 0
```

Deployment:

```text
hotstar-deployment   2/2   2   2
```

ReplicaSets:

```text
hotstar-deployment-8459ff5fb9   2   2   2
hotstar-deployment-85b97b6746   0   0   0
```

---

# ⚠️ Important Rollback Warning

We saw this warning:

```text
Warning: resource deployments/hotstar-deployment was previously managed with 'kubectl apply'.
Rolling back will not update the kubectl.kubernetes.io/last-applied-configuration annotation...
```

This is an important enterprise lesson.

We mixed:

```text
Declarative management
kubectl apply
```

with:

```text
Imperative management
kubectl set image
kubectl rollout undo
```

In GitOps environments, the source of truth should normally be:

```text
Git
 ↓
YAML
 ↓
CI/CD or GitOps controller
 ↓
Kubernetes
```

Not:

```text
kubectl commands
 ↓
manual production changes
```

---

# 🧪 LAB 10 — Rollout History

Command:

```bash
kubectl rollout history deployment/hotstar-deployment
```

Earlier observed:

```text
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

Later:

```text
REVISION  CHANGE-CAUSE
4         <none>
5         <none>
```

After creating a new Pod template revision:

```text
REVISION  CHANGE-CAUSE
4         <none>
5         <none>
6         <none>
```

We then learned how to record a change cause.

Correct annotation:

```bash
kubectl annotate deployment hotstar-deployment \
kubernetes.io/change-cause="Safe rolling update lab" --overwrite
```

Verification:

```bash
kubectl get deployment hotstar-deployment \
-o jsonpath='{.metadata.annotations.kubernetes\.io/change-cause}{"\n"}'
```

### REAL OUTPUT

```text
Safe rolling update lab
```

History:

```text
REVISION  CHANGE-CAUSE
4         <none>
5         <none>
6         Safe rolling update lab
```

---

# 🧠 Important Rollout History Lesson

The annotation itself does NOT create a new Deployment revision.

A new revision is created when the Deployment's Pod template changes.

For example:

```text
spec.template
```

changes.

Example:

```yaml
annotations:
  deployment.kubernetes.io/restartedAt: "2026-10-02T19:00:00+05:30"
```

This changes the Pod template and therefore creates a new ReplicaSet/revision.

---

# 🧪 LAB 11 — Readiness Probe

Now we moved from Deployment troubleshooting to application health.

## Question

What is Readiness?

> **Can this Pod receive application traffic?**

Readiness does NOT primarily ask:

> Is the container process alive?

That is the job of liveness.

---

# 🧠 Readiness Flow

```text
Kubelet
   |
   | HTTP GET
   ↓
Pod :8080/hotstar/
   |
   +---- HTTP 200 → Ready
   |
   +---- HTTP 404 → NotReady
```

Our correct readiness configuration:

```yaml
readinessProbe:
  httpGet:
    path: /hotstar/
    port: 8080
  initialDelaySeconds: 20
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

---

# 🧪 Readiness Baseline

We validated the application internally:

```bash
kubectl exec -it hotstar-deployment-6955cc7d9b-nld7l -- \
curl -I http://localhost:8080/hotstar/
```

### REAL OUTPUT

```text
HTTP/1.1 200
Set-Cookie: JSESSIONID=D15C209B9575A1B76B299CACBF4E4E77; Path=/hotstar; HttpOnly
Content-Type: text/html;charset=ISO-8859-1
```

Therefore:

```text
/hotstar/ → HTTP 200
```

---

# 🧪 LAB 12 — Intentional Readiness Failure

We intentionally changed:

```yaml
path: /hotstar/
```

to:

```yaml
path: /wrong-hotstar/
```

This created the following situation:

```text
Application:
 /hotstar/ → 200 ✅

Readiness Probe:
 /wrong-hotstar/ → 404 ❌
```

---

# 🔥 Real Readiness Failure Output

Deployment:

```text
hotstar-deployment   2/2   1   2
```

Pods:

```text
hotstar-deployment-6955cc7d9b-nld7l   0/1 Running 0
hotstar-deployment-79f6ccd8bd-5x48s   1/1 Running 0
hotstar-deployment-79f6ccd8bd-bchhm   1/1 Running 0
```

The important line:

```text
0/1 Running 0
```

means:

```text
Container = Running
Ready      = False
Restarts   = 0
```

---

# 🔎 Readiness Troubleshooting

Command:

```bash
kubectl describe pod hotstar-deployment-6955cc7d9b-nld7l
```

Important evidence:

```text
State:          Running
Ready:          False
Restart Count:  0
```

Readiness configuration:

```text
Readiness:
http-get http://:8080/wrong-hotstar/
```

Events:

```text
Warning  Unhealthy

Readiness probe failed:
HTTP probe failed with statuscode: 404
```

---

# 🧪 Application Verification

We did not blindly blame Kubernetes.

We tested the actual application:

```bash
kubectl exec -it hotstar-deployment-6955cc7d9b-nld7l -- \
curl -I http://localhost:8080/hotstar/
```

Result:

```text
HTTP/1.1 200
```

Therefore:

```text
Probe endpoint:
 /wrong-hotstar/ → 404 ❌

Application endpoint:
 /hotstar/ → 200 ✅
```

---

# 🧠 Readiness RCA

## Problem

Pod was:

```text
Running
```

but:

```text
NotReady
```

## Evidence

```text
Readiness probe failed
HTTP 404
```

## Application Test

```text
/hotstar/ → HTTP 200
```

## Root Cause

> The application was healthy, but the readiness probe was configured with an incorrect HTTP endpoint `/wrong-hotstar/`, which returned HTTP 404.

## Fix

Change:

```yaml
path: /wrong-hotstar/
```

to:

```yaml
path: /hotstar/
```

---

# 🧪 LAB 13 — Readiness Recovery

We corrected the YAML.

Dry-run:

```bash
kubectl apply --dry-run=client -f deployment.yaml
```

### REAL OUTPUT

```text
deployment.apps/hotstar-deployment configured (dry run)
```

Apply:

```bash
kubectl apply -f deployment.yaml
```

### REAL OUTPUT

```text
deployment.apps/hotstar-deployment configured
```

Rollout:

```bash
kubectl rollout status deployment/hotstar-deployment
```

### REAL OUTPUT

```text
deployment "hotstar-deployment" successfully rolled out
```

Deployment:

```text
NAME                 READY   UP-TO-DATE   AVAILABLE   AGE
hotstar-deployment   2/2     2            2           98m
```

Pods:

```text
hotstar-deployment-79f6ccd8bd-5x48s   1/1   Running   0
hotstar-deployment-79f6ccd8bd-bchhm   1/1   Running   0
```

---

# 🧠 Readiness Final Understanding

```text
Readiness Failure
       ↓
Container keeps running
       ↓
Ready = False
       ↓
Restart Count remains 0
       ↓
Pod should not receive normal Service traffic
```

This is completely different from liveness.

---

# 🧪 LAB 14 — Liveness Probe

Now we started learning Liveness.

## Question

Liveness asks:

> **Is this container still alive/healthy enough to continue running?**

If liveness repeatedly fails:

```text
Liveness Probe
      ↓
Failure
      ↓
Kubelet considers container unhealthy
      ↓
Container restart
      ↓
RESTARTS increases
```

---

# 🧠 Readiness vs Liveness

| Feature            | Readiness                    | Liveness                |
| ------------------ | ---------------------------- | ----------------------- |
| Main question      | Can traffic be sent?         | Is container alive?     |
| Failure            | Pod becomes NotReady         | Container may restart   |
| Restart container? | Normally no                  | Yes                     |
| Service traffic    | Removed from ready endpoints | Container restarted     |
| Main purpose       | Traffic control              | Process health/recovery |

Simple interview answer:

> **Readiness controls traffic. Liveness controls container restart behavior.**

---

# 🧪 Liveness Configuration

Our intended configuration:

```yaml
livenessProbe:
  httpGet:
    path: /hotstar/
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 20
  timeoutSeconds: 2
  failureThreshold: 3
```

Meaning:

```text
initialDelaySeconds: 30
        ↓
Give Tomcat 30 seconds to start
```

```text
periodSeconds: 20
        ↓
Check every 20 seconds
```

```text
timeoutSeconds: 2
        ↓
Wait maximum 2 seconds
```

```text
failureThreshold: 3
        ↓
Three consecutive failures
        ↓
Liveness failure
```

---

# 🔥 LAB 14 — Intentional Liveness YAML Error

This is our CURRENT CHECKPOINT.

While adding the liveness probe, we accidentally placed:

```yaml
failureThreshold: 3
```

at the wrong YAML level.

Incorrect conceptual structure:

```yaml
spec:
  template:
    spec:
      containers:
        ...
      failureThreshold: 3    ❌
```

`failureThreshold` belongs inside the probe:

```yaml
livenessProbe:
  httpGet:
    path: /hotstar/
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 20
  timeoutSeconds: 2
  failureThreshold: 3       ✅
```

---

# 🧪 Dry-Run Result

We ran:

```bash
kubectl apply --dry-run=client -f deployment.yaml
```

### REAL OUTPUT

```text
deployment.apps/hotstar-deployment configured (dry run)
```

Then we attempted the real apply.

---

# 🔥 REAL ERROR

Command:

```bash
kubectl apply -f deployment.yaml
```

Result:

```text
The request is invalid:
patch: Invalid value:
...
strict decoding error:
unknown field "spec.template.spec.failureThreshold"
```

This is a very valuable Kubernetes error.

---

# 🧠 Liveness YAML RCA

## Problem

Kubernetes API server rejected the Deployment.

## Error

```text
unknown field "spec.template.spec.failureThreshold"
```

## Root Cause

`failureThreshold` was placed under:

```text
spec.template.spec
```

instead of inside:

```text
livenessProbe
```

or:

```text
readinessProbe
```

---

# 🧠 Important Lesson — YAML Structure Matters

Kubernetes YAML is hierarchical.

For example:

```text
Deployment
└── spec
    └── template
        └── spec
            └── containers
                └── hotstar-container
                    ├── readinessProbe
                    │   └── failureThreshold
                    │
                    └── livenessProbe
                        └── failureThreshold
```

Therefore:

```yaml
failureThreshold: 3
```

has meaning only in the correct object structure.

---

# ⚠️ Client Dry-Run vs Server Validation

We observed something very useful.

Client dry-run:

```bash
kubectl apply --dry-run=client -f deployment.yaml
```

returned:

```text
configured (dry run)
```

But actual apply failed.

This teaches:

```text
Client-side validation
        ↓
May not catch every API-server schema issue
```

For stronger validation:

```bash
kubectl apply --dry-run=server -f deployment.yaml
```

Server-side validation asks the Kubernetes API server to validate the manifest without actually changing the cluster.

---

# 🛡️ Important Safety Observation

Even though the liveness configuration was invalid, the existing Deployment remained healthy.

Observed:

```text
hotstar-deployment   2/2   2   2
```

Pods:

```text
1/1 Running 0
1/1 Running 0
```

Why?

Because Kubernetes rejected the invalid patch.

It did not partially apply the invalid configuration.

Therefore:

```text
Invalid YAML/API request
        ↓
API Server rejects request
        ↓
Existing Deployment remains
        ↓
Existing Pods continue running
```

---

# 🧠 Complete Kubernetes Troubleshooting Model We Learned

## Case 1 — Bad Image

```text
Deployment updated
      ↓
Pod scheduled
      ↓
Image pull
      ↓
Image doesn't exist
      ↓
ImagePullBackOff
```

RCA:

```text
Wrong image/tag
```

---

## Case 2 — Readiness Failure

```text
Pod starts
      ↓
Container Running
      ↓
Readiness check
      ↓
HTTP 404
      ↓
Ready = False
      ↓
Restart Count = 0
```

RCA:

```text
Wrong readiness endpoint
```

---

## Case 3 — Liveness Failure

Expected behavior:

```text
Container starts
      ↓
Liveness check
      ↓
Repeated failure
      ↓
Kubelet restarts container
      ↓
RESTARTS increases
```

This is the next intentional-error exercise.

---

## Case 4 — YAML/API Schema Error

```text
deployment.yaml
      ↓
kubectl apply
      ↓
API Server validation
      ↓
Unknown field
      ↓
Request rejected
      ↓
Existing deployment remains healthy
```

RCA:

```text
Incorrect YAML field placement
```

---

# 🏆 Production Troubleshooting Command Pattern

When something goes wrong, don't randomly run commands.

Use this sequence:

```text
1. kubectl get deployment
2. kubectl get pods
3. kubectl describe pod
4. kubectl logs
5. kubectl get events
6. Test application endpoint
7. Identify Root Cause
8. Fix YAML/configuration
9. Dry-run
10. Apply
11. Rollout status
12. Validate Pods
13. Validate Service
14. Test application
```

---

# 🔍 Command Cheat Sheet

## Deployment

```bash
kubectl get deployment hotstar-deployment
```

```bash
kubectl describe deployment hotstar-deployment
```

---

## Pods

```bash
kubectl get pods -o wide
```

```bash
kubectl describe pod <pod-name>
```

---

## Logs

```bash
kubectl logs <pod-name>
```

---

## Scaling

```bash
kubectl scale deployment hotstar-deployment --replicas=3
```

```bash
kubectl scale deployment hotstar-deployment --replicas=5
```

```bash
kubectl scale deployment hotstar-deployment --replicas=2
```

---

## Rollout

```bash
kubectl rollout status deployment/hotstar-deployment
```

```bash
kubectl rollout history deployment/hotstar-deployment
```

```bash
kubectl rollout undo deployment/hotstar-deployment
```

---

## Image Update

```bash
kubectl set image deployment/hotstar-deployment \
hotstar-container=dockerperala/hotstar:TAG
```

---

## Dry Run

Client:

```bash
kubectl apply --dry-run=client -f deployment.yaml
```

Server:

```bash
kubectl apply --dry-run=server -f deployment.yaml
```

---

## Apply

```bash
kubectl apply -f deployment.yaml
```

---

## Application Test

```bash
kubectl exec -it <pod-name> -- \
curl -I http://localhost:8080/hotstar/
```

Expected:

```text
HTTP/1.1 200
```

---

# 🧠 Enterprise Mental Model

A Kubernetes Pod has multiple dimensions of health.

```text
                     POD
                      |
             +--------+--------+
             |                 |
             v                 v
         Container          Traffic
             |                 |
             v                 v
         Liveness          Readiness
             |                 |
             v                 v
        "Am I alive?"     "Can I receive
                           traffic?"
             |                 |
             v                 v
          Restart          Ready/NotReady
```

---

# 🎯 Interview Questions

## 1. What is scaling in Kubernetes?

Scaling changes the number of application replicas.

```bash
kubectl scale deployment hotstar-deployment --replicas=5
```

---

## 2. What is scale-out?

Increasing replicas.

```text
2 → 3 → 5
```

---

## 3. What is scale-in?

Reducing replicas.

```text
5 → 3 → 2
```

---

## 4. How does Kubernetes self-heal?

Controllers continuously compare:

```text
Desired State
vs
Actual State
```

If a Pod disappears:

```text
Actual < Desired
```

the controller creates a replacement.

---

## 5. What is a RollingUpdate?

It gradually replaces old Pods with new Pods instead of replacing everything at once.

---

## 6. What is ImagePullBackOff?

It means Kubernetes is unable to successfully pull the configured container image and is backing off before retrying.

---

## 7. How do you troubleshoot ImagePullBackOff?

```bash
kubectl get pods
kubectl describe pod <pod>
```

Check:

```text
Image
Events
Registry
Tag
Authentication
Network
```

---

## 8. What is readinessProbe?

It determines whether a Pod is ready to receive traffic.

---

## 9. Does readiness failure restart the container?

Normally, no.

Example:

```text
Running
NotReady
Restart Count = 0
```

---

## 10. What is livenessProbe?

It determines whether a container is considered alive/healthy enough to continue running.

Repeated liveness failures can cause Kubernetes to restart the container.

---

## 11. Readiness vs Liveness?

Simple answer:

```text
Readiness → Traffic decision
Liveness  → Restart decision
```

---

## 12. Why should we be careful with liveness probes?

A badly configured liveness probe can continuously restart a healthy application.

Example:

```text
Wrong URL
   ↓
Liveness 404
   ↓
Container restart
   ↓
Application starts
   ↓
Liveness 404
   ↓
Restart again
```

This can create a restart loop.

---

# 🚨 Current Lab Checkpoint

We are currently here:

```text
Deployment
    ↓
Scaling
    ↓
Self-Healing
    ↓
RollingUpdate
    ↓
Bad Image
    ↓
ImagePullBackOff
    ↓
RCA
    ↓
Rollback
    ↓
Readiness Probe
    ↓
Intentional Readiness Failure
    ↓
404
    ↓
RCA
    ↓
Readiness Recovery
    ↓
Liveness Probe
    ↓
🔥 YAML field placement error
    ↓
API Server rejected apply
    ↓
CURRENT CHECKPOINT
```

---

# 🧪 Next Lab

We have **NOT completed the actual Liveness Probe lab yet**.

The next step is:

```text
Fix liveness YAML
      ↓
Server-side dry-run
      ↓
Apply
      ↓
Rollout
      ↓
Verify liveness configuration
      ↓
Healthy baseline
      ↓
🔥 Intentionally break liveness
      ↓
Observe container restart
      ↓
RESTARTS increases
      ↓
kubectl describe
      ↓
Events
      ↓
RCA
      ↓
Fix
      ↓
Recovery
```

We will continue **one step at a time**.

---

# 🏁 Final Learning Summary

So far, our Hotstar EKS lab has taught us much more than Kubernetes commands.

We have learned how Kubernetes behaves when things go wrong.

```text
Scaling
   ↓
More / fewer Pods

Self-Healing
   ↓
Missing Pod → Replacement Pod

Rolling Update
   ↓
Old version → New version safely

Bad Image
   ↓
ImagePullBackOff → RCA → Rollback

Readiness
   ↓
Traffic eligibility

Readiness Failure
   ↓
Running + NotReady + No restart

Liveness
   ↓
Container health

Liveness Failure
   ↓
Container restart
```

The most important lesson:

> **Don't just look at the error. Find the evidence.**

```text
Error
  ↓
Observation
  ↓
Evidence
  ↓
Root Cause
  ↓
Fix
  ↓
Validation
```

And our DevOps rule remains:

# 🔥 ERROR IS NOT FAILURE — ERROR IS THE LAB.
