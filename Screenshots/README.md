# NEXORA – AWS Implementation & Testing Evidence

This folder documents the actual AWS infrastructure configuration, application deployment, and terminal-based validation performed for the NEXORA E-Commerce project.

## 1. Deployed E-Commerce Website

The NEXORA frontend is hosted using Amazon S3 and delivered through Amazon CloudFront.

![NEXORA Website](01-website-homepage.png)
![NEXORA Website](02-website-order.png)

**What this demonstrates:**
- Deployed E-Commerce frontend.
- Website accessibility through CloudFront.
- Frontend application interface.

## 2. EC2 Launch Template

![EC2 Launch Template](02-launch-template.png)

**What this demonstrates:**
- Launch Template configuration.
- EC2 instance launch settings.
- Configuration used by the Auto Scaling Group.

## 3. Amazon CloudFront

### CloudFront Origins

![CloudFront Origins](03-cloudfront-origins.png)

**What this demonstrates:**
- S3 origin for frontend delivery.
- Application Load Balancer origin for backend requests.

### CloudFront Behaviors

![CloudFront Behaviors](04-cloudfront-behaviors.png)

**What this demonstrates:**
- Default behavior (`*`) routes requests to S3.
- `/api/*` behavior routes API requests to ALB.

## 4. EC2 Auto Scaling Group

![Auto Scaling Group](05-auto-scaling-group.png)

**What this demonstrates:**
- Auto Scaling Group configuration.
- Desired, minimum, and maximum capacity settings.
- Launch Template integration.

## 5. Amazon RDS MySQL

![RDS Database](06-rds-database.png)

**What this demonstrates:**
- Amazon RDS MySQL database configuration.
- Database layer used by the backend application.

## 6. Application Load Balancer – Target Group

![Target Group Health](07-target-group-health.png)

**What this demonstrates:**
- Backend EC2 target registration.
- Target health-check results.
- Healthy and unhealthy target status at the time of capture.

Unhealthy targets are included as troubleshooting evidence and are not represented as successful validation.

## 7. Backend and Database Connectivity Test

**Test result:** Successful

The backend returned:

```json
{
  "success": true,
  "message": "NEXORA backend and AWS RDS are connected!"
}
```

**What this demonstrates:**
- Node.js backend is responding.
- Backend successfully communicates with Amazon RDS MySQL.

![Backend and RDS Test](08-backend-rds-connectivity.png)

## 8. Nginx Reverse Proxy Health Check

**Command:**

```bash
curl -i http://localhost/health
```

**Observed response:**

```http
HTTP/1.1 200 OK
Server: nginx/1.30.8
Content-Type: application/json; charset=utf-8
```

**What this demonstrates:**
- Nginx receives the health-check request.
- Reverse proxy forwards the request to the backend.
- Backend returns HTTP 200 OK.

![Nginx Health Check](09-nginx-reverse-proxy-health.png)

## 9. Validation Summary

| Component | Validation Evidence |
|---|---|
| Frontend | Website screenshot |
| CloudFront | Origins and behaviors |
| Backend | Successful JSON response |
| RDS | Backend database connectivity |
| Nginx | HTTP 200 health response |
| Auto Scaling | Group configuration |
| Load Balancer | Target health screenshot |

**Important:** Backend and RDS connectivity tests above were performed on the original EC2 instance. Newly launched Auto Scaling instances require separate validation.

## Conclusion

These screenshots and test outputs provide implementation evidence for the NEXORA E-Commerce AWS architecture, including frontend delivery, backend processing, database connectivity, reverse proxy configuration, and infrastructure setup.
