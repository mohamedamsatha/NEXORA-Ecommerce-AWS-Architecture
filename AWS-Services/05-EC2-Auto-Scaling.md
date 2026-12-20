# EC2 Auto Scaling Group – NEXORA E-Commerce

## 1. Overview

Amazon EC2 Auto Scaling automatically manages the number of EC2 instances based on the configured capacity requirements.

It helps maintain application availability and provides the ability to scale the backend infrastructure.

## 2. Auto Scaling Configuration

The NEXORA Auto Scaling Group uses an EC2 Launch Template with a custom AMI.

| Configuration | Value |
|---|---|
| Launch Template | NEXORA custom Launch Template |
| AMI | Custom application AMI |
| Instance Type | Defined in Launch Template |
| Availability Zones | ap-south-1a and ap-south-1b |
| Desired Capacity | 1 (initial testing configuration) |
| Minimum Capacity | 1 |
| Maximum Capacity | 2 |
| Purchase Option | 100% On-Demand |

## 3. Integration with Load Balancer

The Auto Scaling Group is integrated with the Application Load Balancer Target Group.

Target Group: `alb-backend`

This integration allows newly launched instances to be registered automatically with the target group.

## 4. How Auto Scaling Works

1. Auto Scaling Group launches EC2 instances using the Launch Template.
2. Instances are registered with the ALB Target Group.
3. The Target Group performs health checks.
4. Auto Scaling manages the desired instance capacity based on its configuration.

## 5. Benefits

- Automatic EC2 instance provisioning.
- Improved application availability across Availability Zones.
- Consistent instance configuration using AMIs.
- Integration with Application Load Balancer.
- Flexible capacity management.

## 6. Validation Status

Auto Scaling infrastructure has been configured.

Target health and application startup validation are pending. The instances must pass the ALB health checks before the deployment can be considered fully validated.

## 7. Conclusion

EC2 Auto Scaling provides a scalable compute foundation for the NEXORA E-Commerce backend.
