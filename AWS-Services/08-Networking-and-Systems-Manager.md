# 08 – Networking and Systems Manager

## 1. Internet Gateway (IGW)

### Overview
An Internet Gateway enables communication between resources in a VPC and the public internet.

### Purpose
- Provides internet connectivity to resources in public subnets.
- Allows internet-facing services such as the Application Load Balancer to receive external traffic.
- Works with route tables to direct internet-bound traffic.

## 2. NAT Gateway

### Overview
A NAT Gateway allows instances in private subnets to initiate outbound internet connections without accepting unsolicited inbound connections from the internet.

### Purpose
- Allows private EC2 instances to download software updates.
- Supports package installation and external service access.
- Helps private instances communicate with AWS service endpoints over the internet.

### Traffic Flow
1. Private EC2 sends an outbound request.
2. Private subnet route table forwards the request to the NAT Gateway.
3. NAT Gateway forwards it through the Internet Gateway.
4. The response returns through the NAT Gateway to the private instance.

## 3. AWS Systems Manager (SSM)

### Overview
AWS Systems Manager provides a way to manage EC2 instances without requiring SSH key pairs or opening inbound SSH access.

### Session Manager
- Provides browser-based or CLI-based terminal access.
- Uses the SSM Agent on EC2.
- Requires appropriate IAM permissions.
- Requires network connectivity to Systems Manager endpoints.

### Benefits
- No need to distribute SSH key pairs.
- Avoids opening inbound port 22 for Session Manager access.
- Supports centralized instance management.

## 4. Security Best Practices

- Keep application instances in private subnets where appropriate.
- Restrict inbound traffic using Security Groups.
- Attach least-privilege IAM roles to EC2 instances.
- Use Systems Manager Session Manager for administrative access.
- Monitor NAT Gateway usage to control networking costs.

## Project Status

Internet Gateway, NAT Gateway and Systems Manager are part of the NEXORA infrastructure setup. Connectivity and instance management should be validated during deployment testing.
