# 10 – NEXORA Project Summary and Design Decisions

## Project Overview

NEXORA is an AWS-based E-Commerce application designed using a multi-tier cloud architecture.

The project demonstrates how AWS services can work together to deliver frontend content, process backend API requests, store application data, and manage compute capacity.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Network isolation |
| Subnets | Organize network resources |
| Internet Gateway | Internet connectivity for public resources |
| NAT Gateway | Outbound internet access for private resources |
| Security Groups | Control network traffic |
| Amazon EC2 | Run backend application |
| Amazon Machine Image (AMI) | Reusable EC2 configuration |
| Launch Template | Define EC2 launch settings |
| Auto Scaling Group | Manage EC2 capacity |
| Application Load Balancer | Distribute incoming traffic |
| Amazon RDS MySQL | Store application data |
| Amazon S3 | Store frontend files |
| Amazon CloudFront | Deliver frontend and route API requests |
| AWS Systems Manager | Manage EC2 instances |

## Key Architecture Decisions

### 1. Private S3 Bucket with CloudFront OAC
The frontend files are stored in a private S3 bucket. CloudFront uses Origin Access Control to access the bucket without making it publicly accessible.

### 2. CloudFront Path-Based Routing
CloudFront uses different behaviors:
- Default behavior (`*`) routes frontend requests to S3.
- `/api/*` routes API requests to the Application Load Balancer.

### 3. ALB with EC2
The Application Load Balancer distributes API traffic across registered EC2 instances, supporting availability and horizontal scaling.

### 4. Nginx Reverse Proxy
Nginx listens on port 80 and forwards application requests to the Node.js backend running on port 3000.

### 5. Amazon RDS MySQL
A managed relational database is used to store application data separately from the compute layer.

### 6. Auto Scaling
The Auto Scaling Group uses a Launch Template and custom AMI to launch EC2 instances based on configured capacity requirements.

## Key Learning Outcomes

- Designing a multi-tier AWS architecture.
- Configuring VPC networking and routing.
- Understanding public and private subnet connectivity.
- Deploying backend applications on EC2.
- Configuring Nginx as a reverse proxy.
- Integrating ALB with EC2 Target Groups.
- Understanding EC2 Auto Scaling.
- Connecting Node.js applications to RDS MySQL.
- Hosting static content using private S3 and CloudFront OAC.
- Using Systems Manager Session Manager.

## Project Status

Core AWS architecture components have been configured. Auto Scaling instance health and automatic backend startup on newly launched instances still require validation.

## Conclusion

NEXORA demonstrates practical AWS cloud architecture concepts by integrating networking, compute, load balancing, database, storage, content delivery, and management services into one E-Commerce solution.
