# AWS Security Groups – NEXORA E-Commerce

## 1. Overview

Security Groups act as virtual firewalls that control inbound and outbound traffic for AWS resources.

NEXORA uses Security Groups to restrict communication between the frontend entry point, application servers, and database.

## 2. Application Load Balancer Security Group

The ALB Security Group controls incoming application traffic.

| Direction | Port | Source |
|---|---:|---|
| Inbound | 80 | Internet (0.0.0.0/0) |
| Inbound | 443 | Internet (0.0.0.0/0), if HTTPS is configured |

## 3. EC2 Security Group

The EC2 Security Group protects backend application instances.

| Direction | Port | Source |
|---|---:|---|
| Inbound | 80 | ALB Security Group |
| Outbound | Required application traffic | As configured |

Nginx receives traffic on port 80 and forwards requests to the Node.js application on port 3000.

Port 3000 should not be exposed publicly.

## 4. RDS Security Group

The RDS Security Group restricts database access.

| Direction | Port | Source |
|---|---:|---|
| Inbound | 3306 | EC2 Security Group |

Only authorized application instances should connect to the MySQL database.

## 5. Security Benefits

- Restricts unauthorized network access.
- Controls communication between application tiers.
- Avoids exposing the database directly to the internet.
- Uses Security Group references instead of broad IP-based access wherever possible.

## 6. Conclusion

Security Groups provide network-level protection for the NEXORA E-Commerce infrastructure through controlled communication between AWS resources.
