# 12 – Security Architecture and Best Practices

## 1. Overview

Security is an important part of the NEXORA E-Commerce AWS architecture. Different AWS security features are used to control access to network resources, application components, and database services.

## 2. Amazon VPC Security

- Organize AWS resources using public and private subnets.
- Use route tables to control network traffic.
- Use Internet Gateway for public internet connectivity.
- Use NAT Gateway for outbound connectivity from private subnets.

## 3. Security Groups

Security Groups act as virtual firewalls for AWS resources.

Recommended traffic flow:

| Resource | Port | Allowed Source |
|---|---:|---|
| Application Load Balancer | 80 | Internet, if publicly accessible |
| EC2 Backend | 80 | ALB Security Group |
| Node.js Application | 3000 | Local Nginx proxy |
| RDS MySQL | 3306 | EC2 Security Group |
| Session Manager | Outbound HTTPS 443 | Required AWS endpoints |

## 4. Amazon S3 and CloudFront Security

- Keep S3 Block Public Access enabled.
- Use CloudFront Origin Access Control (OAC).
- Allow CloudFront to access the private S3 bucket.
- Use HTTPS for secure content delivery.

## 5. EC2 and IAM Security

- Attach an appropriate IAM role to EC2 instances.
- Follow the principle of least privilege.
- Use AWS Systems Manager Session Manager for administrative access.
- Avoid exposing SSH port 22 unnecessarily.
- Keep software and packages updated.

## 6. Database Security

- Restrict MySQL access to the backend security group.
- Avoid exposing database credentials in application source code.
- Use secure credential management.
- Configure backups and recovery options according to requirements.

## 7. Security Best Practices

1. Follow least-privilege IAM permissions.
2. Restrict inbound network traffic.
3. Keep sensitive resources private.
4. Never upload passwords or private keys to GitHub.
5. Monitor AWS resource activity.
6. Review Security Group rules regularly.
7. Use HTTPS wherever possible.

## 8. Project Security Status

Security controls have been configured as part of the NEXORA architecture. A complete security review, including IAM permissions, network access, and application configuration, should be performed before production use.

## Conclusion

NEXORA demonstrates layered cloud security using VPC networking, Security Groups, IAM roles, private S3 access, CloudFront OAC, and Systems Manager.
