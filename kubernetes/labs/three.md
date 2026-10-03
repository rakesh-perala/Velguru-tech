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
```
