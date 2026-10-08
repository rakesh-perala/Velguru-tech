# Kubernetes NGINX Ingress

## Enterprise-Level Ingress Routing, 404 Troubleshooting & URL Rewrite

---

# 1. Lab Objective

In this lab we will understand Kubernetes Ingress using the NGINX Ingress Controller.

We will build the following routing:

```text
                    Internet
                       |
                       v
              AWS LoadBalancer
                       |
                       v
            NGINX Ingress Controller
                       |
             +---------+---------+
             |                   |
          /user              /product
             |                   |
             v                   v
       user-service       product-service
             |                   |
             v                   v
        User App            Product App
```

We will also intentionally experience a real-world:

```text
HTTP 404 Not Found
```

Then troubleshoot it step-by-step and fix it using:

```yaml
nginx.ingress.kubernetes.io/rewrite-target
```

---

# 2. Business Scenario

Assume we have an e-commerce application.

The application contains multiple microservices:

```text
User Service
Product Service
Order Service
Payment Service
Notification Service
```

Instead of exposing every service through a separate LoadBalancer, we want one common entry point.

For example:

```text
https://shop.example.com/user
https://shop.example.com/product
https://shop.example.com/order
https://shop.example.com/payment
```

The Ingress Controller routes each URL to the correct Kubernetes Service.

---

# 3. Why Ingress?

Without Ingress:

```text
                    Internet
                       |
          +------------+------------+
          |            |            |
          v            v            v
     LB User       LB Product     LB Order
          |            |            |
          v            v            v
     User App      Product App    Order App
```

This can create:

* Multiple LoadBalancers
* More AWS cost
* More DNS records
* More infrastructure
* More operational complexity

With Ingress:

```text
                    Internet
                       |
                       v
                One LoadBalancer
                       |
                       v
              NGINX Ingress
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
      /user         /product        /order
        |              |              |
        v              v              v
      User          Product          Order
     Service        Service         Service
```

This gives us centralized HTTP/HTTPS routing.

---

# 4. Environment

Example environment used in this lab:

```text
Cloud       : AWS
Kubernetes  : Amazon EKS
Region      : ap-south-1
Ingress     : NGINX Ingress Controller
IngressClass: nginx
Namespace   : ingress-demo
```

Services:

```text
user-service
product-service
```

---

# 5. Application Architecture

Our namespace contains:

```text
ingress-demo
│
├── user-deployment
│      └── User Application Pods
│
├── user-service
│      └── ClusterIP :80
│
├── product-deployment
│      └── Product Application Pods
│
├── product-service
│      └── ClusterIP :80
│
└── application-ingress
```

---

# 6. Important Kubernetes Components

## 6.1 Deployment

Deployment manages application Pods.

Example:

```text
user-deployment
       |
       +---- user-pod
       |
       +---- user-pod
```

---

# 7. Kubernetes Service

The Service provides stable networking for Pods.

Example:

```text
user-service
     |
     +---- Pod 1
     |
     +---- Pod 2
```

Service:

```text
user-service:80
```

---

# 8. Ingress

Ingress defines HTTP/HTTPS routing rules.

Example:

```text
/user     → user-service
/product  → product-service
```

---

# 9. NGINX Ingress Controller

The Ingress resource itself does not process HTTP traffic.

The NGINX Ingress Controller watches the Kubernetes API and configures NGINX.

Architecture:

```text
Ingress YAML
     |
     v
Kubernetes API
     |
     v
NGINX Ingress Controller
     |
     v
NGINX Configuration
     |
     v
HTTP Routing
```

---

# 10. Check IngressClass

Always verify the available IngressClass:

```bash
kubectl get ingressclass
```

Expected:

```text
NAME
nginx
```

Check details:

```bash
kubectl describe ingressclass nginx
```

Important:

```yaml
spec:
  controller: k8s.io/ingress-nginx
```

---

# 11. Check NGINX Ingress Controller

```bash
kubectl get pods
```

Example:

```text
nginx-ingress-ingress-nginx-controller-xxxxx
```

Check Service:

```bash
kubectl get svc
```

Example:

```text
nginx-ingress-ingress-nginx-controller
```

Type:

```text
LoadBalancer
```

The AWS LoadBalancer provides an external DNS name such as:

```text
ab1b78a4a6672490ab5179799cf87910-1422841450.ap-south-1.elb.amazonaws.com
```

---

# 12. Initial Ingress Configuration

Initially we used:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: application-ingress
  namespace: ingress-demo

spec:
  ingressClassName: nginx

  rules:
    - http:
        paths:

          - path: /user
            pathType: Prefix
            backend:
              service:
                name: user-service
                port:
                  number: 80

          - path: /product
            pathType: Prefix
            backend:
              service:
                name: product-service
                port:
                  number: 80
```

This configuration is syntactically valid.

Ingress was created successfully.

---

# 13. Check Ingress

```bash
kubectl get ingress -n ingress-demo
```

Example:

```text
NAME                  CLASS   HOSTS   ADDRESS
application-ingress   nginx   *       ab1b78...
```

So we initially thought:

```text
Ingress = Working
```

But application testing showed:

```text
404 Not Found
```

This is where real troubleshooting begins.

---

# 14. The 404 Error

We tested:

```bash
curl -i http://<LOADBALANCER-DNS>/user
```

Response:

```text
HTTP/1.1 404 Not Found
```

And:

```bash
curl -i http://<LOADBALANCER-DNS>/product
```

Response:

```text
HTTP/1.1 404 Not Found
```

At first it is easy to think:

```text
NGINX Ingress is broken.
```

But we should NEVER assume the component from the error alone.

We need to trace the request.

---

# 15. Enterprise Troubleshooting Method

For an HTTP 404, check the request path layer by layer.

```text
Client
  |
  v
AWS LoadBalancer
  |
  v
Ingress Controller
  |
  v
Ingress Rule
  |
  v
Kubernetes Service
  |
  v
Pod
  |
  v
Application
```

Check each layer.

---

# 16. Layer 1 — Check Ingress

```bash
kubectl get ingress -n ingress-demo
```

Then:

```bash
kubectl describe ingress application-ingress -n ingress-demo
```

We confirmed:

```text
Ingress Class: nginx
```

and:

```text
/user      → user-service:80
/product   → product-service:80
```

Therefore the Ingress rules were being accepted.

---

# 17. Layer 2 — Check Service

```bash
kubectl get svc -n ingress-demo
```

We had:

```text
user-service
product-service
```

Both were ClusterIP services.

---

# 18. Layer 3 — Check Endpoints

This is extremely important.

Run:

```bash
kubectl get endpoints -n ingress-demo
```

Example:

```text
user-service
  172.31.x.x:80
  172.31.x.x:80

product-service
  172.31.x.x:80
  172.31.x.x:80
```

This proves:

```text
Service
   |
   +---- Pod 1
   |
   +---- Pod 2
```

The Services had valid endpoints.

Therefore:

```text
Service discovery = Working
```

---

# 19. Layer 4 — Test Service Internally

This is one of the most important troubleshooting techniques.

Start a temporary curl Pod:

```bash
kubectl run curl-test \
  --rm -it \
  --image=curlimages/curl \
  -- sh
```

Inside the Pod:

```bash
curl -i http://user-service.ingress-demo.svc.cluster.local/
```

We received:

```text
HTTP/1.1 200 OK
```

Therefore:

```text
user-service = Working
```

Now test:

```bash
curl -i http://user-service.ingress-demo.svc.cluster.local/user
```

This returned:

```text
HTTP/1.1 404 Not Found
```

This was the key discovery.

---

# 20. What Did We Discover?

The application serves:

```text
/
```

But it does NOT serve:

```text
/user
```

Similarly Product serves:

```text
/
```

but does NOT serve:

```text
/product
```

Therefore:

```text
/user      → 404
/product   → 404
/          → 200
```

This means the backend application itself expects:

```text
/
```

---

# 21. Confirming Product Service

Inside the curl Pod:

```bash
curl -i http://product-service.ingress-demo.svc.cluster.local/
```

Result:

```text
HTTP/1.1 200 OK
```

But:

```bash
curl -i http://product-service.ingress-demo.svc.cluster.local/product
```

Result:

```text
HTTP/1.1 404 Not Found
```

Therefore Product Service has the same behavior.

---

# 22. Check NGINX Ingress Controller Logs

This was the most important evidence.

Run:

```bash
kubectl logs \
  -l app.kubernetes.io/component=controller \
  --tail=100
```

Or first find the Pod:

```bash
kubectl get pods
```

Then:

```bash
kubectl logs <nginx-controller-pod>
```

The access log showed:

```text
GET /user HTTP/1.1
404
[ingress-demo-user-service-80]
172.31.x.x:80
404
```

This is very important.

NGINX was forwarding the request to:

```text
user-service:80
```

The backend returned:

```text
404
```

Therefore:

```text
Ingress routing = Working
Service routing = Working
Backend application path = Wrong
```

---

# 23. Root Cause

## Root Cause

The Ingress exposed:

```text
/user
/product
```

but forwarded those same paths to the backend.

So:

```text
Client
   |
   | GET /user
   v
NGINX Ingress
   |
   | GET /user
   v
user-service
   |
   | /user
   v
Backend NGINX
   |
   | Only serves /
   v
404
```

Same for Product:

```text
/product
   |
   v
product-service
   |
   v
/product
   |
   v
404
```

---

# 24. Why Does This Happen?

Ingress routing and application routing are two different things.

Ingress understands:

```text
/user
```

and knows:

```text
/user → user-service
```

But it does not automatically remove `/user`.

By default:

```text
/user
```

is forwarded as:

```text
/user
```

Therefore backend receives:

```text
GET /user
```

If backend only supports:

```text
GET /
```

it returns:

```text
404
```

---

# 25. Solution — URL Rewrite

We need NGINX to transform:

```text
/user
```

into:

```text
/
```

before forwarding the request.

Similarly:

```text
/product
```

must become:

```text
/
```

---

# 26. Final Ingress Configuration

The corrected `ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress

metadata:
  name: application-ingress
  namespace: ingress-demo
  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /$2

spec:
  ingressClassName: nginx

  rules:
    - http:
        paths:

          - path: /user(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: user-service
                port:
                  number: 80

          - path: /product(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: product-service
                port:
                  number: 80
```

---

# 27. Understanding the Annotation

## use-regex

```yaml
nginx.ingress.kubernetes.io/use-regex: "true"
```

This tells NGINX:

```text
Treat the path as a regular expression.
```

Therefore this:

```text
/user(/|$)(.*)
```

is interpreted as a regex.

---

# 28. Understanding the Regex

Consider:

```text
/user(/|$)(.*)
```

Break it down:

```text
/user
```

Matches the User prefix.

Then:

```text
(/|$)
```

means:

```text
/
OR
end of string
```

Then:

```text
(.*)
```

means:

```text
everything after the prefix
```

---

# 29. Regex Examples

## Request 1

```text
/user
```

Matches:

```text
/user
```

Captured second group:

```text
""
```

Rewrite:

```text
/
```

---

## Request 2

```text
/user/
```

Rewrite:

```text
/
```

---

## Request 3

```text
/user/profile
```

The second capture group becomes:

```text
profile
```

Rewrite:

```text
/profile
```

---

## Request 4

```text
/user/profile/settings
```

Rewrite:

```text
/profile/settings
```

This is why the regex is useful.

---

# 30. Understanding `$2`

Our rewrite rule is:

```yaml
nginx.ingress.kubernetes.io/rewrite-target: /$2
```

`$2` refers to the second regex capture group.

For:

```text
/user/profile
```

the regex captures:

```text
Group 1 = /
Group 2 = profile
```

Therefore:

```text
/$2
```

becomes:

```text
/profile
```

For:

```text
/user
```

Group 2 is empty.

Therefore:

```text
/$2
```

becomes:

```text
/
```

---

# 31. Final Request Flow

## User Request

Client sends:

```text
GET /user
```

NGINX receives:

```text
/user
```

Regex matches:

```text
/user(/|$)(.*)
```

Rewrite:

```text
/user → /
```

NGINX forwards:

```text
GET /
```

to:

```text
user-service:80
```

Backend responds:

```text
200 OK
```

---

# 32. Product Request

Client:

```text
GET /product
```

NGINX:

```text
/product
```

Regex:

```text
/product(/|$)(.*)
```

Rewrite:

```text
/product → /
```

Backend request:

```text
GET /
```

Destination:

```text
product-service:80
```

Response:

```text
200 OK
```

---

# 33. Apply the Configuration

Delete old Ingress if required:

```bash
kubectl delete ingress application-ingress -n ingress-demo
```

Apply new configuration:

```bash
kubectl apply -f ingress.yaml
```

Check:

```bash
kubectl get ingress -n ingress-demo
```

Expected:

```text
NAME                  CLASS   HOSTS   ADDRESS
application-ingress   nginx   *       <AWS-LOADBALANCER-DNS>
```

---

# 34. Validate User Service

Run:

```bash
curl -i http://<LOADBALANCER-DNS>/user
```

Expected:

```text
HTTP/1.1 200 OK
```

Application response:

```text
USER APPLICATION
Welcome to User Service
Request successfully reached USER application.
```

---

# 35. Validate Product Service

Run:

```bash
curl -i http://<LOADBALANCER-DNS>/product
```

Expected:

```text
HTTP/1.1 200 OK
```

Application response:

```text
PRODUCT APPLICATION
Welcome to Product Service
Request successfully reached PRODUCT application.
```

---

# 36. Before vs After

## Before Fix

```text
Client
 |
 | /user
 v
Ingress
 |
 | /user
 v
user-service
 |
 | /user
 v
Backend
 |
 | does not exist
 v
404 ❌
```

## After Fix

```text
Client
 |
 | /user
 v
Ingress
 |
 | rewrite /user → /
 v
user-service
 |
 | /
 v
Backend
 |
 v
200 OK ✅
```

---

# 37. Troubleshooting Decision Tree

When Ingress returns 404:

```text
                 404
                  |
                  v
        Check Ingress resource
                  |
          +-------+-------+
          |               |
       Missing?         Exists?
          |               |
       Fix it            |
                          v
                  Check IngressClass
                          |
                          v
                  Check Controller
                          |
                          v
                    Check Service
                          |
                          v
                   Check Endpoints
                          |
                          v
                 Test Service directly
                          |
                          v
                 Test backend path
                          |
              +-----------+-----------+
              |                       |
             200                     404
              |                       |
              v                       v
         Ingress path           Backend path issue
         /rewrite issue
```

---

# 38. Essential Troubleshooting Commands

## Check Namespace

```bash
kubectl get ingress -n ingress-demo
```

---

## Describe Ingress

```bash
kubectl describe ingress application-ingress -n ingress-demo
```

---

## Check Services

```bash
kubectl get svc -n ingress-demo
```

---

## Check Endpoints

```bash
kubectl get endpoints -n ingress-demo
```

---

## Check EndpointSlices

```bash
kubectl get endpointslice -n ingress-demo
```

---

## Check Pods

```bash
kubectl get pods -n ingress-demo -o wide
```

---

## Check Pod Logs

```bash
kubectl logs <pod-name> -n ingress-demo
```

---

## Test Service Internally

```bash
kubectl run curl-test \
  --rm -it \
  --image=curlimages/curl \
  -- sh
```

Then:

```bash
curl -i http://user-service.ingress-demo.svc.cluster.local/
```

---

## Check NGINX Controller Logs

```bash
kubectl logs <nginx-controller-pod>
```

For recent logs:

```bash
kubectl logs <nginx-controller-pod> --tail=100
```

Follow logs:

```bash
kubectl logs -f <nginx-controller-pod>
```

---

# 39. Important Difference — 404 From Where?

A `404` does not automatically mean Ingress is broken.

There can be different sources.

## Case 1 — NGINX Ingress itself returns 404

Possible reasons:

```text
No matching host
No matching path
Wrong IngressClass
Ingress not loaded
```

---

## Case 2 — Backend application returns 404

Example:

```text
Ingress matched
      |
      v
Service matched
      |
      v
Pod reached
      |
      v
Application doesn't understand URL
      |
      v
404
```

This was our case.

---

# 40. How We Proved It

The NGINX access log showed:

```text
[ingress-demo-user-service-80]
172.31.x.x:80
404
```

This proves NGINX forwarded the request to the backend.

Then the internal test showed:

```bash
curl http://user-service.ingress-demo.svc.cluster.local/
```

returned:

```text
200 OK
```

while:

```bash
curl http://user-service.ingress-demo.svc.cluster.local/user
```

returned:

```text
404
```

Therefore the root cause was:

```text
Incorrect backend URL path
```

---

# 41. Enterprise RCA

## Incident

User and Product endpoints returned HTTP 404 through the Kubernetes NGINX Ingress.

## Impact

The following endpoints were unavailable:

```text
/user
/product
```

## Detection

External curl request returned:

```text
404 Not Found
```

## Investigation

Checked:

```text
Ingress
Service
Endpoints
Pods
Backend application
NGINX controller logs
```

## Findings

Ingress correctly routed:

```text
/user → user-service
/product → product-service
```

Services had healthy endpoints.

Backend application responded:

```text
/       → 200
/user   → 404
/product → 404
```

## Root Cause

The backend applications were designed to serve `/`, while the Ingress forwarded the original prefixed paths.

## Corrective Action

Configured NGINX rewrite:

```yaml
nginx.ingress.kubernetes.io/use-regex: "true"
nginx.ingress.kubernetes.io/rewrite-target: /$2
```

## Validation

```text
/user     → 200 OK
/product  → 200 OK
```

## Prevention

Before production deployment:

* Validate backend URL paths
* Test Service directly
* Test Ingress externally
* Validate rewrite rules
* Add automated smoke tests
* Monitor 4xx rates
* Configure alerts
* Document routing contracts

---

# 42. Enterprise Best Practices

## 1. Do Not Use `latest`

Avoid:

```text
image: myapp:latest
```

Use immutable versions:

```text
myapp:1.0.0
myapp:1.0.1
```

---

## 2. Use HTTPS

Production should use:

```text
HTTPS
```

instead of:

```text
HTTP
```

Typically:

```text
Internet
   |
   v
HTTPS :443
   |
   v
Ingress
```

---

## 3. Use TLS Certificates

For production:

```text
TLS Certificate
      |
      v
Ingress
      |
      v
HTTPS
```

Certificate management can be automated using:

```text
cert-manager
```

---

## 4. Use DNS

Instead of directly exposing:

```text
ab1b78....amazonaws.com
```

use:

```text
shop.example.com
```

---

## 5. Use Separate Namespaces

Example:

```text
dev
stage
prod
```

Avoid putting every application into:

```text
default
```

---

## 6. Monitor 4xx and 5xx

Important metrics:

```text
HTTP 2xx
HTTP 3xx
HTTP 4xx
HTTP 5xx
Request latency
Request rate
Backend errors
```

A sudden increase in:

```text
404
```

can indicate:

* Bad deployment
* Incorrect routing
* Missing endpoint
* Rewrite problem
* Application path change

---

# 43. Ingress vs Service

Remember:

```text
Service
```

provides:

```text
Stable internal networking
```

Ingress provides:

```text
HTTP/HTTPS routing
```

Architecture:

```text
Internet
   |
   v
Ingress
   |
   v
Service
   |
   v
Pod
```

---

# 44. Ingress vs LoadBalancer Service

A Service of type:

```yaml
type: LoadBalancer
```

can expose an individual application.

Example:

```text
AWS LB
 |
 v
user-service
```

Ingress allows centralized routing:

```text
AWS LB
 |
 v
Ingress
 |
 +---- /user ----> user-service
 |
 +---- /product -> product-service
 |
 +---- /order ---> order-service
```

---

# 45. Common Mistakes

## Mistake 1

Using the AWS LoadBalancer DNS as:

```yaml
ingressClassName:
```

Wrong:

```yaml
ingressClassName: ab1b78...amazonaws.com
```

Correct:

```yaml
ingressClassName: nginx
```

---

## Mistake 2

Mixing AWS ALB annotations with NGINX Ingress.

For example:

```yaml
alb.ingress.kubernetes.io/scheme
```

belongs to the AWS Load Balancer Controller architecture.

Our current controller is:

```text
NGINX Ingress Controller
```

Therefore use NGINX annotations when required.

---

## Mistake 3

Assuming every 404 is an Ingress problem.

Always test:

```text
Ingress
   ↓
Service
   ↓
Pod
   ↓
Application path
```

---

## Mistake 4

Testing only externally.

Always test internally too:

```bash
curl http://user-service.ingress-demo.svc.cluster.local/
```

This isolates the problem.

---

# 46. Production Request Flow

A typical enterprise architecture can look like:

```text
                         Internet
                            |
                            v
                         Route53
                            |
                            v
                     AWS LoadBalancer
                            |
                            v
                   NGINX Ingress
                            |
          +-----------------+------------------+
          |                 |                  |
          v                 v                  v
       /user             /product           /order
          |                 |                  |
          v                 v                  v
    user-service      product-service     order-service
          |                 |                  |
          v                 v                  v
       Pods              Pods               Pods
          |                 |                  |
          v                 v                  v
      Database          Database           Database
```

---

# 47. Key Learning From This Lab

The most important lesson is:

```text
Ingress routing
        ≠
Application routing
```

Ingress can correctly route:

```text
/user → user-service
```

but the backend may still return:

```text
404
```

because it expects:

```text
/
```

Therefore always verify the complete request path.

---

# 48. Golden Troubleshooting Rule

When debugging Kubernetes networking:

```text
Don't guess.
Trace.
```

Trace:

```text
Client
 ↓
LoadBalancer
 ↓
Ingress Controller
 ↓
Ingress Rule
 ↓
Service
 ↓
Endpoint
 ↓
Pod
 ↓
Application
```

At every layer ask:

```text
Is this component receiving the request?
What path is it receiving?
What response is it returning?
```

---

# 49. Interview Questions

## Q1. What is Kubernetes Ingress?

Ingress is a Kubernetes API resource that defines HTTP/HTTPS routing rules for exposing services through a common entry point.

---

## Q2. Does Ingress itself process traffic?

No.

The Ingress resource defines routing rules.

An Ingress Controller such as NGINX processes the actual traffic.

---

## Q3. Why did `/user` return 404?

Because the backend application expected `/`, but NGINX forwarded `/user`.

---

## Q4. How did you troubleshoot the issue?

I checked:

```text
Ingress
Service
Endpoints
Pods
Internal Service connectivity
NGINX controller logs
Backend URL path
```

---

## Q5. Why did the Service test return 200 for `/`?

Because the application serves `/`.

---

## Q6. Why did `/user` return 404 internally?

Because the application does not expose `/user`.

---

## Q7. What is `rewrite-target`?

It changes the request URI before NGINX forwards the request to the backend.

---

## Q8. Why use regex?

Regex allows us to capture the portion of the URL that should be preserved.

Example:

```text
/user/profile
```

can become:

```text
/profile
```

---

## Q9. What does `$2` mean?

`$2` refers to the second regex capture group.

---

## Q10. What is the difference between Service and Ingress?

Service provides stable networking to Pods.

Ingress provides HTTP/HTTPS routing to Services.

---

# 50. Final Architecture

```text
                         INTERNET
                            |
                            v
                  AWS LoadBalancer
                            |
                            v
                NGINX INGRESS CONTROLLER
                            |
                     application-ingress
                            |
             +--------------+--------------+
             |                             |
          /user                         /product
             |                             |
             v                             v
       Regex Matching                Regex Matching
             |                             |
             v                             v
      Rewrite /user → /           Rewrite /product → /
             |                             |
             v                             v
       user-service                 product-service
             |                             |
             v                             v
       User Application             Product Application
             |                             |
             v                             v
          200 OK                        200 OK
```

---

# 51. Final Validation Checklist

```text
[✓] EKS cluster running
[✓] NGINX Ingress Controller running
[✓] IngressClass nginx available
[✓] AWS LoadBalancer created
[✓] Ingress resource created
[✓] User Service available
[✓] Product Service available
[✓] Service endpoints available
[✓] Backend application reachable
[✓] Initial 404 reproduced
[✓] Controller logs inspected
[✓] Backend path tested
[✓] Root cause identified
[✓] Regex rewrite configured
[✓] /user returns 200
[✓] /product returns 200
```

---

# 52. One-Line Production Lesson

```text
A successful Ingress configuration does not guarantee a successful application response.

Always verify:

Ingress → Service → Endpoint → Pod → Application Path
```

That is the complete enterprise troubleshooting approach.

=================================

We actually traced the request end-to-end and proved where the 404 was coming from.

The key lesson to remember:

404
 ↓
Don't immediately blame Ingress
 ↓
Ingress
 ↓
Service
 ↓
Endpoints
 ↓
Pod
 ↓
Application
 ↓
Actual URL/path

And your final fix:

/user
   ↓
NGINX Ingress
   ↓
rewrite → /
   ↓
user-service
   ↓
200 OK ✅

Same for Product.

That's real DevOps troubleshooting, bro — not just memorizing YAML. 💪🔥

Next time you see an Ingress 404, you'll immediately know how to isolate the layer instead of guessing.

=============================================================================================

# 🚨 Kubernetes Ingress 404 — Quick Troubleshooting Golden Rule

Whenever you see:

```text
HTTP 404 Not Found
```

**Don't panic and don't immediately change the YAML.** 😄

A `404` does **not automatically mean that Ingress is broken**.

The request may have successfully passed through Ingress and Service but failed at the backend application because the application does not understand the requested URL path.

---

# 🔍 Follow This Troubleshooting Flow

```text
                         HTTP 404
                            |
                            v
                    Check Ingress
                            |
                            v
                  Check IngressClass
                            |
                            v
                  Check Controller
                            |
                            v
                     Check Service
                            |
                            v
                    Check Endpoints
                            |
                            v
              Test Service Directly
                            |
                            v
                 Check Pod/Application
                            |
                            v
                 Check Actual URL Path
                            |
                            v
                    Fix + Validate
```

---

# 🧪 Step-by-Step 404 Investigation

## 1. Check Ingress

```bash
kubectl get ingress -n <namespace>
```

Then:

```bash
kubectl describe ingress <ingress-name> -n <namespace>
```

Verify:

```text
Ingress exists
IngressClass is correct
Path is correct
Backend Service is correct
Backend port is correct
```

---

# 2. Check IngressClass

```bash
kubectl get ingressclass
```

Verify that the expected class exists.

Example:

```text
nginx
```

Check details:

```bash
kubectl describe ingressclass nginx
```

---

# 3. Check NGINX Ingress Controller

```bash
kubectl get pods
```

Find the NGINX Ingress Controller Pod.

Then:

```bash
kubectl logs <nginx-controller-pod>
```

For recent logs:

```bash
kubectl logs <nginx-controller-pod> --tail=100
```

Look for:

```text
404
upstream
backend
service
rewrite
```

---

# 4. Check Kubernetes Service

```bash
kubectl get svc -n <namespace>
```

Verify:

```text
Service exists
Service name is correct
Service port is correct
Service type is correct
```

Example:

```text
user-service
product-service
```

---

# 5. Check Endpoints

This is a very important step.

```bash
kubectl get endpoints -n <namespace>
```

Or:

```bash
kubectl get endpointslice -n <namespace>
```

You should see Pod IPs.

Example:

```text
user-service
    |
    +---- 172.31.x.x:80
    |
    +---- 172.31.x.x:80
```

If there are no endpoints:

```text
Service
   |
   X
   |
No healthy matching Pods
```

Then investigate:

```bash
kubectl get pods -n <namespace>
```

and:

```bash
kubectl describe svc <service-name> -n <namespace>
```

---

# 6. Test the Service Directly

Never troubleshoot Ingress only from the outside.

Create a temporary curl Pod:

```bash
kubectl run curl-test \
  --rm -it \
  --image=curlimages/curl \
  -- sh
```

Then test the Service:

```bash
curl -i http://<service-name>.<namespace>.svc.cluster.local/
```

Example:

```bash
curl -i http://user-service.ingress-demo.svc.cluster.local/
```

If this returns:

```text
HTTP/1.1 200 OK
```

then the Service and backend connectivity are working.

---

# 7. Test the Actual Application Path

This is where we found our real problem.

Test `/`:

```bash
curl -i http://user-service.ingress-demo.svc.cluster.local/
```

Result:

```text
HTTP/1.1 200 OK
```

Then test:

```bash
curl -i http://user-service.ingress-demo.svc.cluster.local/user
```

Result:

```text
HTTP/1.1 404 Not Found
```

This tells us:

```text
/       → 200 OK
/user   → 404
```

Therefore:

```text
Service = Working
Pod     = Working
Network = Working
Application = Working

BUT

Application does not support /user
```

---

# 8. Check Pod/Application

Check Pods:

```bash
kubectl get pods -n <namespace> -o wide
```

Check logs:

```bash
kubectl logs <pod-name> -n <namespace>
```

If necessary, enter the Pod:

```bash
kubectl exec -it <pod-name> -n <namespace> -- sh
```

Then investigate:

```text
Application configuration
Application context path
Web server configuration
Available URL paths
Nginx configuration
Spring Boot context-path
```

---

# 9. Check the Actual URL Path

This is one of the most important questions:

> **What URL path does the backend application actually expect?**

Example:

Ingress exposes:

```text
/user
```

but backend expects:

```text
/
```

Then:

```text
/user → 404
```

because the backend receives:

```text
/user
```

instead of:

```text
/
```

---

# 🔥 Our Real Incident

We had:

```text
Client
   |
   | GET /user
   v
AWS LoadBalancer
   |
   v
NGINX Ingress
   |
   | /user
   v
user-service
   |
   v
User Application
   |
   X
   |
  404
```

We initially had:

```yaml
path: /user
```

So NGINX forwarded:

```text
/user
```

to the backend.

But our backend application only served:

```text
/
```

Therefore:

```text
/user → 404
```

---

# 🔧 The Fix

We added NGINX rewrite configuration:

```yaml
annotations:
  nginx.ingress.kubernetes.io/use-regex: "true"
  nginx.ingress.kubernetes.io/rewrite-target: /$2
```

And changed the path:

```yaml
- path: /user(/|$)(.*)
```

Now the request flow is:

```text
Client
   |
   | /user
   v
NGINX Ingress
   |
   | Rewrite /user → /
   v
user-service
   |
   | /
   v
User Application
   |
   v
200 OK ✅
```

For Product:

```text
/product
    |
    v
NGINX Ingress
    |
    | Rewrite /product → /
    v
product-service
    |
    v
200 OK ✅
```

---

# 🧠 The Most Important Lesson

Remember:

```text
Ingress routing
       ≠
Application routing
```

Ingress can successfully route:

```text
/user → user-service
```

but the backend can still return:

```text
404
```

because the backend may only understand:

```text
/
```

Therefore:

> **A successful Ingress route does not automatically mean that the backend URL is valid.**

---

# 🏆 Golden 404 Troubleshooting Rule

Whenever you see:

```text
HTTP 404
```

**Do not immediately change YAML.**

First trace:

```text
                         404
                          |
                          v
                  ┌───────────────┐
                  │    Ingress    │
                  └───────┬───────┘
                          |
                          v
                  ┌───────────────┐
                  │ IngressClass  │
                  └───────┬───────┘
                          |
                          v
                  ┌───────────────┐
                  │   Controller  │
                  └───────┬───────┘
                          |
                          v
                  ┌───────────────┐
                  │    Service    │
                  └───────┬───────┘
                          |
                          v
                  ┌───────────────┐
                  │   Endpoints   │
                  └───────┬───────┘
                          |
                          v
                  ┌───────────────┐
                  │ Service Test  │
                  └───────┬───────┘
                          |
                          v
                  ┌───────────────┐
                  │ Pod/Application│
                  └───────┬───────┘
                          |
                          v
                  ┌───────────────┐
                  │ Actual Path   │
                  └───────┬───────┘
                          |
                          v
                    Fix + Validate
```

---

# 💼 Interview Answer

If an interviewer asks:

> **"You received 404 from Kubernetes Ingress. How would you troubleshoot it?"**

Answer:

> "I would not immediately assume that the Ingress is broken. I would trace the request layer by layer. First I would check the Ingress and IngressClass, then the NGINX Ingress Controller logs, Service, Endpoints and Pods. After that I would test the backend Service directly from inside the cluster. If the Service works for `/` but returns 404 for the Ingress path such as `/user`, I would verify the application's expected context path and check whether an NGINX rewrite is required. Then I would apply the fix and validate both the backend directly and the external Ingress endpoint."

---

# 🚀 Production Mindset

This is the mindset we should follow in real enterprise environments:

```text
Break
  ↓
Observe
  ↓
Collect Evidence
  ↓
Isolate Layer
  ↓
Find Root Cause
  ↓
Fix
  ↓
Validate
  ↓
Document RCA
  ↓
Prevent Recurrence
```

**Don't guess.**

**Don't randomly change YAML.**

**Trace the request.**

---

# ⭐ Our Real Incident — One-Line RCA

> **Ingress was working. Service was working. Pods were working. The backend application path was wrong.**

The fix was:

```text
/user
   ↓
NGINX rewrite
   ↓
/
   ↓
user-service
   ↓
200 OK
```

And:

```text
/product
   ↓
NGINX rewrite
   ↓
/
   ↓
product-service
   ↓
200 OK
```

---

# 🔥 DevOps Learning Pattern

This is the pattern we should follow for every production issue:

```text
BREAK
  ↓
INVESTIGATE
  ↓
UNDERSTAND
  ↓
FIX
  ↓
VALIDATE
  ↓
DOCUMENT
  ↓
REMEMBER
```

This is how we move from:

```text
Command Executor
```

to:

```text
DevOps Engineer
```

and eventually:

```text
Senior / Lead DevOps Engineer
```

