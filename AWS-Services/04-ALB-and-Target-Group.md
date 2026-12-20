# Application Load Balancer – NEXORA E-Commerce

## 1. Overview

Application Load Balancer (ALB) distributes incoming application traffic across registered backend EC2 instances.

It operates at Layer 7 (HTTP/HTTPS).

## 2. ALB Configuration

| Configuration | Value |
|---|---|
| Load Balancer Name | test |
| Type | Application Load Balancer |
| Scheme | Internet-facing |
| AWS Region | ap-south-1 |
| Listener | HTTP : 80 |

## 3. Target Group

| Configuration | Value |
|---|---|
| Target Group Name | alb-backend |
| Target Type | Instance |
| Protocol | HTTP |
| Port | 80 |
| Health Check Path | /health |
| Health Check Protocol | HTTP |

## 4. Request Flow

CloudFront → Application Load Balancer → Target Group → EC2 → Nginx → Node.js Backend

CloudFront forwards API requests matching the `/api/*` path to the ALB origin.

## 5. Health Checks

The ALB Target Group uses the `/health` endpoint to monitor backend instance availability.

A successful HTTP response indicates that the configured health check endpoint is responding as expected.

Unhealthy targets are not considered healthy until they pass the configured health checks.

## 6. Benefits

- Distributes incoming traffic.
- Supports multiple EC2 instances.
- Performs health monitoring.
- Integrates with EC2 Auto Scaling.
- Improves application availability.

## 7. Conclusion

The ALB and Target Group provide a central entry point for backend traffic distribution in the NEXORA infrastructure.
