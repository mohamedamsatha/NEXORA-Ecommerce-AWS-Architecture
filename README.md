# NEXORA E-Commerce – AWS Cloud Infrastructure

## Project Overview

NEXORA is an e-commerce application deployed using Amazon Web Services (AWS). This project demonstrates the design and configuration of a cloud-based three-tier architecture.

The infrastructure is designed to separate frontend delivery, application processing, and database storage.

## AWS Services Used

- Amazon VPC
- Public and Private Subnets
- Internet Gateway
- NAT Gateway
- Security Groups
- Amazon EC2
- EC2 Launch Template
- EC2 Auto Scaling Group
- Application Load Balancer
- Elastic Load Balancing Target Group
- Amazon RDS for MySQL
- Amazon S3
- Amazon CloudFront
- CloudFront Origin Access Control
- AWS Systems Manager Session Manager

## Architecture

1. Users access the application through Amazon CloudFront.
2. CloudFront delivers frontend static content from a private Amazon S3 bucket.
3. API requests are forwarded to an Application Load Balancer.
4. The load balancer distributes requests to EC2 backend instances.
5. EC2 instances run Nginx and the Node.js application.
6. The backend communicates with Amazon RDS MySQL.
7. EC2 Auto Scaling is configured to manage application instance capacity.

## Network Architecture

- Custom Amazon VPC
- Public and private subnets
- Internet Gateway for public connectivity
- NAT Gateway for private instance outbound connectivity
- Security Groups for controlled network access

## Security

- Private S3 bucket with CloudFront Origin Access Control.
- Database access restricted through Security Groups.
- Backend instances placed in private subnets.
- AWS Systems Manager Session Manager for secure instance administration.

## Infrastructure Documentation

Detailed AWS service configurations, architecture diagrams, deployment steps, and screenshots are provided in the respective folders.

## Project Status

Infrastructure deployment and Auto Scaling health-check validation are ongoing.

## Author

Mohammed Amsath A

B.Tech – Information Technology
