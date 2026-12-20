# 09 – NEXORA Application Request Flow

## Overview

This document explains how a customer request travels through the NEXORA E-Commerce AWS architecture, from the frontend to the database and back.

## Architecture Components

1. Amazon S3 – Stores static frontend files.
2. Amazon CloudFront – Delivers frontend content and routes API requests.
3. Application Load Balancer – Distributes API traffic across EC2 instances.
4. Amazon EC2 – Runs the Node.js backend application.
5. Nginx – Acts as a reverse proxy to the Node.js application.
6. Amazon RDS MySQL – Stores application data.
7. Auto Scaling Group – Manages EC2 instance capacity.

## Frontend Request Flow

1. Customer opens the NEXORA application URL.
2. CloudFront receives the request.
3. CloudFront forwards the request to the private S3 origin using OAC.
4. S3 provides the frontend files.
5. CloudFront delivers the content to the customer.

## Backend API Request Flow

1. Customer performs an action, such as viewing products.
2. Frontend sends an API request to `/api/products`.
3. CloudFront matches the `/api/*` behavior.
4. CloudFront forwards the request to the Application Load Balancer.
5. ALB selects a registered EC2 target.
6. Nginx receives the request on port 80.
7. Nginx forwards it to the Node.js backend on port 3000.
8. Node.js communicates with Amazon RDS MySQL.
9. RDS returns the requested data.
10. Backend response travels back through ALB and CloudFront to the customer.

## Auto Scaling Flow

- Auto Scaling Group manages the desired number of EC2 instances.
- Launch Template defines the instance launch configuration.
- Custom AMI provides the configured application environment.
- ALB Target Group registers instances for traffic distribution.
- Target health checks help identify unhealthy instances.

## Security Flow

- S3 bucket remains private.
- CloudFront uses Origin Access Control to access S3.
- ALB distributes incoming API requests.
- EC2 Security Group controls backend access.
- RDS Security Group restricts database access.
- Systems Manager Session Manager supports administrative access.

## Project Validation Status

The architecture components have been configured as part of the project. Full end-to-end validation, including Auto Scaling instance health and backend startup on newly launched instances, remains pending.

## Conclusion

NEXORA demonstrates a multi-tier AWS architecture using managed networking, content delivery, compute, database, and scaling services. The design separates frontend delivery, backend processing, and database storage.
