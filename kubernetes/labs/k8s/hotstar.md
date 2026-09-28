# Kubernetes Deployment, Rollout, Scale & Rollback — Hotstar Enterprise Lab

## 1. What This Lab Teaches

In this lab we use our real Kubernetes Deployment:

```text
Deployment Name:
hotstar-app
```

The purpose is to understand how an enterprise team manages application versions in Kubernetes.

We will learn:

* How to deploy an application
* How `kubectl apply` works
* How Kubernetes performs a Rolling Update
* How to check rollout status
* How to scale Pods
* How to view rollout history
* How to rollback to a previous version
* How to return to a newer version after rollback
* How to pause and resume a rollout
* How to troubleshoot a failed rollout
* How Jenkins uses these commands in CI/CD
* How Deployment → ReplicaSet → Pod works

---

# 2. Real-Time Scenario

Imagine our Hotstar application has these versions:

```text
v1.0.0
    ↓
Production
```

We release:

```text
v1.1.0
    ↓
Production
```

But after deployment we discover that v1.1.0 has a problem.

We need to:

```text
v1.1.0
   ↓
Problem
   ↓
Rollback
   ↓
v1.0.0
```

Later, after fixing v1.1.0, we want to deploy it again:

```text
v1.0.0
   ↓
Fixed v1.1.0
   ↓
Production
```

This is a very common enterprise deployment scenario.

---

# 3. Kubernetes Architecture

Our application flow:

```text
                         Internet
                            |
                            v
                    AWS Load Balancer
                            |
                            v
                    Kubernetes Service
                            |
                            v
                     hotstar-app
                     Deployment
                            |
                     +------+------+
                     |             |
                     v             v
                 ReplicaSet     ReplicaSet
                  v1.0.0         v1.1.0
                     |             |
                  +--+--+       +--+--+
                  |  |  |       |  |  |
                  v  v  v       v  v  v
                 Pod Pod Pod    Pod Pod Pod
```

Important:

```text
Deployment
    |
    +-- ReplicaSet
            |
            +-- Pods
```

A Deployment normally manages ReplicaSets.

A ReplicaSet manages Pods.

---

# 4. Our Hotstar Deployment

Check the Deployment:

```bash
kubectl get deployment hotstar-app
```

Example:

```text
NAME          READY   UP-TO-DATE   AVAILABLE   AGE
hotstar-app   3/3     3            3           20m
```

Meaning:

```text
READY
3/3
```

Three Pods are ready.

```text
UP-TO-DATE
3
```

Three Pods are running the current Deployment version.

```text
AVAILABLE
3
```

Three Pods are available to serve traffic.

---

# 5. Check Pods

```bash
kubectl get pods -o wide
```

Example:

```text
NAME                           READY   STATUS    IP
hotstar-app-66858cc6b7-2l6bh   1/1     Running   172.31.41.233
hotstar-app-66858cc6b7-4h5zk   1/1     Running   172.31.38.108
hotstar-app-66858cc6b7-xzwgm   1/1     Running   172.31.2.137
```

This tells us:

```text
Deployment
     |
     v
3 Pods
     |
     +---- Running
     +---- Running
     +---- Running
```

---

# 6. Check Deployment YAML

```bash
kubectl get deployment hotstar-app -o yaml
```

This shows the complete live Kubernetes configuration.

For only the image:

```bash
kubectl get deployment hotstar-app \
  -o jsonpath='{.spec.template.spec.containers[*].image}'
```

Example:

```text
dockerperala/hotstar:v1.0.0
```

---

# 7. `kubectl apply`

## Purpose

```bash
kubectl apply -f deployment.yaml
```

Meaning:

> "Take the configuration in this YAML file and make the Kubernetes cluster match it."

This is one of the most important Kubernetes commands.

---

# 8. What Happens When We Run `kubectl apply`?

Suppose our YAML contains:

```yaml
spec:
  replicas: 3

  template:
    spec:
      containers:
        - name: hotstar
          image: dockerperala/hotstar:v1.0.0
```

We run:

```bash
kubectl apply -f deployment.yaml
```

Kubernetes compares:

```text
Git YAML
   |
   v
Desired State
   |
   v
Kubernetes API Server
   |
   v
Deployment Controller
   |
   v
ReplicaSet
   |
   v
Pods
```

Kubernetes tries to make the actual state equal to the desired state.

---

# 9. Desired State vs Actual State

This is a very important Kubernetes concept.

## Desired State

Our YAML says:

```text
replicas: 3
image: hotstar:v1.0.0
```

So:

```text
Desired:

3 Pods
hotstar:v1.0.0
```

## Actual State

Kubernetes checks what is actually running.

```text
Actual:

3 Pods
hotstar:v1.0.0
```

Everything matches.

```text
Desired = Actual

        |
        v

       HEALTHY
```

---

# 10. Deploying a New Version

Suppose we release:

```text
dockerperala/hotstar:v1.1.0
```

Change:

```yaml
image: dockerperala/hotstar:v1.1.0
```

Then:

```bash
kubectl apply -f deployment.yaml
```

Kubernetes detects that the Pod template changed.

It creates a new ReplicaSet.

```text
Old ReplicaSet
v1.0.0
   |
   +-- Pod
   +-- Pod
   +-- Pod

New ReplicaSet
v1.1.0
   |
   +-- Pod
   +-- Pod
   +-- Pod
```

---

# 11. Rolling Update

Kubernetes normally performs a Rolling Update.

It does not immediately delete all old Pods.

Instead:

```text
OLD VERSION
v1.0.0

Pod  Pod  Pod
 |    |    |
 +----+----+

        |
        | Rolling Update
        v

NEW VERSION
v1.1.0

New Pod
   |
   v
Ready

Old Pod
   |
   v
Terminated
```

Then it continues until all Pods are updated.

---

# 12. Enterprise Rolling Update Flow

```text
                  v1.0.0
              3 running Pods
                    |
                    v
             Deploy v1.1.0
                    |
                    v
          Create new ReplicaSet
                    |
                    v
             Create new Pod
                    |
                    v
             Pod becomes Ready
                    |
                    v
          Remove old Pod
                    |
                    v
             Create new Pod
                    |
                    v
             Pod becomes Ready
                    |
                    v
          Remove old Pod
                    |
                    v
             All 3 updated
                    |
                    v
              v1.1.0 LIVE
```

This reduces application downtime.

---

# 13. Check Rollout Status

Command:

```bash
kubectl rollout status deployment/hotstar-app
```

Purpose:

> Wait for and report whether the Deployment rollout completed successfully.

Example:

```text
deployment "hotstar-app" successfully rolled out
```

This means Kubernetes completed the rollout.

---

# 14. Why `rollout status` Is Important

Immediately after:

```bash
kubectl apply -f deployment.yaml
```

Pods may still be starting.

Example:

```text
hotstar-app   0/3
```

If Jenkins only does:

```bash
kubectl apply -f deployment.yaml
kubectl get deployment
```

it might finish before the application is actually ready.

Instead:

```bash
kubectl apply -f deployment.yaml

kubectl rollout status deployment/hotstar-app \
  --timeout=180s
```

Now Jenkins waits.

```text
Apply
  |
  v
Rollout
  |
  v
Wait
  |
  +---- 3/3 Ready ----> SUCCESS
  |
  +---- Timeout/Error -> FAILURE
```

---

# 15. Scale the Deployment

Suppose we have:

```text
3 Pods
```

and traffic increases.

We want:

```text
5 Pods
```

Command:

```bash
kubectl scale deployment hotstar-app --replicas=5
```

Check:

```bash
kubectl get deployment hotstar-app
```

Expected:

```text
NAME          READY   UP-TO-DATE   AVAILABLE
hotstar-app   5/5     5            5
```

---

# 16. What Does `kubectl scale` Actually Do?

Command:

```bash
kubectl scale deployment hotstar-app --replicas=5
```

Kubernetes changes the Deployment's desired replica count.

```text
Before:

Deployment
   |
   v
3 Pods
```

After:

```text
Deployment
   |
   v
5 Pods
```

Kubernetes creates two additional Pods.

```text
Pod 1
Pod 2
Pod 3
Pod 4  <-- new
Pod 5  <-- new
```

---

# 17. Scale Down

To reduce from 5 to 2:

```bash
kubectl scale deployment hotstar-app --replicas=2
```

Kubernetes removes extra Pods until:

```text
2 Pods
```

remain.

Check:

```bash
kubectl get pods
```

---

# 18. Important Enterprise Point About Scaling

Manual scaling:

```bash
kubectl scale deployment hotstar-app --replicas=5
```

changes the live Kubernetes state.

But your Git file might still contain:

```yaml
replicas: 3
```

So:

```text
Git
replicas: 3

        !=

Kubernetes
replicas: 5
```

This is called **configuration drift**.

In a GitOps environment, the preferred approach is:

```text
Change deployment.yaml
        |
        v
Git commit
        |
        v
Pull Request
        |
        v
CI/CD
        |
        v
kubectl apply
```

---

# 19. Check Rollout History

Command:

```bash
kubectl rollout history deployment/hotstar-app
```

Example:

```text
deployment.apps/hotstar-app
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
3         <none>
```

This shows Deployment revisions.

---

# 20. Why Rollout History Matters

Imagine:

```text
Revision 1
hotstar:v1.0.0

Revision 2
hotstar:v1.1.0

Revision 3
hotstar:v1.2.0
```

If v1.2.0 has a problem, we can identify the previous revision.

---

# 21. See Revision Details

Command:

```bash
kubectl rollout history deployment/hotstar-app --revision=2
```

This shows information about that revision.

For example:

```text
Image:
dockerperala/hotstar:v1.1.0
```

This helps during incident investigation.

---

# 22. Rollback

Suppose:

```text
Current version:
v1.1.0
```

But after deployment:

```text
Application error
HTTP 500
Pods unhealthy
```

We need to return to the previous revision.

Command:

```bash
kubectl rollout undo deployment/hotstar-app
```

Meaning:

> Roll the Deployment back to the previous revision.

---

# 23. Rollback Flow

```text
Production

v1.1.0
   |
   | Application problem
   v
Incident
   |
   v
kubectl rollout undo
   |
   v
Previous ReplicaSet
   |
   v
v1.0.0
   |
   v
Pods become Ready
   |
   v
Application restored
```

---

# 24. Verify Rollback

After:

```bash
kubectl rollout undo deployment/hotstar-app
```

run:

```bash
kubectl rollout status deployment/hotstar-app
```

Then:

```bash
kubectl get pods
```

And:

```bash
kubectl get deployment hotstar-app
```

Check the image:

```bash
kubectl get deployment hotstar-app \
  -o jsonpath='{.spec.template.spec.containers[*].image}'
```

---

# 25. Roll Back to a Specific Revision

Sometimes we don't want the immediately previous version.

Example:

```text
Revision 1 → v1.0.0
Revision 2 → v1.1.0
Revision 3 → v1.2.0
Revision 4 → v1.3.0
```

Current:

```text
v1.3.0
```

We want:

```text
v1.1.0
```

First check history:

```bash
kubectl rollout history deployment/hotstar-app
```

Then:

```bash
kubectl rollout undo deployment/hotstar-app --to-revision=2
```

Verify:

```bash
kubectl rollout status deployment/hotstar-app
```

---

# 26. How to Go Back to the New Version After Rollback

This is an important question.

Suppose:

```text
v1.0.0
   ↓
v1.1.0
   ↓
Problem
   ↓
Rollback
   ↓
v1.0.0
```

Later we fix v1.1.0.

We should normally **deploy the fixed version again**.

For example:

```text
dockerperala/hotstar:v1.1.1
```

Update:

```yaml
image: dockerperala/hotstar:v1.1.1
```

Then:

```bash
kubectl apply -f deployment.yaml
```

And:

```bash
kubectl rollout status deployment/hotstar-app --timeout=180s
```

This is better than relying on an old broken revision.

---

# 27. What About `rollout undo` Again?

Suppose:

```text
Revision 1 = v1.0.0
Revision 2 = v1.1.0
```

We rollback from revision 2 to revision 1:

```bash
kubectl rollout undo deployment/hotstar-app
```

Now we are running:

```text
v1.0.0
```

If we run:

```bash
kubectl rollout undo deployment/hotstar-app
```

again, Kubernetes can move to the other revision depending on the Deployment revision history.

But in enterprise environments, **do not use repeated undo commands as your normal release strategy**.

Instead, explicitly deploy the intended image:

```yaml
image: dockerperala/hotstar:v1.1.1
```

Then:

```bash
kubectl apply -f deployment.yaml
```

This keeps Git as the source of truth.

---

# 28. Recommended Enterprise Version Strategy

Avoid:

```yaml
image: dockerperala/hotstar:latest
```

Prefer immutable version tags:

```yaml
image: dockerperala/hotstar:1.0.0
```

Then:

```text
1.0.0
1.1.0
1.1.1
1.2.0
```

Better still:

```text
dockerperala/hotstar:<Git-SHA>
```

or:

```text
dockerperala/hotstar:<build-number>
```

Example:

```text
dockerperala/hotstar:build-245
```

This makes rollback predictable.

---

# 29. Complete Enterprise Release Flow

```text
Developer
    |
    v
Git Feature Branch
    |
    v
Pull Request
    |
    v
Code Review
    |
    v
Merge
    |
    v
Jenkins CI
    |
    +---- Build
    |
    +---- Test
    |
    +---- Docker Build
    |
    +---- Docker Push
    |
    v
Image Registry
    |
    v
Jenkins Deployment
    |
    v
kubectl apply
    |
    v
Kubernetes Rolling Update
    |
    v
kubectl rollout status
    |
    +-------------------+
    |                   |
    v                   v
SUCCESS              FAILURE
    |                   |
    v                   v
Production          Investigate
                        |
                        v
                  kubectl rollout undo
                        |
                        v
                  Previous Version
```

---

# 30. Jenkins Deployment Example

For our Hotstar application:

```groovy
stage('Deploy Application') {
    steps {
        sh '''
            kubectl apply -f deployment.yaml
            kubectl apply -f service.yaml
        '''
    }
}

stage('Verify Rollout') {
    steps {
        sh '''
            kubectl rollout status deployment/hotstar-app \
              --timeout=180s

            kubectl get deployment hotstar-app
            kubectl get pods -o wide
            kubectl get service
        '''
    }
}
```

The important difference is:

```bash
kubectl apply
```

deploys the configuration.

While:

```bash
kubectl rollout status
```

waits for Kubernetes to confirm that the new version is ready.

---

# 31. Jenkins Rollback Example

During an incident:

```bash
kubectl rollout undo deployment/hotstar-app
```

Then:

```bash
kubectl rollout status deployment/hotstar-app \
  --timeout=180s
```

Then:

```bash
kubectl get deployment hotstar-app
kubectl get pods
```

---

# 32. Pause a Rollout

Sometimes an enterprise team wants to pause a rollout.

Command:

```bash
kubectl rollout pause deployment/hotstar-app
```

Purpose:

> Pause the Deployment rollout so further changes don't continue rolling out.

Check:

```bash
kubectl rollout status deployment/hotstar-app
```

---

# 33. Resume a Rollout

After investigation:

```bash
kubectl rollout resume deployment/hotstar-app
```

Purpose:

> Continue a paused Deployment rollout.

Then:

```bash
kubectl rollout status deployment/hotstar-app
```

---

# 34. Restart Pods Without Changing the Image

Sometimes we want to restart all Pods.

Command:

```bash
kubectl rollout restart deployment/hotstar-app
```

Purpose:

> Trigger a new rollout and recreate the Pods.

Important:

This is **not a rollback**.

It does not change:

```text
v1.1.0 → v1.0.0
```

It restarts the same Deployment version.

---

# 35. Difference Between Commands

| Command                                     | Purpose                                           |
| ------------------------------------------- | ------------------------------------------------- |
| `kubectl apply -f deployment.yaml`          | Create/update Deployment from YAML                |
| `kubectl get deployment`                    | Check Deployment                                  |
| `kubectl get pods`                          | Check Pods                                        |
| `kubectl scale deployment ... --replicas=5` | Increase/decrease replicas                        |
| `kubectl rollout status`                    | Wait/check rollout                                |
| `kubectl rollout history`                   | Show Deployment revisions                         |
| `kubectl rollout history --revision=N`      | Inspect a specific revision                       |
| `kubectl rollout undo`                      | Roll back                                         |
| `kubectl rollout undo --to-revision=N`      | Roll back to specific revision                    |
| `kubectl rollout pause`                     | Pause rollout                                     |
| `kubectl rollout resume`                    | Resume rollout                                    |
| `kubectl rollout restart`                   | Restart Pods without changing application version |

---

# 36. Very Important Difference: Scale vs Rollout

These are completely different operations.

## Scale

```bash
kubectl scale deployment hotstar-app --replicas=5
```

Changes:

```text
3 Pods → 5 Pods
```

It does not necessarily mean:

```text
v1 → v2
```

## Rollout

```bash
kubectl apply -f deployment.yaml
```

with a changed image causes:

```text
v1 → v2
```

So remember:

```text
SCALE
   ↓
Number of Pods

ROLLOUT
   ↓
Application version/configuration
```

---

# 37. Rollback vs Restart

## Rollback

```bash
kubectl rollout undo deployment/hotstar-app
```

Means:

```text
Current version
      ↓
Previous version
```

## Restart

```bash
kubectl rollout restart deployment/hotstar-app
```

Means:

```text
Current version
      ↓
Restart Pods
      ↓
Same version
```

---

# 38. Rollback vs New Deployment

Suppose:

```text
v1.0.0
   ↓
v1.1.0
```

v1.1.0 fails.

### Emergency recovery

```bash
kubectl rollout undo deployment/hotstar-app
```

Result:

```text
v1.0.0
```

### Permanent fix

Create:

```text
v1.1.1
```

Then:

```bash
kubectl apply -f deployment.yaml
```

Result:

```text
v1.1.1
```

This gives us a clear release history:

```text
v1.0.0
   ↓
v1.1.0 ❌
   ↓
rollback
   ↓
v1.0.0
   ↓
v1.1.1 ✅
```

---

# 39. Troubleshooting Failed Rollout

If:

```bash
kubectl rollout status deployment/hotstar-app
```

does not complete, check:

```bash
kubectl get deployment hotstar-app
```

Then:

```bash
kubectl get pods
```

Then:

```bash
kubectl describe deployment hotstar-app
```

Then:

```bash
kubectl describe pod <pod-name>
```

Check logs:

```bash
kubectl logs <pod-name>
```

If there are multiple containers:

```bash
kubectl logs <pod-name> -c <container-name>
```

---

# 40. Common Rollout Problems

## ImagePullBackOff

```text
Pod
 |
 v
ImagePullBackOff
```

Possible reasons:

* Wrong image name
* Wrong image tag
* Private registry authentication
* Image doesn't exist

Check:

```bash
kubectl describe pod <pod-name>
```

---

## CrashLoopBackOff

```text
Pod
 |
 v
Application starts
 |
 v
Application crashes
 |
 v
Restart
 |
 v
Application crashes
```

Check:

```bash
kubectl logs <pod-name>
```

---

## Pods Not Ready

Check:

```bash
kubectl get pods
```

Then:

```bash
kubectl describe pod <pod-name>
```

Look at:

```text
Readiness probe
Events
Container state
```

---

# 41. Service and Deployment Selector

Our previous Hotstar issue is an excellent real-world example.

Our Service had:

```yaml
selector:
  app: springboot-app
```

but the Pods did not have matching labels.

Therefore:

```bash
kubectl get endpoints springboot-app-service
```

returned:

```text
<none>
```

The Pods were healthy:

```text
1/1 Running
```

but the Service had no backend.

The flow was:

```text
LoadBalancer
     |
     v
Service
     |
     | selector mismatch
     v
NO ENDPOINTS
     |
     X
Pods
```

This demonstrates an important DevOps lesson:

> A healthy Pod does not automatically mean the application is reachable.

---

# 42. Useful Daily Commands

## Cluster

```bash
kubectl cluster-info
```

Purpose:

Check Kubernetes cluster connectivity.

---

## Nodes

```bash
kubectl get nodes
```

Purpose:

Check worker node health.

---

## Deployments

```bash
kubectl get deployments
```

Purpose:

Check application Deployments.

---

## Pods

```bash
kubectl get pods
```

Purpose:

Check application Pods.

---

## Pods with details

```bash
kubectl get pods -o wide
```

Purpose:

Show Pod IP and node information.

---

## Services

```bash
kubectl get svc
```

Purpose:

Check Kubernetes Services and LoadBalancers.

---

## Endpoints

```bash
kubectl get endpoints
```

Purpose:

Check which Pods are registered behind Services.

For newer Kubernetes versions, also use:

```bash
kubectl get endpointslices
```

---

# 43. Enterprise Deployment Checklist

Before deployment:

```bash
kubectl get nodes
kubectl get pods
kubectl get deployment hotstar-app
```

Deploy:

```bash
kubectl apply -f deployment.yaml
```

Check rollout:

```bash
kubectl rollout status deployment/hotstar-app --timeout=180s
```

Check Pods:

```bash
kubectl get pods -o wide
```

Check Service:

```bash
kubectl get svc
```

Check endpoints:

```bash
kubectl get endpointslices
```

If application is unhealthy:

```bash
kubectl describe deployment hotstar-app
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

If required:

```bash
kubectl rollout undo deployment/hotstar-app
```

Verify recovery:

```bash
kubectl rollout status deployment/hotstar-app --timeout=180s
kubectl get deployment hotstar-app
kubectl get pods
```

---

# 44. Complete Hotstar Practical Lab

## Step 1 — Check current state

```bash
kubectl get deployment hotstar-app
kubectl get pods -o wide
```

---

## Step 2 — Check current image

```bash
kubectl get deployment hotstar-app \
  -o jsonpath='{.spec.template.spec.containers[*].image}'
```

---

## Step 3 — Scale to 5

```bash
kubectl scale deployment hotstar-app --replicas=5
```

Verify:

```bash
kubectl get deployment hotstar-app
kubectl get pods
```

---

## Step 4 — Scale back to 3

```bash
kubectl scale deployment hotstar-app --replicas=3
```

---

## Step 5 — Deploy a new image

Change the image in:

```text
deployment.yaml
```

For example:

```yaml
image: dockerperala/hotstar:v1.1.0
```

Apply:

```bash
kubectl apply -f deployment.yaml
```

---

## Step 6 — Watch rollout

```bash
kubectl rollout status deployment/hotstar-app \
  --timeout=180s
```

---

## Step 7 — Check history

```bash
kubectl rollout history deployment/hotstar-app
```

---

## Step 8 — Simulate an incident

Suppose the new version has an application problem.

Check:

```bash
kubectl get pods
kubectl logs <pod-name>
```

---

## Step 9 — Emergency rollback

```bash
kubectl rollout undo deployment/hotstar-app
```

Wait:

```bash
kubectl rollout status deployment/hotstar-app \
  --timeout=180s
```

---

## Step 10 — Confirm old version

```bash
kubectl get deployment hotstar-app \
  -o jsonpath='{.spec.template.spec.containers[*].image}'
```

---

## Step 11 — Fix the application

Build a corrected version:

```text
v1.1.1
```

Update:

```yaml
image: dockerperala/hotstar:v1.1.1
```

Deploy:

```bash
kubectl apply -f deployment.yaml
```

---

## Step 12 — Verify new version

```bash
kubectl rollout status deployment/hotstar-app \
  --timeout=180s
```

Then:

```bash
kubectl get deployment hotstar-app
kubectl get pods
```

---

# 45. Final Real-Time Scenario

Our complete Hotstar release lifecycle:

```text
                  HOTSTAR v1.0.0
                       |
                       |
                 3 Running Pods
                       |
                       v
                 Release v1.1.0
                       |
                       v
              kubectl apply
                       |
                       v
                Rolling Update
                       |
                       v
              rollout status
                       |
                +------+------+
                |             |
             SUCCESS        FAILURE
                |             |
                v             v
             v1.1.0      Investigation
                              |
                              v
                         Rollback
                              |
                              v
                           v1.0.0
                              |
                              |
                       Fix Application
                              |
                              v
                           v1.1.1
                              |
                              v
                       kubectl apply
                              |
                              v
                    rollout status
                              |
                              v
                           v1.1.1
```

---

# 46. The 10 Commands Every DevOps Engineer Should Know

```bash
kubectl get pods
```

Check Pods.

```bash
kubectl get deployment
```

Check Deployments.

```bash
kubectl apply -f deployment.yaml
```

Deploy/update configuration.

```bash
kubectl scale deployment hotstar-app --replicas=5
```

Scale Pods.

```bash
kubectl rollout status deployment/hotstar-app
```

Check/wait for rollout.

```bash
kubectl rollout history deployment/hotstar-app
```

View deployment history.

```bash
kubectl rollout undo deployment/hotstar-app
```

Rollback to previous revision.

```bash
kubectl rollout undo deployment/hotstar-app --to-revision=2
```

Rollback to a specific revision.

```bash
kubectl rollout restart deployment/hotstar-app
```

Restart Pods without changing the application version.

```bash
kubectl logs <pod-name>
```

Troubleshoot application logs.

---

# 47. Simple Memory Trick

Remember these five words:

```text
APPLY
  ↓
DEPLOY

STATUS
  ↓
WAIT / VERIFY

SCALE
  ↓
CHANGE POD COUNT

HISTORY
  ↓
SEE VERSIONS

UNDO
  ↓
ROLLBACK
```

And:

```text
RESTART
   ↓
Restart same version
```

---

# 48. Interview Explanation

### Q: What happens when you run `kubectl apply`?

Answer:

> `kubectl apply` sends the desired configuration from the YAML file to the Kubernetes API server. The Deployment controller compares the desired state with the current state and makes the required changes. If the Pod template changes, Kubernetes creates a new ReplicaSet and performs a rolling update.

---

### Q: How do you verify a deployment?

```bash
kubectl rollout status deployment/hotstar-app
```

Answer:

> It monitors the Deployment rollout and waits until the required Pods are successfully updated and ready.

---

### Q: How do you scale a Deployment?

```bash
kubectl scale deployment hotstar-app --replicas=5
```

Answer:

> This changes the desired number of replicas from the current value to five. The Deployment controller creates or removes Pods to reach that desired state.

---

### Q: How do you rollback?

```bash
kubectl rollout undo deployment/hotstar-app
```

Answer:

> It changes the Deployment back to its previous revision, allowing the application to recover from a failed release.

---

### Q: How do you rollback to a specific version?

```bash
kubectl rollout undo deployment/hotstar-app --to-revision=2
```

---

### Q: How do you see deployment history?

```bash
kubectl rollout history deployment/hotstar-app
```

---

### Q: What is the difference between rollback and restart?

Answer:

> Rollback changes the application to an earlier Deployment revision. Restart recreates the Pods while keeping the same Deployment configuration and application version.

---

# 49. Enterprise Best Practice

For a production environment:

```text
Developer
    |
    v
Git
    |
    v
Pull Request
    |
    v
Code Review
    |
    v
CI
    |
    v
Build + Test + Security Scan
    |
    v
Immutable Docker Image
    |
    v
Container Registry
    |
    v
CD / GitOps
    |
    v
Kubernetes
    |
    v
Rolling Update
    |
    v
Rollout Verification
    |
    +---- Healthy ---> Production
    |
    +---- Unhealthy -> Rollback
```

Use:

* Immutable image tags
* Git as source of truth
* Rolling Updates
* Readiness probes
* Liveness probes
* Deployment history
* Automated rollout verification
* Automated/controlled rollback
* Monitoring and alerting
* Least-privilege Kubernetes access
* Separate deployment and infrastructure responsibilities

Avoid relying on:

```text
latest
```

for production releases.

---

# 50. Final Summary

The most important commands are:

```bash
# Deploy
kubectl apply -f deployment.yaml

# Check deployment
kubectl get deployment hotstar-app

# Check Pods
kubectl get pods

# Scale
kubectl scale deployment hotstar-app --replicas=5

# Rollout verification
kubectl rollout status deployment/hotstar-app --timeout=180s

# Deployment history
kubectl rollout history deployment/hotstar-app

# Specific revision
kubectl rollout history deployment/hotstar-app --revision=2

# Rollback
kubectl rollout undo deployment/hotstar-app

# Rollback to specific revision
kubectl rollout undo deployment/hotstar-app --to-revision=2

# Restart same version
kubectl rollout restart deployment/hotstar-app

# Pause rollout
kubectl rollout pause deployment/hotstar-app

# Resume rollout
kubectl rollout resume deployment/hotstar-app

# Logs
kubectl logs <pod-name>

# Troubleshooting
kubectl describe pod <pod-name>
```

The key mental model is:

```text
                 DEPLOYMENT
                     |
          +----------+----------+
          |                     |
          v                     v
      ReplicaSet            ReplicaSet
       v1.0.0                 v1.1.0
          |                     |
        Pods                  Pods
          |                     |
          +----------+----------+
                     |
                  Service
                     |
               LoadBalancer
                     |
                  Users
```

And the release lifecycle:

```text
        v1.0.0
           |
           v
        APPLY
           |
           v
      Rolling Update
           |
           v
        v1.1.0
           |
       Problem?
        /     \
      YES      NO
       |        |
       v        v
    UNDO     Production
       |
       v
    v1.0.0
       |
       v
   Fix application
       |
       v
    v1.1.1
       |
       v
     APPLY
       |
       v
    ROLLOUT
       |
       v
   Production
```

**Core rule to remember:**

> `kubectl apply` changes/deploys the desired state.
> `kubectl rollout status` verifies the rollout.
> `kubectl scale` changes the number of Pods.
> `kubectl rollout history` shows versions.
> `kubectl rollout undo` goes back to a previous revision.
> To return to a fixed newer version, deploy that version explicitly through Git/CI/CD.
