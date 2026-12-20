# 13 – Monitoring, Logging and Cost Optimization

## 1. Overview

Monitoring and cost optimization help maintain the reliability, performance, and financial efficiency of the NEXORA E-Commerce AWS infrastructure.

## 2. Amazon CloudWatch

Amazon CloudWatch helps monitor AWS resources and collect metrics.

### Monitoring Areas
- EC2 instance CPU utilization.
- Application Load Balancer request metrics.
- Target Group healthy and unhealthy host counts.
- RDS database metrics.
- Auto Scaling activity.

### CloudWatch Alarms
CloudWatch alarms can notify administrators when monitored metrics cross configured thresholds.

Examples:
- High EC2 CPU utilization.
- Unhealthy ALB targets.
- High database CPU utilization.

## 3. Logging

Application and infrastructure logs help identify errors and troubleshoot issues.

Recommended logging sources:

- EC2 system logs.
- Nginx access and error logs.
- Node.js application logs.
- Systems Manager session activity.
- CloudTrail management events.

## 4. AWS CloudTrail

AWS CloudTrail records AWS account activity and API events.

It helps administrators:
- Track management operations.
- Identify who performed an AWS action.
- Investigate infrastructure changes.
- Support security auditing.

## 5. Cost Optimization

### EC2
- Select instance types based on workload requirements.
- Avoid keeping unused instances running.
- Use Auto Scaling to manage compute capacity.

### NAT Gateway
- Monitor data processing and hourly charges.
- Avoid unnecessary internet traffic through NAT Gateway.
- Consider VPC endpoints where appropriate.

### Amazon RDS
- Select suitable database instance capacity.
- Stop or remove unused development resources when appropriate.
- Review backup storage and retention requirements.

### S3 and CloudFront
- Review S3 storage usage.
- Configure appropriate lifecycle policies.
- Monitor CloudFront data transfer and request costs.

## 6. AWS Budgets

AWS Budgets helps monitor planned spending.

Recommended practice:
- Create a monthly budget.
- Configure actual cost alerts.
- Configure forecasted cost alerts.
- Review spending regularly.

## 7. Project Status

Monitoring, logging, and cost optimization are recommended operational practices for NEXORA. Configure and validate the required alarms, log collection, and budget notifications before production deployment.

## Conclusion

CloudWatch, CloudTrail, and AWS Budgets help improve visibility, operational management, security auditing, and cost awareness across the NEXORA architecture.
