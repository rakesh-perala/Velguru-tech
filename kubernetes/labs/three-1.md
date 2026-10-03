# 🚀 Hotstar EKS Kubernetes — Real-Time Beginner to Production Labs

> **Project:** Hotstar Application on AWS EKS
> **Namespace:** `default`
> **AWS Region:** `ap-south-1`
> **Application:** Hotstar
> **Container Port:** `8080`
> **Deployment:** `hotstar-deployment`
> **Service:** `hotstar-service`

---

# 🔥 First Understand Kubernetes With a Real-Life Example

Before learning Kubernetes commands, let's understand one simple example.

Imagine you are running a **restaurant**.

```text
                    RESTAURANT
                        |
             +----------+----------+
             |                     |
          Worker 1              Worker 2
             |                     |
          Customers             Customers
```

Now imagine suddenly **100 customers** arrive.

Two workers may not be enough.

So you hire more workers:

```text
Before:

Worker 1
Worker 2


After:

Worker 1
Worker 2
Worker 3
Worker 4
Worker 5
```

This is basically **scaling**.

Now imagine Worker 3 is sick.

You don't close the restaurant.

You replace Worker 3.

That's **self-healing**.

Now imagine you change the restaurant menu.

You don't fire every worker at the same time.

You gradually update them.

That's a **rolling update**.

Now imagine the new menu has a serious mistake.

You restore the previous menu.

That's **rollback**.

Now imagine Worker 4 is standing in the restaurant but hasn't finished preparing food.

You tell the customers:

> "Don't give orders to Worker 4 yet."

That's **readiness**.

Now imagine Worker 5 completely stops responding.

The manager checks:

> "Is this worker actually alive?"

If not, replace/restart the worker.

That's **liveness**.

---

# 🧠 Now Map the Restaurant to Kubernetes

```text
Restaurant Example          Kubernetes
------------------------------------------------
Restaurant                  Application
Worker                      Pod
Manager                     Kubernetes Controller
Number of workers           Replicas
Hiring workers              Scaling Out
Removing workers            Scaling In
Replacing sick worker      Self-Healing
Changing menu gradually     Rolling Update
Restoring old menu          Rollback
"Ready for customers?"      Readiness Probe
"Are you alive?"             Liveness Probe
Restaurant entrance          Service
```

Now Kubernetes becomes much easier.

---

# 1️⃣ What Is a Pod?

Think about a **worker** in our restaurant.

A worker performs the actual work.

In Kubernetes:

```text
Worker
   ↓
Pod
```

Our Hotstar application runs inside a Pod.

```text
Pod
└── hotstar-container
       └── Tomcat
             └── Hotstar application
```

Our application listens on:

```text
8080
```

---

# 2️⃣ What Is a Deployment?

Now imagine the restaurant owner tells the manager:

> "I always want 2 workers available."

The manager continuously watches the workers.

If one worker disappears:

```text
Required workers = 2

Current workers = 1

Manager:
"One worker is missing!"

        ↓

Create replacement worker
```

In Kubernetes:

```text
Deployment
      ↓
ReplicaSet
      ↓
Pods
```

Our Deployment:

```text
hotstar-deployment
```

---

# 3️⃣ Desired State vs Actual State

This is one of the most important Kubernetes concepts.

Imagine the manager has a notebook:

```text
Required workers = 2
```

But suddenly:

```text
Worker 1
Worker 2
Worker 3
```

There are 3 workers.

The manager says:

> "I only need 2."

So one worker is removed.

Now imagine:

```text
Worker 1
```

Only one worker remains.

The manager says:

> "I need 2!"

So a replacement is created.

Kubernetes does the same thing.

```text
Desired State
      |
      | compare
      v
Actual State
      |
      v
Controller takes action
```

---

# 🧪 LAB 01 — Deployment Baseline

Command:

```bash
kubectl get deployment hotstar-deployment
```

### REAL OUTPUT

```text
NAME                 READY   UP-TO-DATE   AVAILABLE   AGE
hotstar-deployment   2/2     2            2
```

Think like the restaurant manager:

```text
Manager wants: 2 workers

Available:
Worker 1 ✅
Worker 2 ✅

Result:
2/2
```

---

# 4️⃣ Scaling Out

## Real-Life Example

Imagine our restaurant normally has:

```text
2 workers
```

Friday evening comes.

Customers increase.

Two workers cannot handle everything.

So the manager says:

> "I need 5 workers."

```text
2 workers
   ↓
5 workers
```

This is **Scale Out**.

---

# 🧪 LAB 02 — Scale 2 → 3

Command:

```bash
kubectl scale deployment hotstar-deployment --replicas=3
```

### REAL OUTPUT

```text
NAME                 READY   UP-TO-DATE   AVAILABLE
hotstar-deployment   3/3     3            3
```

Kubernetes created another Pod.

```text
Before:

Pod 1
Pod 2


After:

Pod 1
Pod 2
Pod 3
```

---

# 5️⃣ Scaling Out 3 → 5

Command:

```bash
kubectl scale deployment hotstar-deployment --replicas=5
```

### REAL OUTPUT

```text
hotstar-deployment   5/5   5   5
```

Now:

```text
Pod 1
Pod 2
Pod 3
Pod 4
Pod 5
```

---

# 6️⃣ Scaling In

Now imagine the restaurant becomes quiet.

There are too many workers.

The manager says:

> "We only need 2 workers."

```text
5 workers
   ↓
2 workers
```

This is **Scale In**.

Command:

```bash
kubectl scale deployment hotstar-deployment --replicas=2
```

### REAL OUTPUT

```text
hotstar-deployment   2/2   2   2
```

---

# 🧠 Important Scaling Lesson

Scaling changes **how many Pods** we have.

```text
Scale Out:

2 → 3 → 5


Scale In:

5 → 3 → 2
```

But scaling does NOT automatically guarantee:

```text
Pod 1 → Node A
Pod 2 → Node B
Pod 3 → Node C
```

Our real lab showed that both remaining Pods could end up on the same node.

Later we will learn:

```text
Pod Anti-Affinity
Topology Spread Constraints
Multi-AZ
PodDisruptionBudget
```

---

# 7️⃣ Self-Healing

## Real-Life Example

Restaurant has:

```text
Worker 1
Worker 2
```

Worker 2 suddenly leaves.

Now:

```text
Current = 1
Required = 2
```

The manager immediately says:

> "I need another worker."

A replacement worker arrives.

```text
Worker 1
Worker 2 ❌

        ↓

Worker 1
Worker 3 ✅
```

Kubernetes works the same way.

---

# 🧪 LAB — Delete a Pod

We intentionally deleted:

```bash
kubectl delete pod hotstar-deployment-8459ff5fb9-tphr2
```

Kubernetes detected:

```text
Desired = 2
Actual  = 1
```

So it created a replacement.

### REAL OUTPUT

```text
hotstar-deployment-8459ff5fb9-qvjdl   1/1 Running   0
hotstar-deployment-8459ff5fb9-whn54   1/1 Running   0
```

---

# 🧠 Very Important

Kubernetes does NOT say:

> "I must bring the same Pod back."

It says:

> "I need the desired state."

Therefore:

```text
Old Pod
   ↓
Deleted

New Pod
   ↓
Created
```

The new Pod can have:

```text
Different Pod Name
Different Pod IP
Different Start Time
```

That is normal.

---

# 8️⃣ Rolling Update

## Real-Life Example

Imagine a restaurant has:

```text
5 workers
```

You want to teach them a new process.

Would you send all 5 workers away at once?

No.

Because:

```text
5 workers leave
↓
Nobody serves customers
↓
Restaurant unavailable
```

Instead:

```text
Worker 1 → updated
Worker 2 → updated
Worker 3 → updated
Worker 4 → updated
Worker 5 → updated
```

One by one / gradually.

That is a **Rolling Update**.

---

# 🧠 Kubernetes Rolling Update

```text
OLD VERSION

Pod 1
Pod 2


        ↓

NEW VERSION

Pod 3
Pod 4


        ↓

Old Pods gradually removed


        ↓

NEW VERSION

Pod 3
Pod 4
```

The exact rollout behavior depends on Deployment strategy settings such as `maxSurge` and `maxUnavailable`.

---

# 9️⃣ Intentional Bad Image

Now we created a real failure.

We changed:

```text
dockerperala/hotstar
```

to:

```text
dockerperala/hotstar:DOES-NOT-EXIST
```

Command:

```bash
kubectl set image deployment/hotstar-deployment \
hotstar-container=dockerperala/hotstar:DOES-NOT-EXIST
```

Kubernetes accepted the Deployment update.

But then the node tried to download the image.

The registry said:

> "I don't have this image tag."

---

# 🔥 REAL FAILURE

```text
hotstar-deployment-85b97b6746-qnh5t
0/1
ImagePullBackOff
```

Other Pods remained healthy:

```text
1/1 Running
1/1 Running
```

This is a very important RollingUpdate behavior.

Kubernetes did not immediately destroy every healthy Pod.

---

# 🔎 Troubleshooting

Command:

```bash
kubectl describe pod hotstar-deployment-85b97b6746-qnh5t
```

Events showed:

```text
Pulling image "dockerperala/hotstar:DOES-NOT-EXIST"

Failed to pull image

not found

ErrImagePull

ImagePullBackOff
```

---

# 🧠 RCA

### Problem

New Pod could not start.

### Evidence

```text
ImagePullBackOff
```

### Root Cause

```text
dockerperala/hotstar:DOES-NOT-EXIST
```

does not exist in the registry.

### Fix

Restore a valid image.

---

# 🔟 Rollback

## Real-Life Example

Restaurant changed the menu.

Customers complain because the new menu is broken.

Manager says:

> "Restore yesterday's menu."

That's rollback.

Kubernetes:

```bash
kubectl rollout undo deployment/hotstar-deployment
```

Then:

```bash
kubectl rollout status deployment/hotstar-deployment
```

### REAL OUTPUT

```text
deployment "hotstar-deployment" successfully rolled out
```

Final:

```text
hotstar-deployment   2/2   2   2
```

---

# 1️⃣1️⃣ Readiness Probe

This is where many beginners get confused.

Let's use our restaurant example again.

Imagine Worker 3 arrives at the restaurant.

Worker 3 is alive.

But Worker 3 is still preparing food.

Should the manager send customers to Worker 3?

No.

The manager asks:

> "Are you ready to serve customers?"

Worker:

> "Not yet."

Manager:

> "Okay. I won't send customers to you."

This is **Readiness**.

---

# 🧠 Kubernetes Readiness

Readiness asks:

> **Can this Pod receive traffic?**

It does NOT primarily ask:

> "Is the process alive?"

Our Hotstar application has:

```text
/hotstar/
```

and we proved it returns:

```text
HTTP 200
```

So our readiness probe is:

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

# 🧪 Readiness Healthy Example

```text
Kubernetes
    |
    | GET /hotstar/
    ↓
Hotstar Pod
    |
    | HTTP 200
    ↓
"Yes, I am ready!"
    |
    ↓
Ready = True
```

Our real healthy output:

```text
Ready: True
Restart Count: 0
```

---

# 1️⃣2️⃣ Intentional Readiness Failure

Now we intentionally changed:

```text
/hotstar/
```

to:

```text
/wrong-hotstar/
```

The application itself was still healthy.

We proved:

```bash
kubectl exec -it <pod> -- \
curl -I http://localhost:8080/hotstar/
```

### REAL OUTPUT

```text
HTTP/1.1 200
```

But Kubernetes was checking:

```text
/wrong-hotstar/
```

That returned:

```text
404
```

---

# 🔥 REAL READINESS FAILURE

Pod:

```text
0/1 Running 0
```

This is extremely important.

Read it carefully:

```text
0/1
```

means:

```text
Container exists
Container is Running
But Pod is NOT Ready
```

And:

```text
RESTARTS = 0
```

means the container was NOT restarted.

---

# 🔎 Readiness RCA

`kubectl describe pod` showed:

```text
Ready: False
```

and:

```text
Readiness:
http-get http://:8080/wrong-hotstar/
```

Events:

```text
Readiness probe failed:
HTTP probe failed with statuscode: 404
```

But actual application:

```text
/hotstar/ → 200
```

Therefore:

```text
Application = Healthy
Probe        = Wrong
```

### Root Cause

> The readiness probe was configured with the wrong application endpoint.

---

# 🧠 Readiness In One Sentence

> **Readiness decides whether Kubernetes should send traffic to the Pod.**

Remember:

```text
READY?
   |
   +---- YES → Send traffic
   |
   +---- NO  → Don't send normal Service traffic
```

---

# 1️⃣3️⃣ Readiness Recovery

We changed:

```text
/wrong-hotstar/
```

back to:

```text
/hotstar/
```

Dry-run:

```bash
kubectl apply --dry-run=client -f deployment.yaml
```

REAL OUTPUT:

```text
deployment.apps/hotstar-deployment configured (dry run)
```

Apply:

```bash
kubectl apply -f deployment.yaml
```

REAL OUTPUT:

```text
deployment.apps/hotstar-deployment configured
```

Rollout:

```bash
kubectl rollout status deployment/hotstar-deployment
```

REAL OUTPUT:

```text
deployment "hotstar-deployment" successfully rolled out
```

Final:

```text
hotstar-deployment   2/2   2   2
```

Pods:

```text
1/1 Running 0
1/1 Running 0
```

---

# 1️⃣4️⃣ Liveness Probe

Now let's use the restaurant example again.

Worker 5 is supposed to serve customers.

But suddenly:

```text
Worker 5
```

stops responding completely.

The manager asks:

> "Worker 5, are you alive?"

No response.

Manager checks again.

Still no response.

The manager decides:

> "This worker is unhealthy. Restart/replace the worker."

This is **Liveness**.

---

# 🧠 Liveness in Kubernetes

Liveness asks:

> **Is the container still alive/healthy?**

If the liveness check repeatedly fails, Kubernetes can restart the container.

---

# 🆚 Readiness vs Liveness

Think of two questions.

### Readiness

Manager asks:

> "Can you serve customers?"

```text
NO
 ↓
Don't send customers
```

Worker stays alive.

---

### Liveness

Manager asks:

> "Are you alive?"

```text
NO
 ↓
Restart the worker
```

---

# ⭐ Easy Memory Trick

```text
READINESS
=========
"READY to receive traffic?"


LIVENESS
========
"ALIVE or not?"
```

Or:

```text
Readiness → Traffic
Liveness  → Restart
```

---

# 🧠 Example

Suppose Hotstar Pod is:

```text
Running
```

but application is temporarily not ready.

Readiness:

```text
FAIL
 ↓
Pod becomes NotReady
 ↓
No normal Service traffic
 ↓
Container remains running
```

Liveness:

```text
FAIL repeatedly
 ↓
Kubernetes restarts container
```

---

# 1️⃣5️⃣ Liveness YAML

Our intended configuration is:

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

---

# 🧠 Meaning of Each Setting

## initialDelaySeconds

```yaml
initialDelaySeconds: 30
```

Real-life:

> Give the new worker 30 seconds to get ready before judging whether they are alive.

---

## periodSeconds

```yaml
periodSeconds: 20
```

Real-life:

> Check the worker every 20 seconds.

---

## timeoutSeconds

```yaml
timeoutSeconds: 2
```

Real-life:

> If the worker doesn't answer within 2 seconds, consider that check failed.

---

## failureThreshold

```yaml
failureThreshold: 3
```

Real-life:

> Don't fire the worker because of one missed response. Check multiple times.

Three consecutive failures can trigger the liveness failure behavior.

---

# 1️⃣6️⃣ Our Liveness YAML Error

This is our **current checkpoint**.

We accidentally placed:

```yaml
failureThreshold: 3
```

at the wrong level.

Incorrect:

```yaml
spec:
  template:
    spec:
      failureThreshold: 3
```

Kubernetes doesn't understand that field there.

Correct:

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

---

# 🔥 REAL ERROR

We ran:

```bash
kubectl apply -f deployment.yaml
```

and Kubernetes returned:

```text
strict decoding error:
unknown field "spec.template.spec.failureThreshold"
```

---

# 🧠 Why Did This Happen?

Look at the hierarchy.

Wrong:

```text
Pod spec
└── failureThreshold ❌
```

Correct:

```text
Pod spec
└── containers
    └── hotstar-container
        └── livenessProbe
            └── failureThreshold ✅
```

This is why Kubernetes YAML indentation and hierarchy are extremely important.

---

# ⚠️ Client Dry-Run vs Server

We first ran:

```bash
kubectl apply --dry-run=client -f deployment.yaml
```

and received:

```text
deployment.apps/hotstar-deployment configured (dry run)
```

But actual apply failed.

This taught us:

```text
Client dry-run
      ↓
Local validation
      ↓
May not catch every API-server schema issue
```

For stronger validation:

```bash
kubectl apply --dry-run=server -f deployment.yaml
```

This asks the Kubernetes API server to validate the manifest without actually changing the cluster.

---

# 🛡️ Did Our Bad YAML Destroy the Application?

No.

The API server rejected the invalid request.

Our existing Deployment remained:

```text
2/2
```

Pods remained:

```text
1/1 Running 0
1/1 Running 0
```

So:

```text
Invalid manifest
      ↓
API server rejects request
      ↓
Existing deployment remains
      ↓
Application continues running
```

---

# 🧠 Complete Story of Our Labs

Now put everything together.

```text
                    HOTSTAR EKS
                         |
                         v
                   Deployment
                         |
              +----------+----------+
              |                     |
              v                     v
           Scaling               Self-Healing
              |                     |
       More/Fewer Pods       Missing Pod → New Pod
              |
              v
        Rolling Update
              |
              v
        New Version
              |
       +------+------+
       |             |
    Healthy        Bad Image
       |             |
       |        ImagePullBackOff
       |             |
       |            RCA
       |             |
       |          Rollback
       |             |
       +------+------+
              |
              v
        Readiness Probe
              |
        +-----+------+
        |            |
      HTTP 200      HTTP 404
        |            |
      Ready        NotReady
                     |
                  RCA/Fix
                     |
                     v
              Readiness Recovery
                     |
                     v
               Liveness Probe
                     |
                     v
              Current checkpoint
```

---

# 🏆 Most Important Mental Model

Imagine Kubernetes as a very smart restaurant manager.

```text
Deployment
=
Manager decides how many workers should exist.


ReplicaSet
=
Manager makes sure the required number exists.


Pod
=
Worker doing the actual application work.


Service
=
Customer entrance / traffic routing.


Scaling
=
Hire or reduce workers.


Self-Healing
=
Replace missing worker.


Rolling Update
=
Update workers gradually.


Rollback
=
Return to previous working version.


Readiness
=
"Are you ready to serve customers?"


Liveness
=
"Are you alive?"
```

---

# 🔥 Troubleshooting Mindset

When something goes wrong, don't immediately change things.

First ask:

```text
WHAT happened?
```

Then:

```text
WHERE did it happen?
```

Then:

```text
WHY did it happen?
```

Then collect evidence.

```text
kubectl get
        ↓
kubectl describe
        ↓
kubectl logs
        ↓
kubectl get events
        ↓
Application curl/test
```

Then:

```text
Root Cause
    ↓
Fix
    ↓
Dry Run
    ↓
Apply
    ↓
Rollout
    ↓
Validation
```

---

# 🧠 Production RCA Template

Whenever there is an incident, document:

```text
Problem:
What happened?

Impact:
What was affected?

Evidence:
What commands/logs/events prove it?

Root Cause:
Why did it happen?

Fix:
What did we change?

Validation:
How did we confirm recovery?

Prevention:
How do we stop it happening again?
```

---

# 🎯 Interview Cheat Sheet

### What is Deployment?

A Kubernetes Deployment manages application Pods and maintains the desired replica state while supporting controlled updates.

### What is scaling?

Changing the number of application replicas.

### What is self-healing?

Kubernetes controllers continuously work toward the desired state. If a managed Pod disappears, a replacement can be created.

### What is RollingUpdate?

Gradually replacing old application Pods with new Pods.

### What is rollback?

Returning a Deployment to a previous revision.

### What is readiness?

Determines whether a Pod should be considered ready to receive normal Service traffic.

### What is liveness?

Determines whether a container is considered healthy enough to continue running; repeated failures can result in container restart.

### Readiness vs Liveness?

```text
Readiness → Traffic decision
Liveness  → Restart decision
```

### What is ImagePullBackOff?

Kubernetes cannot successfully obtain the configured image and backs off before retrying.

### How do you troubleshoot a failed Pod?

```bash
kubectl get pods
kubectl describe pod <pod>
kubectl logs <pod>
kubectl get events
```

Then test the application itself.

---

# 📌 Current Project Status

```text
✅ Deployment
✅ Scaling Out
✅ Scaling In
✅ Self-Healing
✅ Rolling Update
✅ Intentional Bad Image
✅ ImagePullBackOff RCA
✅ Rollback
✅ Rollout History
✅ Readiness Probe
✅ Intentional Readiness Failure
✅ Readiness RCA
✅ Readiness Recovery
🔄 Liveness Probe — configuration in progress
🔥 Liveness intentional failure — NOT YET DONE
```

---

# 🚀 Next Lab

We will continue from exactly here.

```text
Current:
Liveness YAML field-placement error
        ↓
Fix YAML
        ↓
Server-side dry-run
        ↓
Apply
        ↓
Healthy Liveness baseline
        ↓
Verify probe
        ↓
🔥 Intentional Liveness Failure
        ↓
Observe RESTARTS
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

We will **not assume** the liveness lab is complete until we actually see the real output from the EKS cluster.

---

# 🔥 Final Rule

## ERROR IS NOT FAILURE — ERROR IS THE LAB.

Don't memorize:

```text
kubectl command
```

Understand:

```text
What happened?
        ↓
Why?
        ↓
What evidence proves it?
        ↓
What did Kubernetes do?
        ↓
How do I recover?
        ↓
How do I prevent it?
```

That is how we learn Kubernetes like a real production DevOps engineer.
