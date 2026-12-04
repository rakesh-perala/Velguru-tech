# Kubernetes Troubleshooting Labs – ImagePullBackOff

## Overview

In this hands-on Kubernetes lab, we will demonstrate two real-world scenarios that cause the `ImagePullBackOff` error.

We will intentionally introduce failures, troubleshoot them using Kubernetes commands, identify the root cause, apply fixes, and validate the results.

### Lab Scenarios

| Lab | Scenario | Expected Result |
|---|---|---|
| Lab 1 | Incorrect Docker image tag | ImagePullBackOff |
| Lab 2 | Invalid Docker Hub credentials for a private image | ImagePullBackOff |
| Additional validation | Pulling a public Docker Hub image | Running |

---

# 1. Prerequisites

Before starting the lab, make sure you have:

- Ubuntu Linux
- Minikube
- kubectl
- Docker Hub account
- Basic Kubernetes knowledge

### Start Minikube

```bash
minikube start
```

Check cluster status:

```bash
minikube status
```

Check Kubernetes nodes:

```bash
kubectl get nodes
```

Check existing pods:

```bash
kubectl get pods
```

**Note:** These labs use the existing Minikube cluster. Do not delete the cluster or existing workloads.

---

# LAB 1: ImagePullBackOff – Incorrect Image Tag

## 2. What is ImagePullBackOff?

ImagePullBackOff is a Kubernetes container image pulling error.

It occurs when Kubernetes cannot download the requested container image from a container registry.

Kubernetes retries the image pull operation with an increasing delay between attempts.

### Common Reasons

1. Incorrect image name.
2. Incorrect image tag.
3. Image does not exist in the registry.
4. Private repository authentication failure.
5. Registry connectivity issues.

## 3. Create a YAML File

Create the file:

```bash
vi wrongtag-pod.yaml
```

Add the following configuration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-demo
spec:
  containers:
    - name: nginx
      image: nginx:latestt
      imagePullPolicy: IfNotPresent
```

### Understanding the YAML

| Parameter | Explanation |
|---|---|
| apiVersion | Kubernetes API version |
| kind | Resource type |
| metadata | Pod information |
| name | Pod name |
| containers | Container configuration |
| image | Docker image name and tag |
| imagePullPolicy | Image pulling behavior |

**Intentional Failure:**

The correct image tag is:

```text
nginx:latest
```

But we intentionally provided:

```text
nginx:latestt
```

The extra `t` creates an incorrect image tag.

## 4. Deploy the Pod

```bash
kubectl apply -f wrongtag-pod.yaml
```

Check pod status:

```bash
kubectl get pods
```

Expected output:

```text
NAME         READY   STATUS             RESTARTS
nginx-demo   0/1     ImagePullBackOff    0
```

Initially, you may see:

```text
ErrImagePull
```

After repeated failures, Kubernetes changes the status to:

```text
ImagePullBackOff
```

## 5. Troubleshooting

Use the following command:

```bash
kubectl describe pod nginx-demo
```

Check the Events section.

Expected error:

```text
Failed to pull image "nginx:latestt"

docker.io/library/nginx:latestt: not found

Error: ErrImagePull

Back-off pulling image "nginx:latestt"

Error: ImagePullBackOff
```

### Check Kubernetes Events

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

## 6. Root Cause Analysis (RCA)

| Component | Details |
|---|---|
| Pod | nginx-demo |
| Image | nginx:latestt |
| Expected image | nginx:latest |
| Root cause | Incorrect image tag |
| Error | ImagePullBackOff |
| Resolution | Correct the image tag |

## 7. Fix the Issue

Edit the YAML:

```bash
vi wrongtag-pod.yaml
```

Replace:

```yaml
image: nginx:latestt
```

With:

```yaml
image: nginx:latest
```

Delete the existing pod:

```bash
kubectl delete pod nginx-demo
```

Apply the corrected YAML:

```bash
kubectl apply -f wrongtag-pod.yaml
```

Check the pod:

```bash
kubectl get pods -w
```

Expected output:

```text
NAME         READY   STATUS    RESTARTS
nginx-demo   1/1     Running   0
```

## 8. Validate the Pod

```bash
kubectl describe pod nginx-demo
```

```bash
kubectl get pod nginx-demo -o wide
```

```bash
kubectl logs nginx-demo
```

**Lab 1 Result:** Successfully reproduced ImagePullBackOff using an incorrect Docker image tag and resolved it by correcting the image tag.

---

# LAB 2: ImagePullBackOff – Invalid Docker Hub Credentials

## 9. Introduction

In this lab, we will demonstrate image pulling failures caused by incorrect Docker Hub credentials.

Unlike Lab 1, the image name and tag are valid.

However, the repository is private, and Kubernetes requires authentication to download the image.

### Architecture

```text
          Kubernetes Cluster
                  |
                  |
             Pod Creation
                  |
                  |
             Kubelet
                  |
                  |
          imagePullSecrets
                  |
                  |
             regcred Secret
                  |
                  |
             Docker Hub
                  |
           Authentication
                  |
           Invalid Credentials
                  |
                  |
            HTTP 401 Error
                  |
                  |
           ImagePullBackOff
```

## 10. Create a Docker Hub Private Repository

Log in to Docker Hub.

Create a repository with the following example name:

```text
private-nginx
```

Set the repository visibility to:

```text
Private
```

Make sure the repository contains a valid image and tag.

Example:

```text
dockerperala/private-nginx:1.0
```

Replace this example with your actual private repository and image tag.

## 11. Create an Invalid Kubernetes Secret

Kubernetes uses Docker registry Secrets to authenticate against private container registries.

Create a Secret with intentionally incorrect credentials.

```bash
kubectl create secret docker-registry regcred \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=wrongusername \
  --docker-password=wrongpassword \
  --docker-email=demo@example.com
```

Check the Secret:

```bash
kubectl get secrets
```

Expected output:

```text
NAME      TYPE                             DATA
regcred   kubernetes.io/dockerconfigjson   1
```

Describe the Secret:

```bash
kubectl describe secret regcred
```

Expected:

```text
Name: regcred

Type: kubernetes.io/dockerconfigjson

Data:
.dockerconfigjson: 170 bytes
```

**Important:** Kubernetes validates the Secret structure when creating it. It does not verify whether the Docker Hub username and password are correct.

## 12. Create the Pod YAML File

Create:

```bash
vi private-nginx.yaml
```

Add:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-nginx
spec:
  containers:
    - name: nginx
      image: dockerperala/private-nginx:1.0
      imagePullPolicy: Always
  imagePullSecrets:
    - name: regcred
```

Replace the image name with your actual private Docker Hub repository.

### Understanding imagePullSecrets

```yaml
imagePullSecrets:
  - name: regcred
```

This tells Kubernetes to use the Secret named `regcred` when pulling the container image.

The Secret must exist in the same namespace as the Pod.

## 13. Deploy the Pod

```bash
kubectl apply -f private-nginx.yaml
```

Check:

```bash
kubectl get pods
```

Expected:

```text
NAME            READY   STATUS
private-nginx   0/1     ImagePullBackOff
```

You may initially see:

```text
ErrImagePull
```

## 14. Troubleshoot the Pod

Run:

```bash
kubectl describe pod private-nginx
```

Check the Events section.

In our lab, Kubernetes returned:

```text
Failed to authorize

failed to fetch oauth token

401 Unauthorized
```

This confirms an authentication failure with Docker Hub.

### Check Kubernetes Events

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

## 15. Root Cause Analysis (RCA)

| Component | Details |
|---|---|
| Pod | private-nginx |
| Image | dockerperala/private-nginx:1.0 |
| Repository | Private Docker Hub |
| Secret | regcred |
| Credentials | Incorrect |
| Root cause | Registry authentication failure |
| Error | ImagePullBackOff |
| Resolution | Configure valid credentials |

## 16. Fix the Invalid Secret

First, delete the old Secret:

```bash
kubectl delete secret regcred
```

Create a new Secret using valid Docker Hub credentials.

Use a Docker Hub Personal Access Token instead of your account password.

```bash
kubectl create secret docker-registry regcred \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=YOUR_DOCKERHUB_USERNAME \
  --docker-password=YOUR_VALID_ACCESS_TOKEN
```

Do not commit credentials or access tokens to Git repositories.

Delete the failed Pod:

```bash
kubectl delete pod private-nginx
```

Apply the YAML again:

```bash
kubectl apply -f private-nginx.yaml
```

Check:

```bash
kubectl get pods -w
```

Expected:

```text
NAME            READY   STATUS    RESTARTS
private-nginx   1/1     Running   0
```

**Note:** This successful private-image recovery requires the actual private repository to exist and the credentials to have permission to pull it.

---

# 17. Additional Demonstration – Public Docker Hub Image

In our practical session, we also tested a public Docker Hub repository.

Image used:

```text
dockerperala/hotstar
```

The repository was public.

Therefore, Docker Hub authentication was not required.

### Previous YAML Configuration

Initially, the YAML included:

```yaml
imagePullSecrets:
  - name: regcred
```

We removed this configuration because the repository was public and we did not need registry authentication.

### Updated private-nginx.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: private-nginx
spec:
  containers:
    - name: nginx
      image: dockerperala/hotstar
      imagePullPolicy: Always
```

### Apply the Changes

```bash
kubectl delete pod private-nginx
```

```bash
kubectl apply -f private-nginx.yaml
```

Check:

```bash
kubectl get pods -w
```

Actual result from our lab:

```text
private-nginx   1/1   Running   0   8s
```

### Why Did It Work?

The repository was public.

Therefore:

- No registry authentication was required.
- No imagePullSecret was needed.
- Kubernetes could pull the image without Docker Hub credentials.

**Important:** The public repository demonstration proves that authentication is unnecessary for public images. It does not prove that the invalid credentials were corrected for a private image.

---

# 18. Important Kubernetes Concepts

## imagePullPolicy

Kubernetes supports three image pull policies.

| Policy | Explanation |
|---|---|
| Always | Always attempts to pull the image |
| IfNotPresent | Pulls only if the image is not already present locally |
| Never | Never pulls the image; it must already exist locally |

## Kubernetes Secret Types

| Secret Type | Purpose |
|---|---|
| Opaque | General-purpose sensitive data |
| kubernetes.io/dockerconfigjson | Docker registry authentication |
| kubernetes.io/tls | TLS certificates and private keys |

## Difference Between ErrImagePull and ImagePullBackOff

| ErrImagePull | ImagePullBackOff |
|---|---|
| Image pull attempt failed | Kubernetes is backing off before retrying |
| Indicates an image pull failure | Indicates repeated pull failures |
| Usually appears first | Usually follows ErrImagePull |

---

# 19. Important Troubleshooting Commands

| Command | Purpose |
|---|---|
| kubectl get pods | Check pod status |
| kubectl describe pod POD_NAME | Inspect pod details and events |
| kubectl get events | Check cluster events |
| kubectl get secrets | List Kubernetes Secrets |
| kubectl describe secret SECRET_NAME | Inspect Secret metadata |
| kubectl logs POD_NAME | Check container logs |
| kubectl get pod POD_NAME -o wide | Check pod placement and IP |
| kubectl get pod POD_NAME -o yaml | Inspect complete pod configuration |

---

# 20. Interview Questions and Answers

### Q1. What is ImagePullBackOff?

ImagePullBackOff occurs when Kubernetes cannot pull the requested container image from a container registry. Kubernetes retries the operation with increasing delays.

### Q2. What are the common reasons for ImagePullBackOff?

Common reasons include incorrect image tags, missing images, invalid registry credentials, missing imagePullSecrets, and registry connectivity problems.

### Q3. What is imagePullSecrets?

imagePullSecrets is a Kubernetes Pod configuration used to reference registry authentication Secrets when pulling private container images.

### Q4. What is the purpose of a Docker registry Secret?

It stores registry authentication configuration that Kubernetes can use to authenticate against private container registries.

### Q5. What is kubernetes.io/dockerconfigjson?

It is a Kubernetes Secret type used to store Docker registry authentication configuration.

### Q6. Can Kubernetes accept an invalid Docker Hub Secret?

Yes. Kubernetes validates the Secret structure but does not authenticate the supplied credentials against Docker Hub during Secret creation.

### Q7. What is the difference between public and private Docker Hub repositories?

Public repositories allow image downloads without authentication. Private repositories require authorized registry credentials.

### Q8. How do you troubleshoot ImagePullBackOff?

I first run:

```bash
kubectl describe pod POD_NAME
```

Then I inspect the Events section, identify the root cause, correct the image or authentication configuration, and validate the pod status.

### Q9. Can multiple Pods use the same imagePullSecret?

Yes. Multiple Pods in the same namespace can reference the same registry Secret.

### Q10. Does imagePullPolicy Always mean the image is downloaded every time?

It means Kubernetes always attempts to resolve and pull the image when starting the container. If the image is already present, the runtime can reuse cached image layers.

---

# 21. Final Lab Summary

| Lab | Failure Scenario | Root Cause | Resolution |
|---|---|---|---|
| Lab 1 | ImagePullBackOff | Incorrect image tag | Correct image tag |
| Lab 2 | ImagePullBackOff | Invalid registry credentials | Use valid registry credentials |
| Additional | Public image pull | Authentication unnecessary | Remove imagePullSecrets |

## 22. What We Learned

After completing these labs, we understand:

1. How Kubernetes pulls container images.
2. How to intentionally create ImagePullBackOff.
3. How to identify incorrect image tags.
4. How Docker Hub authentication works.
5. How to create Kubernetes Docker registry Secrets.
6. How to configure imagePullSecrets.
7. How to troubleshoot HTTP 401 Unauthorized.
8. How public and private container repositories differ.
9. How to perform Root Cause Analysis.
10. How to validate successful image pulling.

---

## Next Kubernetes Troubleshooting Labs

| Lab | Topic |
|---|---|
| Lab 3 | CrashLoopBackOff |
| Lab 4 | CreateContainerConfigError |
| Lab 5 | Pending Pod |
| Lab 6 | OOMKilled |
| Lab 7 | FailedMount |
| Lab 8 | Readiness Probe Failure |
| Lab 9 | Liveness Probe Failure |

**Trainer's Note:**

Follow this troubleshooting approach in every practical session:

**Theory → Intentional Failure → Troubleshooting → Logs and Events → Root Cause Analysis → Fix → Validation → Interview Questions**

This is how we practice real-world Kubernetes troubleshooting as DevOps Engineers.
