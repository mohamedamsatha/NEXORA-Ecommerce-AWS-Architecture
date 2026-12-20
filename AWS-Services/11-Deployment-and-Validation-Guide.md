# 11 – NEXORA Deployment and Validation Guide

## 1. Deployment Overview

NEXORA uses AWS services to deploy and deliver the frontend and backend application.

The deployment consists of:
- Frontend hosting using Amazon S3.
- Content delivery using Amazon CloudFront.
- Backend hosting using Amazon EC2.
- Traffic distribution using Application Load Balancer.
- Database storage using Amazon RDS MySQL.

## 2. Infrastructure Deployment

### Step 1 – Networking
- Create or configure a VPC.
- Configure public and private subnets.
- Attach an Internet Gateway.
- Configure route tables.
- Configure NAT Gateway for private subnet outbound connectivity.

### Step 2 – Database
- Create an Amazon RDS MySQL database.
- Configure database security rules.
- Allow database access from the backend EC2 Security Group.

### Step 3 – Backend Compute
- Launch an EC2 instance.
- Install Node.js and Nginx.
- Configure the Node.js backend application.
- Configure Nginx as a reverse proxy.
- Create a custom AMI after preparing the instance.

### Step 4 – Load Balancing and Auto Scaling
- Create an EC2 Launch Template.
- Configure an Auto Scaling Group.
- Attach the ALB Target Group.
- Configure health checks.

### Step 5 – Frontend Delivery
- Upload frontend files to Amazon S3.
- Keep the bucket private.
- Configure CloudFront with Origin Access Control.
- Configure `/api/*` behavior to forward requests to ALB.

## 3. Deployment Validation Checklist

### Networking
- [ ] Verify VPC and subnet configuration.
- [ ] Verify route table associations.
- [ ] Verify Internet Gateway connectivity.
- [ ] Verify NAT Gateway connectivity.

### Backend
- [ ] Verify EC2 instance status.
- [ ] Verify Node.js backend process.
- [ ] Verify Nginx service status.
- [ ] Verify `/health` endpoint.

### Load Balancer
- [ ] Verify ALB listener configuration.
- [ ] Verify Target Group registration.
- [ ] Verify target health checks.

### Database
- [ ] Verify backend-to-RDS connectivity.
- [ ] Verify database operations.
- [ ] Confirm credentials are securely managed.

### Frontend
- [ ] Verify S3 frontend files.
- [ ] Verify CloudFront distribution.
- [ ] Verify OAC access to S3.
- [ ] Test frontend URL.
- [ ] Test `/api/products` endpoint.

### Auto Scaling
- [ ] Verify Launch Template configuration.
- [ ] Verify Auto Scaling Group capacity.
- [ ] Verify new EC2 instance initialization.
- [ ] Verify new instances become healthy ALB targets.

## 4. Final Validation Status

The infrastructure has been configured as part of the NEXORA project. Complete validation is pending, particularly Auto Scaling instance health and automatic backend startup on newly launched instances.

## 5. Security Reminder

Never commit passwords, private keys, database credentials, or other secrets to a public GitHub repository.
