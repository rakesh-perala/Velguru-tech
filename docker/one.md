# 🐳 Docker Zero to Enterprise — Trainer Master README

## Velguru Tech — AWS DevOps Training

> **Teaching Goal:** Take a student who knows nothing about Docker and gradually make them capable of building, running, debugging, securing, and deploying production-style containerized applications.

---

# 📚 Table of Contents

1. [How to Teach Docker](#1-how-to-teach-docker)
2. [What Problem Does Docker Solve?](#2-what-problem-does-docker-solve)
3. [Why Docker?](#3-why-docker)
4. [Where Do We Use Docker?](#4-where-do-we-use-docker)
5. [Docker vs Traditional Deployment](#5-docker-vs-traditional-deployment)
6. [Virtual Machine vs Container](#6-virtual-machine-vs-container)
7. [Docker Architecture](#7-docker-architecture)
8. [Install Docker](#8-install-docker)
9. [Docker First Commands](#9-docker-first-commands)
10. [Docker Image](#10-docker-image)
11. [Docker Container](#11-docker-container)
12. [Image → Container](#12-image--container)
13. [Docker Container Lifecycle](#13-docker-container-lifecycle)
14. [Run Your First Container](#14-run-your-first-container)
15. [Port Mapping](#15-port-mapping)
16. [Container Logs](#16-container-logs)
17. [Execute Commands Inside Container](#17-execute-commands-inside-container)
18. [Environment Variables](#18-environment-variables)
19. [Dockerfile](#19-dockerfile)
20. [Build Your Own Docker Image](#20-build-your-own-docker-image)
21. [Dockerfile Instructions](#21-dockerfile-instructions)
22. [Docker Image Layers](#22-docker-image-layers)
23. [Docker Build Cache](#23-docker-build-cache)
24. [Tagging Images](#24-tagging-images)
25. [Docker Registry](#25-docker-registry)
26. [Docker Hub](#26-docker-hub)
27. [Push and Pull Images](#27-push-and-pull-images)
28. [Docker Volumes](#28-docker-volumes)
29. [Bind Mounts](#29-bind-mounts)
30. [Docker Storage Architecture](#30-docker-storage-architecture)
31. [Docker Networking](#31-docker-networking)
32. [Bridge Network](#32-bridge-network)
33. [Container-to-Container Communication](#33-container-to-container-communication)
34. [Docker Compose](#34-docker-compose)
35. [Multi-Container Application](#35-multi-container-application)
36. [Compose Environment Variables](#36-compose-environment-variables)
37. [Compose Volumes](#37-compose-volumes)
38. [Compose Networks](#38-compose-networks)
39. [Docker Healthcheck](#39-docker-healthcheck)
40. [Docker Resource Limits](#40-docker-resource-limits)
41. [Docker Security](#41-docker-security)
42. [Docker Image Optimization](#42-docker-image-optimization)
43. [Multi-Stage Docker Builds](#43-multi-stage-docker-builds)
44. [Docker Troubleshooting](#44-docker-troubleshooting)
45. [Docker Cleanup](#45-docker-cleanup)
46. [Docker CI/CD](#46-docker-cicd)
47. [Docker + Jenkins](#47-docker--jenkins)
48. [Docker + AWS ECR](#48-docker--aws-ecr)
49. [Docker + Kubernetes](#49-docker--kubernetes)
50. [Enterprise Docker Architecture](#50-enterprise-docker-architecture)
51. [Real-Time Enterprise Project](#51-real-time-enterprise-project)
52. [Production Best Practices](#52-production-best-practices)
53. [Docker Interview Questions](#53-docker-interview-questions)
54. [Student Assignments](#54-student-assignments)

---

# 1. How to Teach Docker

Do not start the class with:

```bash
docker run nginx
```

First create the problem in the student's mind.

### Trainer Flow

```text
Business Problem
       ↓
Why Docker?
       ↓
What is Container?
       ↓
What is Image?
       ↓
Image → Container
       ↓
Docker Architecture
       ↓
Docker CLI
       ↓
Dockerfile
       ↓
Build Custom Image
       ↓
Docker Registry
       ↓
Volumes
       ↓
Networking
       ↓
Docker Compose
       ↓
Security
       ↓
Optimization
       ↓
CI/CD
       ↓
AWS ECR
       ↓
Kubernetes
       ↓
Enterprise Project
```

### Trainer Rule

For every topic explain:

```text
1. What?
2. Why?
3. Real-time problem
4. How?
5. Command
6. Expected output
7. Validation
8. Intentional failure
9. Troubleshooting
10. Enterprise usage
11. Interview question
```

---

# 2. What Problem Does Docker Solve?

Imagine a Java application.

Developer says:

> "It works on my laptop."

Operations engineer says:

> "It doesn't work on the server."

Why?

Because the application depends on:

```text
Application
    +
Java version
    +
Maven version
    +
Operating system
    +
Libraries
    +
Configuration
    +
Environment variables
```

Different environments may have different versions.

---

## Traditional Deployment

```text
Developer Laptop

Java 17
Maven 3.9
Ubuntu
Application
Libraries

        ↓

Server

Java 11
Maven 3.6
Different Linux
Different Libraries

        ↓

Application Failure
```

---

# 3. Why Docker?

Docker packages the application and its runtime dependencies into a standardized container image.

```text
Application
+
Runtime
+
Dependencies
+
Configuration
        ↓
    Docker Image
        ↓
    Container
```

The goal is consistency across environments.

```text
Developer
    ↓
Docker Image
    ↓
Testing
    ↓
Docker Image
    ↓
Production
```

---

# 4. Where Do We Use Docker?

Docker is commonly used in:

### Development

```text
Developer
   ↓
Docker
   ↓
Application
```

### Testing

```text
Git
 ↓
CI
 ↓
Docker Build
 ↓
Automated Tests
```

### CI/CD

```text
GitHub
   ↓
Jenkins
   ↓
Maven
   ↓
Docker Build
   ↓
Docker Image
   ↓
Registry
```

### Cloud

```text
Docker Image
     ↓
AWS ECR
     ↓
ECS / EKS
```

### Microservices

```text
User Service
     ↓
Container

Product Service
     ↓
Container

Order Service
     ↓
Container

Payment Service
     ↓
Container
```

---

# 5. Docker vs Traditional Deployment

## Traditional

```text
Application
    ↓
Install dependencies
    ↓
Configure server
    ↓
Deploy application
```

Problems:

* Dependency conflicts
* Environment differences
* Manual setup
* Difficult rollback
* Difficult scaling

## Docker

```text
Dockerfile
    ↓
Docker Image
    ↓
Registry
    ↓
Container
```

The deployment artifact becomes the image.

---

# 6. Virtual Machine vs Container

## Virtual Machine

```text
Physical Server
       ↓
Hypervisor
       ↓
VM
 ├── Guest OS
 ├── Application
 └── Libraries
```

Every VM contains a complete guest OS.

## Container

```text
Physical/Cloud Server
       ↓
Host OS
       ↓
Docker Engine
       ↓
Container
 ├── Application
 └── Dependencies
```

Containers share the host kernel.

### Important

A container is **not simply a lightweight VM**.

It uses operating-system-level isolation mechanisms.

---

# 7. Docker Architecture

```text
                 Docker Client
                      |
                      | Docker API
                      ↓
                Docker Daemon
                 /     |      \
                /      |       \
           Images   Containers  Networks
              |
           Volumes
```

## Main Components

### Docker Client

Command-line interface.

Example:

```bash
docker ps
```

### Docker Daemon

The Docker engine that manages:

* Containers
* Images
* Networks
* Volumes

### Docker Registry

Stores images.

Examples:

```text
Docker Hub
Amazon ECR
GitHub Container Registry
Private Registry
```

---

# 8. Install Docker

## Verify

```bash
docker --version
```

Example:

```text
Docker version ...
```

Check daemon:

```bash
docker info
```

Test:

```bash
docker run hello-world
```

---

# 9. Docker First Commands

## Check Docker version

```bash
docker --version
```

## Detailed information

```bash
docker info
```

## List containers

```bash
docker ps
```

## List all containers

```bash
docker ps -a
```

## List images

```bash
docker images
```

Modern equivalent:

```bash
docker image ls
```

---

# 10. Docker Image

An image is a packaged, immutable template used to create containers.

Example:

```text
nginx image
    ↓
Container 1
Container 2
Container 3
```

One image can create many containers.

```text
              nginx:latest
                  |
       +----------+----------+
       |          |          |
       ↓          ↓          ↓
   Container   Container   Container
       1          2          3
```

### Simple Student Explanation

> Image = blueprint/template
> Container = running instance created from that blueprint.

---

# 11. Docker Container

A container is a running or stopped instance created from an image.

Example:

```bash
docker run nginx
```

Docker:

```text
Find nginx image
       ↓
Create container
       ↓
Start container
```

---

# 12. Image → Container

This is one of the most important concepts.

```text
Docker Image
     |
     | docker run
     ↓
Container
```

Example:

```bash
docker run nginx
```

Detailed flow:

```text
docker run nginx
       ↓
Check local image
       ↓
Image not found?
       ↓
Pull from registry
       ↓
Create container
       ↓
Start container
```

---

# 13. Docker Container Lifecycle

```text
             docker create
                  ↓
               Created
                  ↓
              docker start
                  ↓
               Running
              /        \
             /          \
       docker stop    docker restart
           ↓
        Stopped
           ↓
      docker rm
           ↓
        Removed
```

---

# 14. Run Your First Container

Run:

```bash
docker run nginx
```

The terminal may remain attached.

Run in background:

```bash
docker run -d nginx
```

`-d` means:

```text
Detached mode
```

Check:

```bash
docker ps
```

---

# 15. Container Names

Docker automatically generates names.

Instead specify your own:

```bash
docker run -d --name my-nginx nginx
```

Check:

```bash
docker ps
```

Stop:

```bash
docker stop my-nginx
```

Start:

```bash
docker start my-nginx
```

Remove:

```bash
docker rm my-nginx
```

---

# 16. Port Mapping

Suppose nginx listens inside the container on:

```text
Port 80
```

We want to access it from the host.

```text
Host
Port 8080
   |
   ↓
Container
Port 80
```

Command:

```bash
docker run -d \
  --name web \
  -p 8080:80 \
  nginx
```

Meaning:

```text
-p HOST_PORT:CONTAINER_PORT
```

Therefore:

```text
8080 → 80
```

Access:

```text
http://localhost:8080
```

---

# 17. Container Logs

Application logs are extremely important.

```bash
docker logs web
```

Follow logs:

```bash
docker logs -f web
```

Last 100 lines:

```bash
docker logs --tail 100 web
```

With timestamps:

```bash
docker logs -t web
```

### Production Thinking

When a container is unhealthy:

```text
First check:

docker ps
docker logs <container>
docker inspect <container>
```

---

# 18. Execute Commands Inside Container

Run shell:

```bash
docker exec -it web /bin/bash
```

If bash does not exist:

```bash
docker exec -it web /bin/sh
```

Inside:

```bash
hostname
```

```bash
ls
```

```bash
env
```

Exit:

```bash
exit
```

### Important

`docker exec` runs a new process inside an already running container.

---

# 19. Environment Variables

Applications commonly use environment variables.

Example:

```bash
docker run -d \
  --name app \
  -e APP_ENV=dev \
  -e DB_HOST=mysql \
  nginx
```

Check:

```bash
docker exec app env
```

---

# 20. Dockerfile

Now students build their **own image**.

A Dockerfile is a text file containing instructions for building an image.

Example:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

Architecture:

```text
Dockerfile
    ↓
docker build
    ↓
Docker Image
    ↓
docker run
    ↓
Container
```

---

# 21. Build Your Own Docker Image

Create project:

```bash
mkdir docker-demo
cd docker-demo
```

Create:

```text
docker-demo/
├── Dockerfile
└── index.html
```

### index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Docker Demo</title>
</head>
<body>
    <h1>Hello from Velguru Tech Docker!</h1>
</body>
</html>
```

### Dockerfile

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

Build:

```bash
docker build -t velguru-nginx:1.0 .
```

Explanation:

```text
docker build
    ↓
Build image

-t
    ↓
Tag/name image

velguru-nginx:1.0
    ↓
Image name + version

.
    ↓
Current directory is build context
```

Check:

```bash
docker images
```

Run:

```bash
docker run -d \
  --name velguru-web \
  -p 8080:80 \
  velguru-nginx:1.0
```

Test:

```text
http://localhost:8080
```

---

# 22. Dockerfile Instructions

## FROM

Defines the base image.

```dockerfile
FROM nginx:alpine
```

## WORKDIR

Sets working directory.

```dockerfile
WORKDIR /app
```

## COPY

Copies files from build context.

```dockerfile
COPY app.jar /app/app.jar
```

## ADD

Can also copy files and supports additional behaviors.

For most normal application copies, prefer:

```dockerfile
COPY
```

## RUN

Executes commands while building the image.

```dockerfile
RUN apt-get update
```

## CMD

Default command executed when the container starts.

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

## ENTRYPOINT

Defines the main executable.

```dockerfile
ENTRYPOINT ["java", "-jar"]
```

## ENV

Defines environment variables.

```dockerfile
ENV APP_ENV=production
```

## EXPOSE

Documents the intended container port.

```dockerfile
EXPOSE 8080
```

### Important

`EXPOSE` does **not** publish the port to the host.

Port publishing happens with:

```bash
-p 8080:8080
```

---

# 23. CMD vs RUN

This is a common interview question.

### RUN

Runs during image build.

```dockerfile
RUN apt-get update
```

### CMD

Runs when container starts.

```dockerfile
CMD ["nginx", "-g", "daemon off;"]
```

```text
docker build
     ↓
RUN executes
     ↓
Image created
     ↓
docker run
     ↓
CMD executes
```

---

# 24. ENTRYPOINT vs CMD

Example:

```dockerfile
ENTRYPOINT ["java", "-jar"]
CMD ["app.jar"]
```

Result:

```text
java -jar app.jar
```

`CMD` is generally easier to override.

`ENTRYPOINT` defines the primary executable behavior.

---

# 25. Docker Image Layers

Docker images are built in layers.

Example:

```dockerfile
FROM ubuntu
RUN apt-get update
RUN apt-get install -y nginx
COPY index.html /var/www/html/
```

Conceptually:

```text
Layer 4 → COPY index.html
Layer 3 → install nginx
Layer 2 → apt update
Layer 1 → ubuntu
```

Benefits:

* Reusability
* Caching
* Faster builds
* Storage efficiency

---

# 26. Docker Build Cache

Docker can reuse unchanged layers.

First build:

```bash
docker build -t myapp:1.0 .
```

Second build:

```bash
docker build -t myapp:1.1 .
```

If earlier instructions have not changed, Docker may reuse cached layers.

### Best Practice

Put frequently changing files later in the Dockerfile.

Example:

```dockerfile
FROM maven:3.9-eclipse-temurin-17

WORKDIR /app

COPY pom.xml .

RUN mvn dependency:go-offline

COPY src ./src

RUN mvn package
```

This can improve build caching.

---

# 27. Tagging Images

Image naming:

```text
registry/repository:tag
```

Example:

```text
dockerperala/hotstar:1.0.0
```

Another example:

```text
dockerperala/hotstar:1.1.0
```

Avoid relying on:

```text
latest
```

for enterprise releases.

Prefer immutable version tags:

```text
1.0.0
1.0.1
1.1.0
```

or CI-generated tags:

```text
build-125
commit-a81f2d3
release-2026.09.28
```

---

# 28. Docker Registry

A registry stores container images.

```text
Developer
    ↓
docker build
    ↓
Image
    ↓
docker push
    ↓
Registry
```

Examples:

```text
Docker Hub
Amazon ECR
GitHub Container Registry
Private Registry
```

---

# 29. Docker Hub

Login:

```bash
docker login
```

Tag:

```bash
docker tag velguru-nginx:1.0 \
  YOUR_DOCKERHUB_USERNAME/velguru-nginx:1.0
```

Push:

```bash
docker push \
  YOUR_DOCKERHUB_USERNAME/velguru-nginx:1.0
```

Pull:

```bash
docker pull \
  YOUR_DOCKERHUB_USERNAME/velguru-nginx:1.0
```

Run:

```bash
docker run -d \
  -p 8080:80 \
  YOUR_DOCKERHUB_USERNAME/velguru-nginx:1.0
```

---

# 30. Docker Volumes

Containers are designed to be replaceable.

Problem:

```text
Container
   ↓
Application data
   ↓
Container deleted
   ↓
Data may be lost
```

For persistent data use volumes.

```text
Container
    |
    ↓
Docker Volume
    |
    ↓
Persistent Storage
```

---

# 31. Docker Volume Commands

Create:

```bash
docker volume create app-data
```

List:

```bash
docker volume ls
```

Inspect:

```bash
docker volume inspect app-data
```

Use:

```bash
docker run -d \
  --name db \
  -v app-data:/data \
  alpine
```

Now:

```text
app-data
   ↓
/data inside container
```

---

# 32. Volume Example

Start:

```bash
docker run -it \
  --name volume-test \
  -v app-data:/data \
  alpine \
  sh
```

Inside:

```bash
echo "Docker persistent data" > /data/message.txt
```

Exit:

```bash
exit
```

Remove container:

```bash
docker rm -f volume-test
```

Create another container using the same volume:

```bash
docker run -it \
  -v app-data:/data \
  alpine \
  sh
```

Check:

```bash
cat /data/message.txt
```

The data remains.

---

# 33. Bind Mounts

A bind mount maps a host directory into a container.

Example:

```bash
docker run -d \
  --name nginx-dev \
  -p 8080:80 \
  -v $(pwd)/html:/usr/share/nginx/html \
  nginx
```

Architecture:

```text
Host
./html
   |
   ↓
Container
/usr/share/nginx/html
```

### Volume vs Bind Mount

| Feature                  | Volume      | Bind Mount  |
| ------------------------ | ----------- | ----------- |
| Managed by Docker        | Yes         | No          |
| Host path controlled     | No          | Yes         |
| Production database data | Common      | Less common |
| Development source code  | Less common | Very common |

---

# 34. Docker Networking

Containers need to communicate.

Example:

```text
Frontend
   ↓
Backend
   ↓
Database
```

Docker networking provides connectivity between containers.

Check networks:

```bash
docker network ls
```

Inspect:

```bash
docker network inspect bridge
```

---

# 35. Default Bridge Network

Docker provides a default bridge network.

Run:

```bash
docker run -d --name web nginx
```

But for application architectures, create your own network.

---

# 36. Create Custom Network

```bash
docker network create app-network
```

Run backend:

```bash
docker run -d \
  --name backend \
  --network app-network \
  nginx
```

Run another container:

```bash
docker run -it \
  --name client \
  --network app-network \
  alpine \
  sh
```

Inside:

```bash
ping backend
```

Container DNS allows containers on the user-defined network to communicate using container/service names.

---

# 37. Enterprise Network Model

Example:

```text
                 Internet
                    |
                    ↓
                Load Balancer
                    |
                    ↓
              Frontend Network
                    |
                    ↓
                Backend
                    |
                    ↓
                Database
```

With Compose:

```text
frontend
   |
backend
   |
database
```

---

# 38. Docker Compose

Real applications contain multiple services.

Example:

```text
Frontend
Backend
Database
Redis
```

Running everything manually is difficult.

Docker Compose lets us define multi-container applications declaratively.

```text
compose.yaml
     ↓
Docker Compose
     ↓
Multiple Containers
```

---

# 39. Simple Compose Application

Create:

```text
docker-compose-demo/
├── compose.yaml
└── html/
    └── index.html
```

`compose.yaml`:

```yaml
services:

  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html
```

Start:

```bash
docker compose up -d
```

Check:

```bash
docker compose ps
```

Logs:

```bash
docker compose logs
```

Stop:

```bash
docker compose down
```

---

# 40. Multi-Container Application

Example:

```yaml
services:

  frontend:
    image: nginx:alpine
    ports:
      - "8080:80"

  backend:
    image: my-backend:1.0
    environment:
      DB_HOST: database

  database:
    image: postgres:16
    environment:
      POSTGRES_DB: shop
      POSTGRES_USER: app
      POSTGRES_PASSWORD: change-me
```

Architecture:

```text
              Browser
                 |
                 ↓
              Frontend
                 |
                 ↓
              Backend
                 |
                 ↓
             PostgreSQL
```

---

# 41. Compose Service Discovery

If the service is:

```yaml
database:
  image: postgres
```

The backend can use:

```text
database
```

as the hostname.

Not:

```text
localhost
```

### Important Student Concept

Inside a container:

```text
localhost
```

means:

> This same container.

It does NOT automatically mean another container.

---

# 42. Compose Environment Variables

Instead of hardcoding configuration:

```yaml
environment:
  DB_HOST: database
  DB_PORT: 5432
```

Use `.env`:

```text
DB_NAME=shop
DB_USER=app
DB_PASSWORD=example
```

Then:

```yaml
environment:
  POSTGRES_DB: ${DB_NAME}
  POSTGRES_USER: ${DB_USER}
  POSTGRES_PASSWORD: ${DB_PASSWORD}
```

### Production Warning

Do not commit real production secrets into Git.

Use:

* Secret managers
* CI/CD credentials
* Kubernetes Secrets
* AWS Secrets Manager
* External secret systems

---

# 43. Compose Volumes

Example:

```yaml
services:

  database:
    image: postgres:16

    volumes:
      - postgres-data:/var/lib/postgresql/data

volumes:
  postgres-data:
```

Architecture:

```text
PostgreSQL Container
        |
        ↓
postgres-data
        |
        ↓
Persistent database storage
```

---

# 44. Compose Networks

Example:

```yaml
services:

  frontend:
    image: nginx:alpine
    networks:
      - frontend

  backend:
    image: my-backend:1.0
    networks:
      - frontend
      - backend

  database:
    image: postgres:16
    networks:
      - backend

networks:
  frontend:
  backend:
```

Architecture:

```text
             frontend network
          ┌──────────────────┐
          │                  │
       Frontend ←→ Backend
                     │
                     │
               backend network
                     │
                     ↓
                  Database
```

This allows network segmentation.

---

# 45. Docker Healthcheck

A container being `Running` does not automatically mean the application is healthy.

Example:

```dockerfile
HEALTHCHECK \
  --interval=30s \
  --timeout=5s \
  --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1
```

Concept:

```text
Container Running
       ≠
Application Healthy
```

Enterprise systems need health checks.

---

# 46. Docker Resource Limits

Without limits, one container could consume excessive resources.

Example:

```bash
docker run -d \
  --memory=512m \
  --cpus=1 \
  nginx
```

Meaning:

```text
Memory → 512 MB
CPU → 1 CPU
```

Check:

```bash
docker stats
```

---

# 47. Docker Stats

Run:

```bash
docker stats
```

Shows information such as:

```text
CPU
Memory
Network I/O
Block I/O
PIDs
```

Useful during troubleshooting.

---

# 48. Docker Security

Never treat containers as automatically secure.

Important practices:

### 1. Use trusted base images

Prefer official/minimal images where appropriate.

### 2. Do not run applications as root unnecessarily

Dockerfile:

```dockerfile
RUN adduser --disabled-password appuser

USER appuser
```

### 3. Do not put secrets in Dockerfiles

Bad:

```dockerfile
ENV DB_PASSWORD=SuperSecretPassword
```

### 4. Scan images

Example:

```bash
trivy image myapp:1.0
```

### 5. Keep images updated

### 6. Use minimal base images

### 7. Pin versions where reproducibility matters

Avoid uncontrolled:

```text
latest
```

for production releases.

---

# 49. Docker Image Optimization

Bad:

```dockerfile
FROM ubuntu
RUN apt-get update
RUN apt-get install -y ...
```

This may produce a larger image than necessary.

Prefer an appropriate smaller runtime image.

For example:

```text
Build environment
      ↓
Compile application
      ↓
Runtime environment
      ↓
Small final image
```

---

# 50. Multi-Stage Docker Builds

For Java:

```dockerfile
FROM maven:3.9-eclipse-temurin-17 AS build

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package -DskipTests
```

Runtime:

```dockerfile
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY --from=build /app/target/app.jar app.jar

USER 10001

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Architecture:

```text
                 Docker Build
                     |
          ┌──────────┴──────────┐
          ↓                     ↓
       Builder                Runtime
       Maven                   JRE
       JDK                     App
       Source                  JAR
          |                     |
          └─────── JAR ─────────┘
                    ↓
             Final Image
```

Benefits:

* Smaller image
* Fewer unnecessary tools
* Better security posture
* Faster deployment

---

# 51. Docker Inspect

One of the most important troubleshooting commands:

```bash
docker inspect <container>
```

Example:

```bash
docker inspect web
```

Can show:

* Environment
* Mounts
* Network
* IP
* Image
* Configuration
* Runtime information

---

# 52. Docker Troubleshooting Framework

When a container fails:

```text
1. Is container running?
2. What image is running?
3. What command is running?
4. What are the logs?
5. Are ports correct?
6. Are environment variables correct?
7. Are volumes mounted?
8. Is networking correct?
9. Does the application listen on the expected interface/port?
10. Are resources sufficient?
```

Commands:

```bash
docker ps -a
```

```bash
docker logs <container>
```

```bash
docker inspect <container>
```

```bash
docker stats
```

```bash
docker network inspect <network>
```

---

# 53. Intentional Failure Lab — Wrong Port

Run:

```bash
docker run -d \
  --name broken-nginx \
  -p 8080:81 \
  nginx
```

Try:

```text
http://localhost:8080
```

It fails.

Why?

```text
Host 8080
    ↓
Container 81
```

But nginx listens on:

```text
Container 80
```

Correct:

```bash
docker rm -f broken-nginx
```

```bash
docker run -d \
  --name working-nginx \
  -p 8080:80 \
  nginx
```

---

# 54. Intentional Failure Lab — Container Exits

Run:

```bash
docker run alpine
```

Container exits.

Why?

Because the container's main process finished.

Check:

```bash
docker ps -a
```

Logs:

```bash
docker logs <container>
```

Interactive:

```bash
docker run -it alpine sh
```

---

# 55. Intentional Failure Lab — Application Cannot Connect to Database

Suppose:

```text
Backend
   ↓
localhost:5432
```

Database is another container.

This is wrong.

Use:

```text
database:5432
```

because:

```text
database
```

is the Compose/service/container hostname on the Docker network.

---

# 56. Docker Cleanup

List stopped containers:

```bash
docker ps -a
```

Remove container:

```bash
docker rm <container>
```

Force remove:

```bash
docker rm -f <container>
```

Remove image:

```bash
docker rmi <image>
```

Remove unused resources:

```bash
docker system prune
```

### Warning

Do not blindly execute:

```bash
docker system prune -a
```

on shared or important environments.

Always understand what will be deleted.

---

# 57. Docker CI/CD

Enterprise flow:

```text
Developer
    ↓
Git
    ↓
Jenkins
    ↓
Checkout
    ↓
Maven Test
    ↓
SonarQube
    ↓
Docker Build
    ↓
Image Scan
    ↓
Docker Registry
    ↓
Deployment
```

---

# 58. Jenkins + Docker

Example pipeline:

```groovy
pipeline {

    agent any

    environment {
        IMAGE = "dockerperala/hotstar"
        VERSION = "1.0.0"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh """
                    docker build \
                      -t ${IMAGE}:${VERSION} .
                """
            }
        }

        stage('Docker Test') {
            steps {
                sh """
                    docker run -d \
                      --name hotstar-test \
                      ${IMAGE}:${VERSION}
                """
            }
        }

        stage('Cleanup') {
            steps {
                sh 'docker rm -f hotstar-test || true'
            }
        }
    }
}
```

---

# 59. Enterprise Image Lifecycle

```text
Source Code
     ↓
Git Commit
     ↓
CI Build
     ↓
Unit Tests
     ↓
Docker Build
     ↓
Security Scan
     ↓
Image Tag
     ↓
Registry
     ↓
Deployment
     ↓
Monitoring
```

Example immutable tag:

```text
dockerperala/hotstar:1.0.0
```

Better than:

```text
dockerperala/hotstar:latest
```

for controlled releases.

---

# 60. Docker + AWS ECR

AWS ECR is a container image registry.

Enterprise flow:

```text
Developer
   ↓
Git
   ↓
Jenkins
   ↓
Docker Build
   ↓
Trivy Scan
   ↓
Amazon ECR
   ↓
EKS
```

Example authentication flow:

```bash
aws ecr get-login-password \
  --region ap-south-1 \
| docker login \
  --username AWS \
  --password-stdin \
  ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com
```

Build:

```bash
docker build -t hotstar:1.0.0 .
```

Tag:

```bash
docker tag hotstar:1.0.0 \
  ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/hotstar:1.0.0
```

Push:

```bash
docker push \
  ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/hotstar:1.0.0
```

---

# 61. Docker + Kubernetes

Docker is commonly used to build and package applications.

Kubernetes manages containers at cluster scale.

```text
Docker
   ↓
Build Image
   ↓
Registry
   ↓
Kubernetes
   ↓
Pods
```

Example:

```yaml
containers:
  - name: hotstar
    image: dockerperala/hotstar:1.0.0
    ports:
      - containerPort: 8080
```

Kubernetes pulls the image from the registry and runs it in a Pod.

---

# 62. Docker vs Kubernetes

Do not teach them as competitors.

### Docker

Focuses on:

```text
Build
Package
Run
Distribute
Containers
```

### Kubernetes

Focuses on:

```text
Scheduling
Scaling
Self-healing
Service discovery
Rolling updates
Configuration
Container orchestration
```

Architecture:

```text
Docker
   ↓
Container Image
   ↓
Registry
   ↓
Kubernetes
   ↓
Pod
   ↓
Container
```

---

# 63. Enterprise Architecture

```text
                         Developer
                             |
                             ↓
                           GitHub
                             |
                             ↓
                          Jenkins
                             |
              +--------------+--------------+
              |              |              |
              ↓              ↓              ↓
           Maven         SonarQube        Tests
              |
              ↓
        Docker Build
              |
              ↓
         Trivy Scan
              |
              ↓
        Amazon ECR
              |
              ↓
            Helm
              |
              ↓
            EKS
              |
        +-----+-----+
        |           |
       Pod         Pod
        |           |
     Container   Container
        |
        ↓
     Application
```

---

# 64. Real-Time Enterprise Project

## Project

### ShopSphere E-Commerce Platform

Microservices:

```text
User Service
Product Service
Cart Service
Order Service
Payment Service
Notification Service
```

Architecture:

```text
                    Internet
                       |
                       ↓
                 Load Balancer
                       |
                       ↓
              Kubernetes / EKS
                       |
       +---------------+---------------+
       |               |               |
       ↓               ↓               ↓
    User Pod       Product Pod      Order Pod
       |               |               |
       ↓               ↓               ↓
   PostgreSQL      PostgreSQL      PostgreSQL
```

Each application is packaged as a Docker image.

Example:

```text
shopsphere-user-service:1.0.0
shopsphere-product-service:1.0.0
shopsphere-order-service:1.0.0
```

---

# 65. Enterprise Git → Docker Flow

```text
Developer
    |
    ↓
feature/ECOM-123
    |
    ↓
Pull Request
    |
    ↓
develop
    |
    ↓
Jenkins
    |
    ↓
Maven
    |
    ↓
Tests
    |
    ↓
Docker Build
    |
    ↓
Trivy
    |
    ↓
ECR
    |
    ↓
Release
    |
    ↓
EKS
```

---

# 66. Docker Production Best Practices

## 1. Use small images

Prefer appropriate minimal runtime images.

## 2. Use multi-stage builds

Separate:

```text
Build
```

from:

```text
Runtime
```

## 3. Do not use latest for controlled production releases

Prefer:

```text
1.0.0
1.0.1
1.1.0
```

## 4. Scan images

```bash
trivy image myapp:1.0.0
```

## 5. Run as non-root

```dockerfile
USER appuser
```

## 6. Do not store secrets inside images

## 7. Add health checks

## 8. Set resource limits

## 9. Keep containers stateless where possible

Persistent state belongs in appropriate external storage.

## 10. Log to stdout/stderr

Let the platform collect logs.

## 11. Use version-controlled Dockerfiles

## 12. Build reproducibly

## 13. Keep base images updated

## 14. Separate configuration from images

```text
Image
  ↓
Application

Environment
  ↓
Configuration
```

---

# 67. Docker Mental Model

Students should remember this diagram:

```text
                 Dockerfile
                     |
                     | docker build
                     ↓
               Docker Image
                     |
                     | docker run
                     ↓
                Container
                 /      \
                /        \
               ↓          ↓
           Network      Volume
               |
               ↓
           Other Services
```

And:

```text
Docker Image
     ↓
Registry
     ↓
Deployment
     ↓
Container
```

---

# 68. Most Important Docker Commands

## Images

```bash
docker images
docker pull nginx
docker build -t app:1.0 .
docker tag app:1.0 repo/app:1.0
docker push repo/app:1.0
docker rmi app:1.0
```

## Containers

```bash
docker ps
docker ps -a
docker run
docker start
docker stop
docker restart
docker rm
docker exec
docker logs
docker inspect
```

## Volumes

```bash
docker volume ls
docker volume create
docker volume inspect
docker volume rm
```

## Networks

```bash
docker network ls
docker network create
docker network inspect
docker network rm
```

## Compose

```bash
docker compose up
docker compose up -d
docker compose ps
docker compose logs
docker compose down
docker compose restart
```

---

# 69. Docker Command Cheat Sheet

| Requirement        | Command                     |
| ------------------ | --------------------------- |
| Version            | `docker --version`          |
| Information        | `docker info`               |
| Running containers | `docker ps`                 |
| All containers     | `docker ps -a`              |
| Images             | `docker images`             |
| Pull image         | `docker pull nginx`         |
| Run container      | `docker run nginx`          |
| Background         | `docker run -d nginx`       |
| Name container     | `--name app`                |
| Port mapping       | `-p 8080:80`                |
| Environment        | `-e KEY=value`              |
| Volume             | `-v volume:/data`           |
| Enter container    | `docker exec -it app sh`    |
| Logs               | `docker logs app`           |
| Inspect            | `docker inspect app`        |
| Stop               | `docker stop app`           |
| Start              | `docker start app`          |
| Remove             | `docker rm app`             |
| Build              | `docker build -t app:1.0 .` |
| Push               | `docker push repo/app:1.0`  |
| Pull               | `docker pull repo/app:1.0`  |
| Stats              | `docker stats`              |
| Networks           | `docker network ls`         |
| Volumes            | `docker volume ls`          |
| Compose up         | `docker compose up -d`      |
| Compose down       | `docker compose down`       |

---

# 70. Recommended Docker Lab Series

## Lab 1 — Docker Installation

Students:

```bash
docker --version
docker info
docker run hello-world
```

### Goal

Understand Docker installation and Docker Engine.

---

## Lab 2 — Run Nginx

```bash
docker run -d \
  --name nginx \
  -p 8080:80 \
  nginx
```

Validate:

```bash
docker ps
```

Browser:

```text
http://localhost:8080
```

---

## Lab 3 — Container Lifecycle

Practice:

```bash
docker start
docker stop
docker restart
docker rm
```

Goal:

Understand container states.

---

## Lab 4 — Logs and Exec

```bash
docker logs nginx
```

```bash
docker exec -it nginx sh
```

Goal:

Learn operational troubleshooting.

---

## Lab 5 — Environment Variables

Run:

```bash
docker run -d \
  --name env-demo \
  -e APP_ENV=dev \
  nginx
```

Validate:

```bash
docker exec env-demo env
```

---

## Lab 6 — Build Custom Image

Create:

```text
Dockerfile
index.html
```

Build:

```bash
docker build -t student-web:1.0 .
```

Run:

```bash
docker run -d \
  --name student-web \
  -p 8080:80 \
  student-web:1.0
```

---

## Lab 7 — Docker Hub

```text
Build
 ↓
Tag
 ↓
Login
 ↓
Push
 ↓
Pull
 ↓
Run
```

---

## Lab 8 — Volumes

Create:

```bash
docker volume create student-data
```

Mount:

```bash
-v student-data:/data
```

Delete container.

Create another container.

Verify data remains.

---

## Lab 9 — Networking

Create:

```bash
docker network create student-network
```

Run two containers.

Test communication using container names.

---

## Lab 10 — Docker Compose

Build:

```text
Frontend
Backend
Database
```

Run:

```bash
docker compose up -d
```

Validate:

```bash
docker compose ps
```

---

## Lab 11 — Multi-Stage Build

Create a Java application.

Build:

```text
Maven Builder
     ↓
JAR
     ↓
JRE Runtime
```

Compare:

```text
Before optimization
vs
After optimization
```

---

## Lab 12 — Docker Troubleshooting

Intentionally create:

```text
Wrong port
Wrong image
Wrong command
Wrong environment variable
Wrong volume
Wrong network
```

Students must diagnose the problem.

---

## Lab 13 — Docker Security

Practice:

```text
Non-root user
Image scanning
Minimal base image
No hardcoded secrets
```

---

## Lab 14 — Jenkins + Docker

Pipeline:

```text
Git
 ↓
Jenkins
 ↓
Maven
 ↓
Docker Build
 ↓
Test
 ↓
Push
```

---

## Lab 15 — Docker + AWS ECR

```text
Jenkins
   ↓
Docker Build
   ↓
Trivy
   ↓
ECR
```

---

## Lab 16 — Docker + Kubernetes

```text
Dockerfile
   ↓
Docker Image
   ↓
ECR
   ↓
Kubernetes
   ↓
Deployment
   ↓
Pod
```

---

# 71. Trainer Explanation — Image vs Container

Tell students:

> "Imagine a mobile application APK."

The APK is a packaged artifact.

When installed and executed, it becomes a running application.

Similarly:

```text
Docker Image
     ↓
Docker Container
```

But technically:

> A container is an isolated runtime instance created from an image.

---

# 72. Trainer Explanation — Volume

Tell students:

> "Suppose you have a temporary room. You can destroy the room, but you don't want to lose your important documents."

The room:

```text
Container
```

The documents:

```text
Persistent Data
```

The storage:

```text
Volume
```

Therefore:

```text
Container → Temporary runtime
Volume    → Persistent storage
```

---

# 73. Trainer Explanation — Network

Tell students:

> "Two people cannot communicate just because they are running. They need a communication path."

Same for containers.

```text
Container A
     |
     ↓
Docker Network
     |
     ↓
Container B
```

---

# 74. Trainer Explanation — Docker Compose

Tell students:

> "If I have one container, docker run is simple. What if my application has 10 containers?"

Example:

```text
Frontend
Backend
Database
Redis
Kafka
Nginx
Monitoring
```

Instead of manually running everything:

```text
compose.yaml
      ↓
docker compose up
      ↓
Entire application stack
```

---

# 75. Docker Enterprise Mindset

A junior engineer may think:

```text
docker run nginx
```

A senior DevOps engineer thinks:

```text
Source
 ↓
Build
 ↓
Test
 ↓
Scan
 ↓
Tag
 ↓
Registry
 ↓
Deploy
 ↓
Observe
 ↓
Rollback
```

That is the mindset students must develop.

---

# 76. Interview Questions

## Beginner

### Q1. What is Docker?

Docker is a platform for building, packaging, distributing, and running applications using containers.

### Q2. What is a container?

A container is an isolated runtime instance created from an image.

### Q3. What is an image?

An image is an immutable package/template used to create containers.

### Q4. What is Dockerfile?

A Dockerfile contains instructions used to build a Docker image.

### Q5. What is Docker Hub?

A public container registry that can store and distribute Docker images.

---

## Intermediate

### Q6. Difference between image and container?

```text
Image     → Template
Container → Running instance
```

### Q7. Difference between CMD and RUN?

```text
RUN → image build time
CMD → container startup
```

### Q8. What is EXPOSE?

It documents an intended container port.

It does not itself publish the port.

### Q9. What is port mapping?

Example:

```bash
-p 8080:80
```

Maps host port 8080 to container port 80.

### Q10. Why do we need volumes?

To persist data independently of a container's lifecycle.

---

# 77. Advanced Interview Questions

### Q11. Explain Docker image layers.

Images are built from layers corresponding to filesystem changes from image-building instructions. Layers can be reused between builds/images.

### Q12. What is multi-stage Docker build?

A technique that uses separate build and runtime stages so the final image contains only what is required to run the application.

### Q13. How do containers communicate?

Through Docker networks and container/service DNS.

### Q14. How do you troubleshoot a failed container?

Start with:

```bash
docker ps -a
docker logs
docker inspect
docker stats
docker network inspect
```

Then verify:

```text
Image
Command
Ports
Environment
Volumes
Network
Application health
Resources
```

### Q15. Why should production images avoid uncontrolled `latest` usage?

Because mutable tags can point to different image versions over time, reducing deployment reproducibility and making rollback harder.

---

# 78. Senior-Level Interview Questions

### Q16. How would you design a Docker-based CI/CD pipeline?

Expected answer:

```text
Git
 ↓
Jenkins
 ↓
Build
 ↓
Unit Test
 ↓
Docker Build
 ↓
Security Scan
 ↓
Immutable Tag
 ↓
Registry
 ↓
Deployment
 ↓
Health Check
 ↓
Monitoring
```

### Q17. How would you reduce Docker image size?

Discuss:

```text
Multi-stage builds
Minimal runtime image
Layer optimization
Build cache
Removing unnecessary packages
Excluding build artifacts
```

### Q18. How would you secure Docker images?

Discuss:

```text
Trusted base images
Image scanning
Non-root user
Minimal images
Dependency updates
No secrets in image
Controlled registries
Versioned images
Runtime restrictions
```

### Q19. How would Docker integrate with Kubernetes?

```text
Application
 ↓
Dockerfile
 ↓
Docker Image
 ↓
Registry
 ↓
Kubernetes Deployment
 ↓
Pod
```

### Q20. How do you troubleshoot "works locally but fails in production"?

Investigate:

```text
Image version
Environment variables
Secrets
Network
Ports
DNS
Volumes
CPU/memory
Architecture
Dependencies
Application logs
Container logs
Deployment configuration
```

---

# 79. Final Docker Architecture

```text
                         ┌──────────────────┐
                         │     Developer    │
                         └────────┬─────────┘
                                  │
                                  ↓
                              GitHub
                                  │
                                  ↓
                              Jenkins
                                  │
                 ┌────────────────┼────────────────┐
                 │                │                │
                 ↓                ↓                ↓
              Build             Test          SonarQube
                 │
                 ↓
           Docker Build
                 │
                 ↓
            Image Scan
                 │
                 ↓
        ┌─────────────────┐
        │ Container        │
        │ Registry         │
        │ Docker Hub/ECR   │
        └────────┬────────┘
                 │
                 ↓
              Kubernetes
                 │
        ┌────────┼────────┐
        ↓        ↓        ↓
       Pod      Pod      Pod
        │        │        │
        ↓        ↓        ↓
    Container Container Container
        │
        ↓
   Application
        │
        ├──────────────→ Network
        │
        └──────────────→ Persistent Storage
```

---

# 80. Docker Zero → Enterprise Roadmap

Students should complete Docker in this order:

```text
LEVEL 1 — FOUNDATION
│
├── What is Docker?
├── Why Docker?
├── Containers
├── Images
├── Docker Architecture
└── Basic Commands

        ↓

LEVEL 2 — CONTAINER OPERATIONS
│
├── docker run
├── docker ps
├── docker logs
├── docker exec
├── docker inspect
├── Ports
└── Environment Variables

        ↓

LEVEL 3 — IMAGE BUILDING
│
├── Dockerfile
├── FROM
├── RUN
├── COPY
├── CMD
├── ENTRYPOINT
├── EXPOSE
├── ENV
├── Layers
└── Build Cache

        ↓

LEVEL 4 — STORAGE
│
├── Volumes
├── Bind Mounts
├── Persistence
└── Backup/Restore Concepts

        ↓

LEVEL 5 — NETWORKING
│
├── Bridge
├── Custom Networks
├── DNS
├── Container Communication
└── Network Troubleshooting

        ↓

LEVEL 6 — COMPOSE
│
├── compose.yaml
├── Services
├── Networks
├── Volumes
├── Environment Variables
└── Multi-container applications

        ↓

LEVEL 7 — PRODUCTION
│
├── Healthchecks
├── Resource Limits
├── Security
├── Non-root containers
├── Image Scanning
├── Multi-stage Builds
└── Image Optimization

        ↓

LEVEL 8 — DEVOPS
│
├── Git
├── Jenkins
├── Docker Build
├── Trivy
├── Registry
├── Immutable Tags
└── CI/CD

        ↓

LEVEL 9 — CLOUD
│
├── AWS ECR
├── IAM
├── ECS
└── EKS

        ↓

LEVEL 10 — ENTERPRISE
│
├── Microservices
├── Kubernetes
├── Helm
├── GitOps
├── Monitoring
├── Logging
├── Security
├── Rollback
└── Production Operations
```

---

# 81. Final Student Assignment

Build the following application architecture:

```text
                   Browser
                      |
                      ↓
                 Nginx
                      |
                      ↓
                 Backend
                      |
             ┌────────┴────────┐
             ↓                 ↓
          PostgreSQL          Redis
```

Requirements:

### Nginx

* Custom Docker image
* Port mapping
* Custom HTML

### Backend

* Custom Docker image
* Environment variables
* Healthcheck

### PostgreSQL

* Persistent Docker volume

### Redis

* Custom Docker network

### Compose

Everything must run using:

```bash
docker compose up -d
```

### Validation

Students must demonstrate:

```bash
docker compose ps
docker compose logs
docker network ls
docker volume ls
docker inspect
docker stats
```

---

# 82. Final Trainer Message to Students

Tell your students:

> Docker is not only a command like `docker run`.
>
> Docker is a complete application packaging and runtime approach.
>
> First understand the problem.
>
> Then understand the image.
>
> Then understand the container.
>
> Then learn how to build your own image.
>
> Then learn storage and networking.
>
> Then learn Compose.
>
> Then learn security and optimization.
>
> Finally connect Docker with Git, Jenkins, registries, AWS, and Kubernetes.

The complete enterprise journey is:

```text
Code
 ↓
Git
 ↓
Build
 ↓
Dockerfile
 ↓
Docker Image
 ↓
Security Scan
 ↓
Registry
 ↓
Kubernetes
 ↓
Production
 ↓
Monitoring
 ↓
Troubleshooting
 ↓
Rollback
```

That is the **Docker → DevOps → Cloud → Kubernetes** journey.
