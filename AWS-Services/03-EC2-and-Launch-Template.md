# Amazon EC2 and Launch Template – NEXORA

## 1. Overview

Amazon EC2 provides virtual servers to run the backend application of the NEXORA E-Commerce platform.

## 2. EC2 Configuration

The backend application is hosted on Amazon EC2 instances inside the VPC.

The EC2 environment includes:

- Amazon Linux
- Node.js runtime
- Nginx web server
- NEXORA backend application
- AWS Systems Manager Agent

## 3. Nginx Reverse Proxy

Nginx listens on port 80 and forwards incoming requests to the Node.js backend running on port 3000.

### Request Flow

Application Load Balancer → EC2 Port 80 → Nginx → Node.js Port 3000

## 4. Launch Template

An EC2 Launch Template stores the configuration required to launch new EC2 instances.

The NEXORA Launch Template uses:

- Custom Amazon Machine Image (AMI)
- Selected EC2 instance type
- Existing VPC Security Group
- IAM Instance Profile for Systems Manager access

## 5. Amazon Machine Image (AMI)

A custom AMI is created from the configured EC2 instance.

This allows Auto Scaling to launch new instances using the prepared machine image instead of manually installing the application environment each time.

## 6. Systems Manager

AWS Systems Manager Session Manager is used for secure instance administration without requiring SSH key-based access.

## 7. Benefits

- Repeatable EC2 deployment.
- Consistent application environment.
- Easier instance replacement.
- Integration with EC2 Auto Scaling.

## 8. Conclusion

EC2 and Launch Templates provide the compute foundation for the NEXORA backend infrastructure.
