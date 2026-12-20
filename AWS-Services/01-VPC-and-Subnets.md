# Amazon VPC and Subnet Configuration

## 1. VPC Overview

Amazon Virtual Private Cloud (VPC) provides an isolated network environment for the NEXORA E-Commerce application.

| Configuration | Value |
|---|---|
| VPC Name | IT |
| VPC ID | vpc-019d804912839b863 |
| IPv4 CIDR | 172.31.0.0/16 |
| AWS Region | Asia Pacific (Mumbai) – ap-south-1 |

## 2. Subnet Architecture

The VPC uses public and private subnets across Availability Zones.

### Public Subnets

Public subnets are designed for internet-facing infrastructure such as the Application Load Balancer and NAT Gateway.

### Private Subnets

Private subnets host backend EC2 instances and database resources to reduce direct internet exposure.

## 3. Availability Zones

The infrastructure uses multiple Availability Zones:

- ap-south-1a
- ap-south-1b

## 4. Internet Connectivity

- Internet Gateway provides internet connectivity to public subnets.
- NAT Gateway provides outbound internet access for resources in private subnets.
- Route tables control traffic between subnets and network gateways.

## 5. Network Security

Security Groups control communication between application components.

- ALB receives application traffic.
- EC2 accepts backend traffic from the ALB Security Group.
- RDS accepts database connections from the EC2 Security Group.

## 6. Architecture Objective

The VPC design separates public-facing resources from private application and database resources, improving network isolation and security.
