# 14 – Common AWS Issues and Troubleshooting

## 1. Overview

This document describes common issues that may occur in the NEXORA E-Commerce AWS architecture and the steps used to investigate them.

## 2. EC2 Session Manager Connection Issues

**Possible causes:**
- Missing IAM instance profile.
- SSM Agent is not running.
- Instance cannot reach Systems Manager endpoints.
- Incorrect subnet routing.

**Troubleshooting:**
1. Verify the EC2 IAM role.
2. Check SSM Agent status.
3. Verify outbound HTTPS connectivity on port 443.
4. Check NAT Gateway routes or VPC endpoints.
5. Review Systems Manager managed-node status.

## 3. ALB Target Health Issues

**Possible causes:**
- Application is not running.
- Incorrect health check path.
- Security Group rules are incorrect.
- Backend service is not listening on the expected port.

**Troubleshooting:**
1. Check EC2 instance status.
2. Verify Nginx service status.
3. Verify Node.js backend process.
4. Test the `/health` endpoint locally.
5. Check Target Group health check settings.
6. Review Security Group rules.

## 4. HTTP 502 Bad Gateway

**Possible causes:**
- Nginx cannot connect to the Node.js backend.
- Backend process has stopped.
- Incorrect reverse proxy configuration.

**Troubleshooting:**
1. Check whether Node.js is listening on port 3000.
2. Verify Nginx configuration.
3. Review Nginx error logs.
4. Check backend application logs.
5. Restart services only after identifying the issue.

## 5. RDS Connection Issues

**Possible causes:**
- Incorrect database credentials.
- Incorrect database endpoint or port.
- RDS Security Group does not allow backend access.
- Database is unavailable.

**Troubleshooting:**
1. Verify RDS status.
2. Check database connection settings.
3. Confirm inbound MySQL port 3306 access from the EC2 Security Group.
4. Test connectivity from the backend instance.
5. Review application database error logs.

## 6. CloudFront Access Issues

**Possible causes:**
- Incorrect S3 bucket policy.
- OAC configuration issue.
- Incorrect CloudFront origin.
- Incorrect cache behavior or path pattern.

**Troubleshooting:**
1. Verify CloudFront distribution status.
2. Check the S3 origin configuration.
3. Verify OAC association.
4. Review S3 bucket policy.
5. Check cache behavior path patterns.
6. Invalidate cached content when necessary.

## 7. Auto Scaling Instance Issues

**Possible causes:**
- Incorrect Launch Template configuration.
- Missing IAM instance profile.
- Incorrect subnet routing.
- Backend application does not start automatically.
- Target Group health checks fail.

**Troubleshooting:**
1. Review Auto Scaling activity history.
2. Verify Launch Template settings.
3. Check IAM instance profile.
4. Verify User Data and application startup configuration.
5. Check SSM connectivity.
6. Verify ALB Target Group health.

## 8. Important Lesson

When troubleshooting AWS infrastructure, identify the failing layer first:

- Network layer
- Security layer
- Compute layer
- Application layer
- Database layer
- Content delivery layer

Avoid changing multiple configurations at once. Investigate logs, metrics, service status, and connectivity before applying a fix.

## Conclusion

Systematic troubleshooting helps identify the root cause of AWS infrastructure issues and improves the reliability of the NEXORA architecture.
