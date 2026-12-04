# Kubernetes CrashLoopBackOff – Complete Hands-on Troubleshooting Labs

## Project Overview

This project demonstrates six real-world Kubernetes CrashLoopBackOff troubleshooting scenarios.

We intentionally create application failures inside Kubernetes Pods, investigate the errors using Kubernetes commands, identify root causes, fix the YAML configurations, and validate the applications.

These scenarios are useful for:

- DevOps Engineers
- Kubernetes Administrators
- Cloud Engineers
- Production Support Engineers
- Senior DevOps Interviews
- Kubernetes Trainers

## Lab Environment

| Component | Version / Details |
|---|---|
| Operating System | Ubuntu 26.04 WSL |
| Kubernetes | v1.35.8 |
| Minikube | v1.39.0 |
| Container Runtime | containerd |
| kubectl | Kubernetes CLI |
| Namespace | crashloop-labs |

## What is CrashLoopBackOff?

CrashLoopBackOff is a Kubernetes container state indicating that a container repeatedly starts, crashes, and is restarted.

Kubernetes waits progressively longer between restart attempts to avoid continuously restarting a failing container.

### How it happens

1. Kubernetes creates a Pod.
2. The container starts.
3. The application encounters an error.
4. The application process exits or the container is terminated.
5. Kubernetes attempts to restart the container.
6. The container fails again.
7. Kubernetes increases the delay between restart attempts.

### CrashLoopBackOff flow

```text
       Pod Created
            |
            v
      Container Starts
            |
            v
      Application Runs
            |
            v
      Application Error
            |
            v
      Container Exits
            |
            v
     Kubernetes Restarts
            |
            v
       Container Fails
            |
            v
     CrashLoopBackOff
            |
            v
    Investigate Root Cause
            |
            v
       Apply the Fix
            |
            v
      Container Running
```

## Important Kubernetes Troubleshooting Commands

Check Pods:

```bash
kubectl get pods
```

Check Pods in a specific namespace:

```bash
kubectl get pods -n crashloop-labs
```

Watch Pod status:

```bash
kubectl get pods -n crashloop-labs -w
```

Get detailed Pod information:

```bash
kubectl describe pod POD_NAME -n crashloop-labs
```

Check application logs:

```bash
kubectl logs POD_NAME -n crashloop-labs
```

Check previous container logs:

```bash
kubectl logs POD_NAME -n crashloop-labs --previous
```

Check events:

```bash
kubectl get events -n crashloop-labs --sort-by=.metadata.creationTimestamp
```

Check container restart count:

```bash
kubectl get pods -n crashloop-labs
```

Check container exit code:

```bash
kubectl get pod POD_NAME -n crashloop-labs -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}'
```

Check current container state:

```bash
kubectl get pod POD_NAME -n crashloop-labs -o jsonpath='{.status.containerStatuses[0].state}'
```

**Important:** `kubectl describe pod` is one of the most useful commands when troubleshooting Kubernetes application failures. It displays container states, restart counts, probes, resource limits and events.

---

# Lab Setup – Create a Dedicated Namespace

We create a separate namespace to isolate our troubleshooting labs from existing Kubernetes workloads.

### Step 1: Create namespace

```bash
kubectl create namespace crashloop-labs
```

### Step 2: Verify namespace

```bash
kubectl get namespaces
```

Expected output includes:

```text
NAME             STATUS
default          Active
kube-system      Active
crashloop-labs   Active
```

### Why do we create a separate namespace?

- Keeps lab resources isolated.
- Avoids modifying existing applications.
- Makes troubleshooting easier.
- Allows independent cleanup of lab resources.

All six labs use the `crashloop-labs` namespace.

---

# LAB 1 – Misconfigured Liveness Probe

## 1. Scenario

An application is running inside a Kubernetes Pod, but Kubernetes repeatedly restarts the container.

The reason is an incorrectly configured liveness probe.

A liveness probe checks whether an application is still healthy.

If the liveness probe repeatedly fails, Kubernetes restarts the container.

## 2. Create the YAML file

File name:

`wrong-probe-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: wrong-probe-demo
  namespace: crashloop-labs
spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
      livenessProbe:
        httpGet:
          path: /healthz
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 5
        failureThreshold: 3
```

## 3. Understand the YAML

| Configuration | Explanation |
|---|---|
| apiVersion | Kubernetes API version |
| kind | Resource type |
| metadata.name | Pod name |
| namespace | Namespace where Pod is created |
| image | Nginx container image |
| containerPort | Application container port |
| livenessProbe | Checks whether the container is healthy |
| httpGet | Performs an HTTP health check |
| path | URL path used for the health check |
| port | HTTP port |
| initialDelaySeconds | Initial delay before probe starts |
| periodSeconds | Time between probe checks |
| failureThreshold | Consecutive failures before action |

## 4. Deploy the Pod

```bash
kubectl apply -f wrong-probe-pod.yaml
```

Watch the Pod:

```bash
kubectl get pods -n crashloop-labs -w
```

Expected status after repeated failures:

```text
NAME               READY   STATUS             RESTARTS
wrong-probe-demo   0/1     CrashLoopBackOff   6
```

Restart count and timing can vary.

## 5. Troubleshooting

Run:

```bash
kubectl describe pod wrong-probe-demo -n crashloop-labs
```

Important output:

```text
Liveness: http-get http://:80/healthz
```

Events:

```text
Warning  Unhealthy
Liveness probe failed: HTTP probe failed with statuscode: 404

Normal   Killing
Container nginx failed liveness probe, will be restarted
```

## 6. Why did the error happen?

The default Nginx image serves its default web page at `/`.

However, our liveness probe checks:

`/healthz`

The default Nginx configuration does not provide this endpoint.

Therefore:

1. Kubernetes sends an HTTP request to `/healthz`.
2. Nginx responds with HTTP 404.
3. The liveness probe fails.
4. After the configured consecutive failures, Kubernetes restarts the container.
5. The restart cycle eventually results in CrashLoopBackOff.

## 7. Root Cause Analysis (RCA)

**Root Cause:** Incorrect liveness probe URL.

The application was running, but Kubernetes was checking a URL that did not exist.

## 8. Fix the YAML

Change:

```yaml
path: /healthz
```

To:

```yaml
path: /
```

Complete corrected YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: wrong-probe-demo
  namespace: crashloop-labs
spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
      livenessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 5
        failureThreshold: 3
```

## 9. Recreate the Pod

```bash
kubectl delete pod wrong-probe-demo -n crashloop-labs

kubectl apply -f wrong-probe-pod.yaml
```

Validate:

```bash
kubectl get pods -n crashloop-labs
```

Expected output:

```text
NAME               READY   STATUS    RESTARTS
wrong-probe-demo   1/1     Running   0
```

## 10. Important Interview Concepts

**Liveness Probe:** Checks whether a container should be restarted.

**Readiness Probe:** Checks whether a container is ready to receive traffic.

**Startup Probe:** Gives slow-starting applications additional time to start before liveness or readiness checks take effect.

**Important:** A readiness probe failure removes the Pod from ready service endpoints; it does not by itself restart the container.

---

# LAB 2 – Wrong Entrypoint / Command

## 1. Scenario

An application container starts but immediately exits because the configured command terminates with a non-zero exit code.

Kubernetes keeps restarting the container.

This can happen because of:

- Incorrect startup commands.
- Wrong entrypoint.
- Incorrect application arguments.
- Startup scripts that exit unexpectedly.
- Application processes that terminate.

## 2. Create YAML file

File name:

`wrong-command-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: wrong-command-demo
  namespace: crashloop-labs
spec:
  containers:
    - name: nginx
      image: nginx:latest
      command: ["/bin/sh", "-c"]
      args:
        - "echo Application starting...; sleep 5; exit 1"
```

## 3. Understand the YAML

| Field | Explanation |
|---|---|
| command | Overrides the image ENTRYPOINT |
| args | Overrides the image CMD arguments |
| /bin/sh | Linux shell |
| -c | Executes the supplied command string |
| echo | Prints a message |
| sleep 5 | Waits for five seconds |
| exit 1 | Exits with an error status |

## 4. Deploy the Pod

```bash
kubectl apply -f wrong-command-pod.yaml
```

Watch:

```bash
kubectl get pods -n crashloop-labs -w
```

The Pod will repeatedly restart and eventually enter CrashLoopBackOff.

## 5. Troubleshooting

Check logs:

```bash
kubectl logs wrong-command-demo -n crashloop-labs
```

Expected output:

```text
Application starting...
```

Describe the Pod:

```bash
kubectl describe pod wrong-command-demo -n crashloop-labs
```

Important output:

```text
Command:
  /bin/sh
  -c

Args:
  echo Application starting...; sleep 5; exit 1

State:          Terminated
Reason:         Error
Exit Code:      1

Restart Count:  4
```

The exact restart count can vary.

## 6. Why did the error happen?

The configured command runs:

```bash
echo Application starting...
sleep 5
exit 1
```

The command intentionally exits with status code 1.

Linux exit codes:

| Exit Code | Meaning |
|---|---|
| 0 | Successful execution |
| 1 | General error |
| 127 | Command not found |
| 137 | Commonly associated with SIGKILL/OOM termination |
| 143 | Commonly associated with SIGTERM |

Because the application process exits with a non-zero status, Kubernetes restarts the container.

## 7. Root Cause Analysis

**Root Cause:** The container startup command terminates instead of keeping the application process running.

The container does not have a long-running foreground application process.

## 8. Fix the YAML

We need to start Nginx in the foreground.

Corrected YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: wrong-command-demo
  namespace: crashloop-labs
spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80
      command: ["/bin/sh", "-c"]
      args:
        - "nginx -g 'daemon off;'"
```

### Why use daemon off?

Normally, Nginx can run as a background daemon.

Containers should generally have their main application process running in the foreground.

`daemon off;` keeps Nginx running in the foreground so the container remains alive.

## 9. Recreate the Pod

```bash
kubectl delete pod wrong-command-demo -n crashloop-labs

kubectl apply -f wrong-command-pod.yaml
```

Validate:

```bash
kubectl get pods -n crashloop-labs
```

Expected:

```text
NAME                 READY   STATUS    RESTARTS
wrong-command-demo   1/1     Running   0
```

Describe:

```bash
kubectl describe pod wrong-command-demo -n crashloop-labs
```

Expected container state:

```text
State:      Running
Ready:      True
Restart Count: 0
```

## 10. Important Interview Concepts

- Docker ENTRYPOINT defines the executable.
- Docker CMD provides default arguments or a default command.
- Kubernetes `command` overrides ENTRYPOINT.
- Kubernetes `args` overrides CMD arguments.
- Containers should run a suitable foreground process.
- A process that exits can cause a container restart.

---

# LAB 3 – Insufficient Resources (OOMKilled)

## 1. Scenario

An application needs more memory than the container's configured memory limit.

The application gets terminated by the Linux out-of-memory mechanism.

Kubernetes reports the container as OOMKilled.

OOM means Out Of Memory.

## 2. Create YAML file

File name:

`oom-demo-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom-demo
  namespace: crashloop-labs
spec:
  containers:
    - name: memory-demo
      image: python:3.12-alpine
      command: ["/bin/sh", "-c"]
      args:
        - "python -c \"x = bytearray(100 * 1024 * 1024); print('Memory allocated successfully'); import time; time.sleep(300)\""
      resources:
        requests:
          memory: "16Mi"
        limits:
          memory: "32Mi"
```

## 3. Understand the YAML

| Configuration | Explanation |
|---|---|
| python:3.12-alpine | Python container image |
| bytearray | Allocates memory |
| 100 * 1024 * 1024 | Approximately 100 MiB |
| requests.memory | Memory requested for scheduling |
| limits.memory | Maximum memory the container may use |

### Memory request vs memory limit

**Memory request:** The amount Kubernetes uses when scheduling the Pod.

**Memory limit:** The maximum memory the container is allowed to use.

## 4. Deploy the Pod

```bash
kubectl apply -f oom-demo-pod.yaml
```

Watch:

```bash
kubectl get pods -n crashloop-labs -w
```

Expected status may include:

```text
NAME       READY   STATUS      RESTARTS
oom-demo   0/1     OOMKilled   0
oom-demo   0/1     Error       1
oom-demo   0/1     CrashLoopBackOff
```

The exact intermediate states and restart counts can vary.

## 5. Troubleshooting

Run:

```bash
kubectl describe pod oom-demo -n crashloop-labs
```

Important output:

```text
Last State:     Terminated
Reason:         OOMKilled
Exit Code:      137

Restart Count:  2
```

Resource configuration:

```text
Requests:
  memory: 16Mi

Limits:
  memory: 32Mi
```

## 6. Why did the error happen?

Our Python application attempts to allocate approximately 100 MiB.

But the container memory limit is only 32 MiB.

The application exceeds its memory limit.

The Linux kernel terminates the process.

Kubernetes reports:

`Reason: OOMKilled`

## 7. Root Cause Analysis

**Root Cause:** The application's memory requirement exceeds its container memory limit.

The container is configured for 32 MiB, but the application attempts to allocate approximately 100 MiB.

## 8. Fix the YAML

Increase the memory request and limit.

Corrected YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom-demo
  namespace: crashloop-labs
spec:
  containers:
    - name: memory-demo
      image: python:3.12-alpine
      command: ["/bin/sh", "-c"]
      args:
        - "python -c \"x = bytearray(100 * 1024 * 1024); print('Memory allocated successfully'); import time; time.sleep(300)\""
      resources:
        requests:
          memory: "64Mi"
        limits:
          memory: "256Mi"
```

## 9. Recreate the Pod

```bash
kubectl delete pod oom-demo -n crashloop-labs

kubectl apply -f oom-demo-pod.yaml
```

Validate:

```bash
kubectl get pods -n crashloop-labs
```

Expected:

```text
NAME       READY   STATUS    RESTARTS
oom-demo   1/1     Running   0
```

Describe:

```bash
kubectl describe pod oom-demo -n crashloop-labs
```

Check that the memory limit is now 256Mi and the container is Running.

## 10. Important Interview Concepts

- OOMKilled means a container was terminated because of memory exhaustion.
- Exit code 137 commonly indicates SIGKILL.
- Memory requests influence scheduling.
- Memory limits restrict container memory usage.
- CPU limits usually throttle CPU usage rather than terminating the container for exceeding the CPU limit.
- Always investigate memory usage before increasing limits in production.

---

# LAB 4 – Application Runtime Error

## 1. Scenario

An application starts successfully but fails during execution.

For example, an application attempts to connect to a database and receives a runtime exception.

The application exits with an error code.

Kubernetes restarts the container.

## 2. Create YAML file

File name:

`runtime-error-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: runtime-error-demo
  namespace: crashloop-labs
spec:
  containers:
    - name: application
      image: python:3.12-alpine
      command: ["/bin/sh", "-c"]
      args:
        - |
          echo "Application starting..."
          python -c "print('Connecting to database...'); raise RuntimeError('Database connection failed')"
```

## 3. Understand the YAML

The application performs these operations:

1. Prints an application startup message.
2. Attempts a simulated database connection.
3. Raises a Python RuntimeError.
4. Exits with an error.

## 4. Deploy the Pod

```bash
kubectl apply -f runtime-error-pod.yaml
```

Check status:

```bash
kubectl get pods -n crashloop-labs
```

Expected:

```text
NAME                 READY   STATUS
runtime-error-demo   0/1     Error
```

The Pod may subsequently show CrashLoopBackOff.

## 5. Troubleshooting

Check logs:

```bash
kubectl logs runtime-error-demo -n crashloop-labs
```

Expected output:

```text
Application starting...
Connecting to database...

Traceback (most recent call last):
  File "<string>", line 1, in <module>
RuntimeError: Database connection failed
```

Check details:

```bash
kubectl describe pod runtime-error-demo -n crashloop-labs
```

Important output:

```text
State:          Terminated
Reason:         Error
Exit Code:      1

Restart Count:  4
```

## 6. Why did the error happen?

The Python application deliberately raises an exception:

```python
raise RuntimeError('Database connection failed')
```

Python stops executing the program because the exception is not handled.

The process exits with code 1.

Kubernetes attempts to restart the container.

## 7. Root Cause Analysis

**Root Cause:** An unhandled application runtime exception.

The application fails during execution because the database connection operation fails.

In this lab, the database failure is simulated; no actual database server is required.

## 8. Fix the YAML

We replace the failing exception with a successful simulated connection.

Corrected YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: runtime-error-demo
  namespace: crashloop-labs
spec:
  containers:
    - name: application
      image: python:3.12-alpine
      command: ["/bin/sh", "-c"]
      args:
        - |
          echo "Application starting..."
          python -c "print('Connecting to database...'); print('Database connection successful'); import time; time.sleep(300)"
```

## 9. Recreate the Pod

```bash
kubectl delete pod runtime-error-demo -n crashloop-labs

kubectl apply -f runtime-error-pod.yaml
```

Validate:

```bash
kubectl get pods -n crashloop-labs
```

Expected:

```text
NAME                 READY   STATUS    RESTARTS
runtime-error-demo   1/1     Running   0
```

Check logs:

```bash
kubectl logs runtime-error-demo -n crashloop-labs
```

Expected application messages:

```text
Application starting...
Connecting to database...
Database connection successful
```

The output can appear at slightly different times because of application startup and buffering.

## 10. Important Interview Concepts

- Application errors can cause containers to exit.
- Kubernetes restarts containers according to the Pod restart policy.
- `kubectl logs` helps identify application-level failures.
- Database connectivity issues may result from DNS, network policies, credentials, firewall rules or service availability.
- Kubernetes restarting a container does not automatically fix the application's underlying problem.

---

# LAB 5 – Missing Environment Variables

## 1. Scenario

An application requires database configuration through environment variables.

The application expects:

- DB_USER
- DB_PASSWORD

But the variables are missing.

The application detects the missing configuration and exits.

Kubernetes restarts the container.

## 2. Create YAML file

File name:

`missing-env-pod.yaml`

Initial failure YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: missing-env-demo
  namespace: crashloop-labs
spec:
  containers:
    - name: application
      image: python:3.12-alpine
      command: ["/bin/sh", "-c"]
      args:
        - |
          echo "Application starting..."
          python -c "import os, sys; user=os.getenv('DB_USER'); password=os.getenv('DB_PASSWORD'); print('Checking database configuration...'); sys.exit('ERROR: DB_USER environment variable is missing') if not user else sys.exit('ERROR: DB_PASSWORD environment variable is missing') if not password else print('Database configuration found')"
```

## 3. Deploy the Pod

```bash
kubectl apply -f missing-env-pod.yaml
```

Check:

```bash
kubectl get pods -n crashloop-labs
```

Expected:

```text
NAME              READY   STATUS
missing-env-demo  0/1     Error
```

It may subsequently enter CrashLoopBackOff.

## 4. Troubleshooting

Check application logs:

```bash
kubectl logs missing-env-demo -n crashloop-labs
```

Expected error:

```text
Application starting...
ERROR: DB_USER environment variable is missing
```

Check Pod configuration:

```bash
kubectl describe pod missing-env-demo -n crashloop-labs
```

Important output:

```text
Environment: <none>
```

## 5. Why did the error happen?

The application expects two environment variables.

But the Pod does not define them.

The application checks for the variables and exits when they are missing.

## 6. Root Cause Analysis

**Root Cause:** Required application configuration is missing.

The Pod does not provide the DB_USER and DB_PASSWORD variables.

## 7. Create a ConfigMap

We use a ConfigMap for non-sensitive configuration.

Create:

```bash
kubectl create configmap db-config \
  --from-literal=DB_USER=admin \
  -n crashloop-labs
```

Verify:

```bash
kubectl describe configmap db-config -n crashloop-labs
```

Expected:

```text
Name:         db-config

Data
====
DB_USER:
----
admin
```

## 8. Create a Secret

We use a Kubernetes Secret for sensitive configuration.

Create:

```bash
kubectl create secret generic db-credentials \
  --from-literal=DB_PASSWORD='DemoPass123' \
  -n crashloop-labs
```

Verify:

```bash
kubectl describe secret db-credentials -n crashloop-labs
```

Expected:

```text
Name: db-credentials
Type: Opaque
Data
====
DB_PASSWORD: 11 bytes
```

This is a demonstration password only. Do not use it in production.

## 9. Fix the YAML

Corrected YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: missing-env-demo
  namespace: crashloop-labs
spec:
  containers:
    - name: application
      image: python:3.12-alpine
      command: ["/bin/sh", "-c"]
      args:
        - |
          echo "Application starting..."
          python -c "import os, sys; user=os.getenv('DB_USER'); password=os.getenv('DB_PASSWORD'); print('Checking database configuration...'); sys.exit('ERROR: DB_USER environment variable is missing') if not user else sys.exit('ERROR: DB_PASSWORD environment variable is missing') if not password else print('Database configuration found'); import time; time.sleep(300)"
      env:
        - name: DB_USER
          valueFrom:
            configMapKeyRef:
              name: db-config
              key: DB_USER

        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: DB_PASSWORD
```

## 10. Understand ConfigMap and Secret references

### ConfigMap reference

```yaml
- name: DB_USER
  valueFrom:
    configMapKeyRef:
      name: db-config
      key: DB_USER
```

This loads DB_USER from the db-config ConfigMap.

### Secret reference

```yaml
- name: DB_PASSWORD
  valueFrom:
    secretKeyRef:
      name: db-credentials
      key: DB_PASSWORD
```

This loads DB_PASSWORD from the db-credentials Secret.

## 11. Recreate the Pod

```bash
kubectl delete pod missing-env-demo -n crashloop-labs

kubectl apply -f missing-env-pod.yaml
```

Validate:

```bash
kubectl get pods -n crashloop-labs
```

Expected:

```text
NAME              READY   STATUS    RESTARTS
missing-env-demo  1/1     Running   0
```

Verify environment variables without displaying the password:

```bash
kubectl exec missing-env-demo -n crashloop-labs -- python -c "import os; print('DB_USER:', os.getenv('DB_USER')); print('DB_PASSWORD configured:', bool(os.getenv('DB_PASSWORD')))"
```

Expected:

```text
DB_USER: admin
DB_PASSWORD configured: True
```

Describe:

```bash
kubectl describe pod missing-env-demo -n crashloop-labs
```

Expected environment references:

```text
DB_USER:
  ConfigMap db-config

DB_PASSWORD:
  Secret db-credentials
```

## 12. Important Interview Concepts

| Resource | Purpose |
|---|---|
| ConfigMap | Stores non-sensitive configuration |
| Secret | Stores sensitive configuration |
| configMapKeyRef | Reads a particular ConfigMap key |
| secretKeyRef | Reads a particular Secret key |
| valueFrom | Loads values from another Kubernetes resource |

Important security points:

- Kubernetes Secret values are base64 encoded by default.
- Base64 is not encryption.
- Use encryption at rest and suitable RBAC permissions in production.
- Do not print secrets in application logs.
- Environment variables sourced from ConfigMaps and Secrets do not automatically refresh inside an already-running container when the underlying object changes.

---

# LAB 6 – Application Filesystem Permission Error

## 1. Scenario

An application runs inside a container as a non-root user.

The application needs to write a log file:

`/app/logs/application.log`

However, the directory is owned by root and does not provide write access to the application's user or group.

The application receives:

`PermissionError: [Errno 13] Permission denied`

It exits, and Kubernetes restarts the container.

## 2. Create YAML file

File name:

`permission-error-pod.yaml`

Initial failure YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: permission-error-demo
  namespace: crashloop-labs
spec:
  containers:
    - name: application
      image: python:3.12-alpine
      securityContext:
        runAsUser: 1000
        runAsGroup: 1000
      command: ["/bin/sh", "-c"]
      args:
        - |
          echo "Application starting..."
          echo "Checking log directory permissions..."
          python -c "import os; path='/app/logs/application.log'; print('Writing application log...'); open(path, 'w').write('Application started successfully\n'); print('Log written successfully')"
```

## 3. Deploy the Pod

```bash
kubectl apply -f permission-error-pod.yaml
```

Check:

```bash
kubectl get pods -n crashloop-labs
```

The Pod will repeatedly fail and enter CrashLoopBackOff.

## 4. Troubleshooting

Check logs:

```bash
kubectl logs permission-error-demo -n crashloop-labs
```

Actual error:

```text
Application starting...
Checking log directory permissions...
Writing application log...

Traceback (most recent call last):
  File "<string>", line 1, in <module>
FileNotFoundError: [Errno 2] No such file or directory:
'/app/logs/application.log'
```

### Important learning point

The first attempt produced FileNotFoundError, not PermissionError.

The directory `/app/logs` did not exist.

We need to distinguish between:

- FileNotFoundError: The file or directory does not exist.
- PermissionError: The process does not have the required permissions.

## 5. Create a controlled permission failure

We introduce:

- An init container.
- An emptyDir volume.
- A directory owned by root.
- Directory permissions of 755.
- An application running as UID 1000 and GID 1000.

Updated failure YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: permission-error-demo
  namespace: crashloop-labs
spec:
  initContainers:
    - name: prepare-directory
      image: busybox:1.36
      command: ["/bin/sh", "-c"]
      args:
        - |
          mkdir -p /app/logs
          chmod 755 /app/logs
          echo "Log directory created with permissions 755"
      volumeMounts:
        - name: app-logs
          mountPath: /app/logs

  containers:
    - name: application
      image: python:3.12-alpine
      securityContext:
        runAsUser: 1000
        runAsGroup: 1000
      command: ["/bin/sh", "-c"]
      args:
        - |
          echo "Application starting..."
          ls -ld /app/logs
          python -c "open('/app/logs/application.log', 'w').write('Application started\n')"
      volumeMounts:
        - name: app-logs
          mountPath: /app/logs

  volumes:
    - name: app-logs
      emptyDir: {}
```

## 6. Understand initContainers

An init container runs before the main application container.

In our example:

1. The init container creates `/app/logs`.
2. It sets directory permissions to 755.
3. It exits successfully.
4. Kubernetes starts the main application container.
5. The main application attempts to write a log file.
6. The write operation fails.

## 7. Troubleshooting

Check main application logs:

```bash
kubectl logs permission-error-demo -n crashloop-labs
```

Expected:

```text
Application starting...
drwxr-xr-x    2 root root 4096 /app/logs

PermissionError: [Errno 13] Permission denied:
'/app/logs/application.log'
```

Check init container logs:

```bash
kubectl logs permission-error-demo -n crashloop-labs -c prepare-directory
```

Expected:

```text
Log directory created with permissions 755
```

Describe the Pod:

```bash
kubectl describe pod permission-error-demo -n crashloop-labs
```

Important output:

```text
State:          Terminated
Reason:         Error
Exit Code:      1

Restart Count:  3
```

## 8. Understand Linux directory permissions

Our original directory permissions:

```text
drwxr-xr-x
```

Permission breakdown:

| Identity | Permission |
|---|---|
| Owner | Read, write, execute |
| Group | Read, execute |
| Others | Read, execute |

The application runs as:

```yaml
runAsUser: 1000
runAsGroup: 1000
```

But the directory belongs to root and does not allow group write access.

Therefore, the application cannot create the log file.

## 9. Root Cause Analysis

**Root Cause:** The application process does not have write permission on its mounted log directory.

The application runs as a non-root user, but the directory permissions only allow the owner to write.

## 10. Fix using fsGroup and chmod

We use the Kubernetes Pod-level security context:

```yaml
securityContext:
  fsGroup: 1000
```

This configures group ownership/access for supported mounted volumes.

We also change the directory permissions from 755 to 775.

### Permission comparison

Before:

```bash
chmod 755 /app/logs
```

After:

```bash
chmod 775 /app/logs
```

| Permission | Owner | Group | Others |
|---|---|---|---|
| 755 | Read, write, execute | Read, execute | Read, execute |
| 775 | Read, write, execute | Read, write, execute | Read, execute |

Because the application's primary group is 1000 and the volume is configured with fsGroup 1000, group write access allows the application to create the file.

## 11. Corrected YAML

File name:

`permission-error-pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: permission-error-demo
  namespace: crashloop-labs
spec:
  securityContext:
    fsGroup: 1000

  initContainers:
    - name: prepare-directory
      image: busybox:1.36
      command: ["/bin/sh", "-c"]
      args:
        - |
          mkdir -p /app/logs
          chmod 775 /app/logs
          echo "Log directory created with permissions 775"
      volumeMounts:
        - name: app-logs
          mountPath: /app/logs

  containers:
    - name: application
      image: python:3.12-alpine
      securityContext:
        runAsUser: 1000
        runAsGroup: 1000
      command: ["/bin/sh", "-c"]
      args:
        - |
          echo "Application starting..."
          ls -ld /app/logs
          python -c "open('/app/logs/application.log', 'w').write('Application started\n'); print('Log written successfully'); import time; time.sleep(300)"
      volumeMounts:
        - name: app-logs
          mountPath: /app/logs

  volumes:
    - name: app-logs
      emptyDir: {}
```

## 12. Recreate the Pod

```bash
kubectl delete pod permission-error-demo -n crashloop-labs

kubectl apply -f permission-error-pod.yaml
```

Watch:

```bash
kubectl get pods -n crashloop-labs -w
```

Expected:

```text
NAME                    READY   STATUS    RESTARTS
permission-error-demo   1/1     Running   0
```

## 13. Validate directory permissions

Check logs:

```bash
kubectl logs permission-error-demo -n crashloop-labs
```

Actual observed output:

```text
Application starting...
drwxrwxr-x    2 root 1000 4096 /app/logs
```

The important permission is:

```text
drwxrwxr-x
```

Group 1000 now has write permission.

## 14. Validate the application log file

Run:

```bash
kubectl exec permission-error-demo -n crashloop-labs -- ls -l /app/logs
```

Expected:

```text
-rw-r--r-- 1 1000 1000 ... application.log
```

Check file content:

```bash
kubectl exec permission-error-demo -n crashloop-labs -- cat /app/logs/application.log
```

Actual successful output:

```text
Application started
```

## 15. Important Interview Concepts

| Kubernetes/Linux Setting | Purpose |
|---|---|
| runAsUser | Sets the process user ID |
| runAsGroup | Sets the primary group ID |
| fsGroup | Provides group access to supported mounted volumes |
| chmod | Changes file or directory permissions |
| chown | Changes file or directory ownership |
| emptyDir | Creates temporary Pod-scoped storage |
| initContainer | Runs initialization tasks before application containers |

**Production takeaway:** Do not solve filesystem permission problems by running every application as root or giving every directory 777 permissions. Use the least privilege necessary.

---

# Complete Lab Summary

| Lab | Failure Scenario | Root Cause | Fix |
|---|---|---|---|
| 1 | Misconfigured liveness probe | Incorrect health-check URL | Correct probe path |
| 2 | Wrong command | Application process exits | Correct startup command |
| 3 | OOMKilled | Memory limit too low | Increase memory limit appropriately |
| 4 | Runtime error | Unhandled application exception | Correct application behavior |
| 5 | Missing environment variables | Required configuration absent | ConfigMap and Secret |
| 6 | Permission error | Directory not writable by application | fsGroup and chmod 775 |

# Production Troubleshooting Workflow

When a production application enters CrashLoopBackOff, follow this investigation sequence.

## Step 1: Identify failing Pods

```bash
kubectl get pods -A
```

## Step 2: Check Pod details

```bash
kubectl describe pod POD_NAME -n NAMESPACE
```

Look for:

- Restart count
- Last termination reason
- Exit code
- Liveness probe failures
- Resource limits
- Volume mounts
- Events

## Step 3: Check current logs

```bash
kubectl logs POD_NAME -n NAMESPACE
```

## Step 4: Check previous container logs

```bash
kubectl logs POD_NAME -n NAMESPACE --previous
```

## Step 5: Inspect events

```bash
kubectl get events -n NAMESPACE --sort-by=.metadata.creationTimestamp
```

## Step 6: Check resource configuration

```bash
kubectl describe pod POD_NAME -n NAMESPACE
```

Look for memory and CPU requests and limits.

## Step 7: Check container configuration

Inspect:

- command
- args
- environment variables
- ConfigMaps
- Secrets
- securityContext
- volumeMounts
- probes

## Step 8: Fix the actual root cause

Do not blindly restart Pods.

Correct the configuration or application issue first.

## Step 9: Validate

```bash
kubectl get pods -n NAMESPACE

kubectl describe pod POD_NAME -n NAMESPACE

kubectl logs POD_NAME -n NAMESPACE
```

Confirm:

- Pod is Running.
- Container is Ready.
- Restart count is stable.
- Application logs show successful startup.
- Application health checks work.

---

# Senior DevOps Interview Questions and Answers

## 1. What is CrashLoopBackOff?

CrashLoopBackOff is a Kubernetes state indicating that a container repeatedly crashes and Kubernetes is backing off before trying to restart it again.

## 2. What are the common causes of CrashLoopBackOff?

Common causes include:

- Application runtime errors.
- Incorrect commands or entrypoints.
- Failed liveness probes.
- OOMKilled containers.
- Missing environment variables.
- Incorrect filesystem permissions.
- Missing configuration files.
- Application dependency failures.

## 3. How do you troubleshoot CrashLoopBackOff?

First, I check:

```bash
kubectl get pods
```

Then:

```bash
kubectl describe pod POD_NAME
```

Then:

```bash
kubectl logs POD_NAME
```

If the container restarted, I also check:

```bash
kubectl logs POD_NAME --previous
```

I inspect events, exit codes, probes, resources, environment variables and volume permissions to identify the root cause.

## 4. What is the difference between OOMKilled and CrashLoopBackOff?

OOMKilled is a termination reason indicating memory-related termination.

CrashLoopBackOff is a restart/backoff state that can happen after repeated container failures.

An OOMKilled container may subsequently enter CrashLoopBackOff.

## 5. What is exit code 137?

Exit code 137 commonly indicates that a process was terminated by SIGKILL.

OOM termination is a frequent reason, but exit code 137 alone does not prove an OOM event. Check the termination reason and events.

## 6. What is exit code 1?

Exit code 1 indicates a general application or command failure.

For example, an unhandled Python exception may produce exit code 1.

## 7. What is the difference between liveness and readiness probes?

Liveness checks whether the container should be restarted.

Readiness checks whether the application should receive traffic.

## 8. What is a startup probe?

A startup probe protects slow-starting applications by allowing additional time for startup before liveness and readiness checks take effect.

## 9. What happens if a liveness probe fails?

After the configured failure threshold is reached, Kubernetes restarts the container.

## 10. What is the difference between requests and limits?

Requests influence Pod scheduling.

Limits restrict the maximum resource usage for the container.

## 11. Why should containers run in the foreground?

Kubernetes monitors the container's main process.

If that process exits, the container stops.

Keeping the application process in the foreground allows Kubernetes to manage its lifecycle correctly.

## 12. What is the difference between command and args in Kubernetes?

`command` overrides the image ENTRYPOINT.

`args` overrides the image CMD arguments.

## 13. What is a ConfigMap?

A ConfigMap stores non-sensitive configuration data and can provide configuration to containers through environment variables or mounted files.

## 14. What is a Kubernetes Secret?

A Secret stores sensitive configuration such as passwords and tokens.

Secret data is base64 encoded by default, which is not encryption.

## 15. What is fsGroup?

`fsGroup` specifies a supplementary group for Pod processes and configures group access on supported mounted volumes.

## 16. Why should we avoid running applications as root?

Running applications as root increases the impact of a potential container compromise.

Use non-root users and appropriate security contexts.

## 17. What is an init container?

An init container performs initialization tasks before the main application containers start.

Examples include preparing directories, checking dependencies and generating configuration files.

## 18. Does deleting a Pod fix CrashLoopBackOff?

Deleting a Pod may recreate it, but it does not fix the underlying application or configuration problem.

The root cause must be corrected.

## 19. What is the difference between Error and CrashLoopBackOff?

Error indicates a failed container or Pod state.

CrashLoopBackOff indicates repeated container failures with restart backoff.

## 20. How do you approach a production CrashLoopBackOff incident?

My approach is:

1. Identify the affected workload.
2. Check Pod status and restart count.
3. Inspect current and previous logs.
4. Review Pod events.
5. Check exit codes and termination reasons.
6. Verify probes and application configuration.
7. Check resource limits and memory usage.
8. Check dependencies and filesystem permissions.
9. Identify the root cause.
10. Apply a controlled fix.
11. Validate application health and stability.
12. Document the RCA and preventive actions.

---

# Final Learning Outcomes

After completing these six labs, you should understand how to:

- Troubleshoot Kubernetes CrashLoopBackOff.
- Identify incorrect liveness probe configurations.
- Troubleshoot incorrect container commands.
- Diagnose OOMKilled containers.
- Investigate application runtime exceptions.
- Configure environment variables using ConfigMaps and Secrets.
- Troubleshoot Linux filesystem permissions.
- Use init containers and emptyDir volumes.
- Configure runAsUser, runAsGroup and fsGroup.
- Investigate Kubernetes events, logs and container exit codes.
- Perform root cause analysis and validate fixes.

## Final Lab Verification

Check all lab Pods:

```bash
kubectl get pods -n crashloop-labs
```

Expected final state after the fixes:

```text
NAME                    READY   STATUS    RESTARTS
missing-env-demo        1/1     Running   *
oom-demo                1/1     Running   *
permission-error-demo   1/1     Running   0
runtime-error-demo      1/1     Running   *
wrong-command-demo      1/1     Running   0
wrong-probe-demo        1/1     Running   0
```

The `*` represents restart counts that may be non-zero due to the earlier intentional failure tests or subsequent restarts. Check the current state rather than expecting every restart count to be zero.

## Important Cleanup

Only clean up these lab resources when you no longer need them.

To delete the six Pods:

```bash
kubectl delete pod --all -n crashloop-labs
```

To delete the ConfigMap:

```bash
kubectl delete configmap db-config -n crashloop-labs
```

To delete the Secret:

```bash
kubectl delete secret db-credentials -n crashloop-labs
```

To delete the namespace and all resources inside it:

```bash
kubectl delete namespace crashloop-labs
```

**Warning:** Namespace deletion removes every resource in that namespace. Do not run the namespace deletion command if you want to retain these labs.

---

# Conclusion

CrashLoopBackOff is not the actual root cause. It is a symptom that tells us Kubernetes is repeatedly restarting a failing container.

A good DevOps Engineer does not simply restart the Pod. They investigate application logs, container states, exit codes, resource limits, probes, environment variables, dependencies and filesystem permissions.

The most important production troubleshooting principle is:

**Identify the root cause → Apply the correct fix → Validate the application → Document the RCA.**
