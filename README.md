# NEXORA – AWS E-Commerce Architecture

An AWS-based E-Commerce infrastructure project demonstrating a multi-tier cloud architecture using networking, compute, storage, database, load balancing, and content delivery services.

## Project Overview

NEXORA demonstrates how AWS services can be integrated to host a static frontend, process backend API requests, store application data, and manage compute capacity.

## Architecture Diagram

![NEXORA AWS Architecture](Architecture/NEXORA-AWS-Architecture.png)

## AWS Services Used

| Category | AWS Services |
|---|---|
| Networking | VPC, Subnets, Route Tables, Internet Gateway, NAT Gateway |
| Compute | EC2, AMI, Launch Template |
| Load Balancing | Application Load Balancer, Target Groups |
| Scaling | Auto Scaling Group |
| Storage | Amazon S3 |
| Content Delivery | Amazon CloudFront, OAC |
| Database | Amazon RDS MySQL |
| Management | AWS Systems Manager |
| Monitoring | CloudWatch, CloudTrail |
| Cost Management | AWS Budgets |

## Application Request Flow

1. Customer accesses the frontend through CloudFront.
2. CloudFront retrieves static files from private S3 using OAC.
3. API requests matching `/api/*` are forwarded to the Application Load Balancer.
4. ALB routes requests to EC2 backend instances.
5. Nginx forwards requests to the Node.js application.
6. Node.js communicates with Amazon RDS MySQL.
7. The response is returned to the customer.

## Repository Structure

```text
NEXORA-Ecommerce-AWS-Architecture/
│
├── Architecture/
│   ├── AWS-Architecture-Overview.md
│   ├── NEXORA-AWS-Architecture.png
│   ├── 09-Application-Request-Flow.md
│   └── 10-Project-Summary-and-Design-Decisions.md
│
├── AWS-Services/
│   ├── 01-VPC-and-Subnets.md
│   ├── 02-Security-Groups.md
│   ├── 03-EC2-and-Launch-Template.md
│   ├── 04-ALB-and-Target-Group.md
│   ├── 05-EC2-Auto-Scaling.md
│   ├── 06-RDS-MySQL.md
│   ├── 07-S3-and-CloudFront.md
│   ├── 08-Networking-and-Systems-Manager.md
│   ├── 12-Security-Architecture-and-Best-Practices.md
│   └── 13-Monitoring-Logging-and-Cost-Optimization.md
│
├── Deployment/
│   └── 11-Deployment-and-Validation-Guide.md
│
└── Troubleshooting/
    └── 14-Common-AWS-Issues.md
```

## Key Learning Outcomes

- AWS multi-tier architecture design.
- VPC networking and subnet configuration.
- EC2 deployment and reverse proxy configuration.
- Application Load Balancer and Auto Scaling.
- RDS MySQL integration.
- Private S3 bucket with CloudFront OAC.
- Systems Manager Session Manager.
- AWS security, monitoring, and cost optimization.

## Project Status

**Status: In Progress**

Core infrastructure components have been configured. Full end-to-end validation, especially Auto Scaling instance health and automatic backend startup, is still pending.

## Security Notice

No passwords, private keys, database credentials, or sensitive AWS account information should be committed to this public repository.

## Author

**Mohammed Amsath A**  
B.Tech – Information Technology  
GitHub: [mohamedamsatha](https://github.com/mohamedamsatha)
