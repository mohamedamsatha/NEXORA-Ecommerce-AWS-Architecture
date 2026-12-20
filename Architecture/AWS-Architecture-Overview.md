# NEXORA – AWS Architecture Overview

## Project Architecture

NEXORA is deployed using a three-tier cloud architecture on AWS.

### 1. Frontend Layer
- Amazon S3 stores static frontend files.
- Amazon CloudFront delivers frontend content.
- Origin Access Control protects private S3 origin access.

### 2. Application Layer
- Application Load Balancer distributes incoming API requests.
- Amazon EC2 hosts the backend application.
- Nginx acts as a reverse proxy.
- EC2 Auto Scaling manages application instance capacity.

### 3. Database Layer
- Amazon RDS for MySQL stores application data.
- Database access is restricted using Security Groups.

### 4. Network Layer
- Amazon VPC provides network isolation.
- Public and private subnets separate resources.
- Internet Gateway provides public connectivity.
- NAT Gateway enables outbound connectivity for private instances.

### Request Flow

User → CloudFront → S3 (Frontend)

User → CloudFront → Application Load Balancer → EC2 → Nginx → Node.js → RDS MySQL

## Security Design

- Private S3 bucket with CloudFront OAC.
- Security Group-based traffic restrictions.
- Private database connectivity.
- Systems Manager Session Manager for instance administration.

## Validation

Document actual health-check and deployment status in the project validation section.

## Architecture Diagram

![NEXORA AWS Architecture](NEXORA-AWS-Architecture.png)
