# Kong, ExternalDNS and AWS ALB – Architecture & Troubleshooting Guide

## 1. Overview

During the AWS EKS deployment, the Kubernetes application and Kong Gateway were mostly working correctly.

The primary issue was related to **DNS ownership and ExternalDNS configuration**, along with a separate **AWS Application Load Balancer (ALB) health-check configuration issue**.

This document explains the original architecture, root causes, troubleshooting steps, implemented fixes, and recommended configurations.

---

## 2. Intended Architecture

The objective is to expose multiple AI agents running inside a single Kubernetes Pod through Kong Gateway and an AWS ALB.

### High-Level Architecture

```text
                    Browser
                       |
                       v
                  Route 53 DNS
                       |
                       v
                 AWS ALB (HTTPS)
                       |
                       v
                  Kong Gateway
                       |
                       v
          enterprise-ai-agents Service
                       |
                       v
                  ONE POD
             +----------------+
             | Agent1 :8000   |
             | Agent2 :8001   |
             | Agent3 :8002   |
             | Agent4 :8004   |
             +----------------+
```

### Request Flow

1. The browser accesses the application hostname.
2. Route 53 resolves the hostname to the AWS ALB.
3. The ALB forwards traffic to the Kong Gateway Service.
4. Kong routes requests based on URL paths.
5. The Kubernetes Service forwards traffic to the appropriate agent port.
6. The corresponding AI agent processes the request.

---

## 3. Root Cause #1 – Incorrect Route 53 DNS Target

### Original DNS Configuration

The application hostname was:

```text
app.932431569521.realhandsonlabs.net
```

However, Route 53 was resolving this hostname to:

```text
172.20.152.208
```

This IP address belonged to the Kong Kubernetes Service ClusterIP.

### Why Was This a Problem?

A Kubernetes ClusterIP is a private virtual IP used for internal cluster communication.

It is not directly accessible from an external browser over the public internet.

The incorrect architecture was:

```text
Browser
   |
   v
Route 53
   |
   v
172.20.152.208
(Kong ClusterIP)
   |
   X
External browser cannot directly access it.
```

### Expected DNS Configuration

The hostname should resolve to the AWS ALB instead.

Expected ALB hostname:

```text
k8s-sharedalb-30f8f4d40e-659511948.us-east-1.elb.amazonaws.com
```

After correcting ExternalDNS, DNS resolution returned:

```text
34.199.12.2
98.83.90.228
52.0.155.165
```

These addresses belonged to the AWS ALB.

**Result:** Route 53 was resolving the application hostname to the ALB rather than the Kong ClusterIP.

---

## 4. Root Cause #2 – ExternalDNS Ownership Conflict

### Original ExternalDNS Configuration

ExternalDNS was configured with:

```text
--source=ingress
--source=service
--policy=sync
--registry=txt
--txt-owner-id=kong-platform
```

### What Was Happening?

ExternalDNS was monitoring multiple Kubernetes resources.

For example:

```text
ExternalDNS
    |
    +---- demo/httpbin
    |
    +---- enterprise-ai/enterprise-ai-agents
    |
    +---- kong/kong-proxy
```

All three resources were associated with the same application hostname:

```text
app.932431569521.realhandsonlabs.net
```

However, their DNS targets were different.

| Kubernetes Resource | Namespace | DNS Target |
|---|---|---|
| httpbin | demo | 172.20.152.208 |
| enterprise-ai-agents | enterprise-ai | 172.20.152.208 |
| kong-proxy | kong | AWS ALB hostname |

This created conflicting DNS sources for the same hostname.

### Understanding the TXT Ownership Records

ExternalDNS uses TXT records to track ownership of DNS records.

For example:

```text
external-dns/resource=ingress/demo/httpbin
```

Later, another resource appeared:

```text
external-dns/resource=ingress/enterprise-ai/enterprise-ai-agents
```

This indicated that ExternalDNS was tracking the same DNS name through multiple Kubernetes resources.

Because multiple Ingress resources were advertising the same hostname, ExternalDNS could publish an incorrect target.

**Root Cause:** Multiple Kubernetes resources were attempting to manage the same Route 53 hostname.

---

## 5. Correct Ingress Design

The recommended design is to have one public entry point responsible for DNS publication.

### A. ALB Ingress

The ALB Ingress should own the public application hostname.

```text
Host:
app.932431569521.realhandsonlabs.net
```

Its responsibility:

- Advertise the public hostname to ExternalDNS.
- Provision or configure the AWS ALB.
- Forward incoming traffic to Kong.
- Handle TLS termination as configured.

### B. Kong Application Ingresses

Kong Ingress resources should manage application-level routing.

For example:

```text
/agent1
/agent2
/agent3
/agent4
```

They should not independently publish the public DNS hostname.

Conceptually:

```text
ALB Ingress
     |
     v
AWS ALB
     |
     v
Kong Gateway
     |
     +---- /agent1
     |
     +---- /agent2
     |
     +---- /agent3
     |
     +---- /agent4
```

---

## 6. What We Changed – ExternalDNS Configuration

### Step 1: Remove Duplicate Hostname Annotations

We removed the ExternalDNS hostname annotation from:

- `demo/httpbin`
- `enterprise-ai/enterprise-ai-agents`

Only the Kong proxy Ingress was retained as the DNS owner.

### Step 2: Keep the DNS Annotation on the ALB Ingress

The following annotation should exist on the ALB Ingress:

```yaml
metadata:
  annotations:
    external-dns.alpha.kubernetes.io/hostname: app.932431569521.realhandsonlabs.net
```

This tells ExternalDNS which hostname should be published.

### Step 3: Restrict ExternalDNS Using an Annotation Filter

We added the following argument:

```text
--annotation-filter=external-dns.alpha.kubernetes.io/hostname
```

The effective configuration became:

```text
--source=ingress
--source=service
--policy=sync
--registry=txt
--txt-owner-id=kong-platform
--annotation-filter=external-dns.alpha.kubernetes.io/hostname
```

Now ExternalDNS processes only Ingress resources carrying the specified annotation.

**Important:** An annotation filter restricts the resources considered by ExternalDNS. It does not itself guarantee that only one resource advertises a particular hostname. Avoid duplicate hostname ownership.

---

## 7. Root Cause #3 – AWS ALB Health Check Failure

After resolving the DNS ownership issue, we identified another problem with the ALB target health checks.

### Original Health Check Configuration

The ALB was checking:

```text
Kong Proxy Port: 8000
Health Check Path: /
```

However, Kong Proxy returned:

```text
HTTP 404
```

for the root path.

As a result, the ALB marked the target as unhealthy.

### Observed Error

```text
Target.ResponseCodeMismatch

Health checks failed with codes: [404]
```

### Why Did This Happen?

The Kong proxy listener and Kong status endpoint serve different purposes.

The proxy port handles application traffic, whereas the status endpoint provides health information.

The Kong status endpoint was:

```text
Port: 8100
Path: /status
```

It returned:

```text
HTTP 200
```

### Corrected ALB Health Check Configuration

We updated the ALB Ingress annotations:

```yaml
alb.ingress.kubernetes.io/healthcheck-port: "8100"
alb.ingress.kubernetes.io/healthcheck-path: /status
```

After the change:

```text
TargetHealth:

State: healthy
```

**Result:** The ALB health-check issue was resolved.

---

## 8. What Was Already Working?

It is important to distinguish the DNS problem from the Kong application routing.

We tested the following request flow:

```text
Kong Gateway
     |
     v
   /agent3
     |
     v
Kubernetes Service
     |
     v
  Port 8002
     |
     v
   Agent 3
```

The request successfully returned the Agent 3 HTML response.

This confirmed that:

- Kong Gateway was operational.
- Kong routing rules were working.
- The Kubernetes Service was routing traffic correctly.
- The backend agent was responding.

The main issue was external application accessibility.

### Incorrect Request Flow

```text
Browser
   |
   v
Route 53
   |
   v
172.20.152.208
(Kong ClusterIP)
   |
   X
External access failure
```

### Correct Request Flow

```text
Browser
   |
   v
Route 53
   |
   v
AWS ALB
   |
   v
Kong Gateway
   |
   v
Agent 3
```

---

## 9. Recommended Terraform and Kubernetes Configuration

### A. ALB Ingress – DNS Ownership

Keep the ExternalDNS hostname annotation on the ALB Ingress.

```yaml
metadata:
  annotations:
    external-dns.alpha.kubernetes.io/hostname: app.932431569521.realhandsonlabs.net
```

### B. Kong Application Ingress

Do not configure the ExternalDNS hostname annotation on individual Kong application Ingress resources.

Example:

```yaml
metadata:
  annotations:
    konghq.com/strip-path: "true"

spec:
  ingressClassName: kong
```

Use the appropriate path and backend service configuration for each agent.

### C. ALB Health Check

Keep the following annotations on the ALB Ingress:

```yaml
alb.ingress.kubernetes.io/healthcheck-port: "8100"
alb.ingress.kubernetes.io/healthcheck-path: /status
```

Verify that the status endpoint is accessible from the ALB target group and that the health-check success codes are configured correctly.

### D. ExternalDNS Configuration

Recommended starting configuration:

```text
--source=ingress
--policy=sync
--registry=txt
--txt-owner-id=kong-platform
--annotation-filter=external-dns.alpha.kubernetes.io/hostname
```

For this architecture, consider removing:

```text
--source=service
```

if ExternalDNS does not need to publish DNS records for Kubernetes Services.

This reduces the number of possible DNS sources and simplifies ownership management.

---

## 10. Final Architecture

The following represents the intended final deployment.

```text
                       Internet
                          |
                          v
                   +-------------+
                   |  Route 53   |
                   |             |
                   | app.example |
                   +------+------+
                          |
                          v
                +-------------------+
                |     AWS ALB       |
                |  Internet Facing  |
                |     HTTPS         |
                +---------+---------+
                          |
                          v
                   +-------------+
                   | Kong Service|
                   |    :80/443  |
                   +------+------+
                          |
                          v
                   +-------------+
                   | Kong Proxy  |
                   |    :8000    |
                   +------+------+
                          |
              +-----------+-----------+
              |           |           |
              v           v           v
           /agent1     /agent2     /agent3
              |           |           |
              +-----------+-----------+
                          |
                          v
                +----------------------+
                |   Enterprise AI Pod  |
                |                      |
                | Agent1 :8000         |
                | Agent2 :8001         |
                | Agent3 :8002         |
                | Agent4 :8004         |
                +----------------------+
```

---

## 11. Troubleshooting and Validation Commands

### Check ExternalDNS Deployment

```bash
kubectl get pods -n kube-system | grep external-dns
```

### Check ExternalDNS Logs

```bash
kubectl logs -n kube-system \
  deployment/external-dns \
  --tail=100
```

### Check Ingress Resources

```bash
kubectl get ingress -A
```

### Check ExternalDNS Annotations

```bash
kubectl get ingress -A -o yaml | grep -A5 external-dns
```

### Check Kong Services

```bash
kubectl get svc -n kong
```

### Check ALB Ingress

```bash
kubectl get ingress -A
```

### Verify DNS Resolution

```bash
nslookup app.932431569521.realhandsonlabs.net
```

### Verify Kong Application Routing

```bash
curl -k \
  https://<ALB-DNS-NAME> \
  -H "Host: app.932431569521.realhandsonlabs.net"
```

### Verify ALB Target Health

```bash
aws elbv2 describe-target-health \
  --target-group-arn <TARGET-GROUP-ARN> \
  --query 'TargetHealthDescriptions[*].[Target.Id,TargetHealth.State,TargetHealth.Reason]' \
  --output table
```

---

## 12. Key Lessons Learned

| Component | Lesson |
|---|---|
| Route 53 | Public application DNS must resolve to the intended public entry point, not a Kubernetes ClusterIP. |
| ExternalDNS | Avoid multiple Kubernetes resources advertising the same hostname. |
| TXT Registry | TXT ownership records help ExternalDNS track DNS record ownership. |
| ALB | Configure health checks against an endpoint that returns a successful response. |
| Kong Gateway | Keep application-level routing separate from public DNS management. |
| Kubernetes Ingress | Use a single, clearly defined public DNS owner. |
| Terraform | Validate resource ownership and dependencies before deploying infrastructure. |
| Troubleshooting | Test each network layer independently before changing working components. |

---

## 13. Final Root Cause Summary

The deployment had two separate issues:

**Issue 1 – DNS/ExternalDNS ownership conflict**

Multiple Kubernetes Ingress resources advertised the same public hostname. ExternalDNS consequently had conflicting DNS targets and published the Kong ClusterIP instead of the ALB.

**Resolution:**
- Removed duplicate ExternalDNS hostname annotations.
- Kept the hostname annotation on the ALB Ingress.
- Restricted ExternalDNS using an annotation filter.
- Reviewed whether Service discovery was necessary.

**Issue 2 – AWS ALB health-check failure**

The ALB initially checked Kong Proxy port `8000` at `/`, which returned HTTP 404.

**Resolution:**
- Changed the health-check port to `8100`.
- Changed the health-check path to `/status`.
- Verified that the ALB target became healthy.

### Final Conclusion

The original problem was primarily an ExternalDNS DNS ownership and configuration issue, not a Kong application-routing failure.

Kong and the backend AI agents were already functioning. Correcting DNS ownership restored the external traffic path, while correcting the ALB health check resolved the separate target-health issue.

**Architecture principle to remember:**

> One public hostname → One DNS owner → One ALB entry point → Kong Gateway → Multiple backend AI agents.
