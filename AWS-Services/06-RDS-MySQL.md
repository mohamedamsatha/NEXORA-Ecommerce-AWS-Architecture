# 06 – Amazon RDS MySQL

## Overview
Amazon Relational Database Service (RDS) is used to manage the MySQL database for the NEXORA E-Commerce application.

AWS manages database infrastructure tasks, allowing the application to focus on handling customer and product data.

## Database Architecture

- **Service:** Amazon RDS
- **Database Engine:** MySQL
- **Database Name:** `nexora`
- **Purpose:** Store application data such as products and orders.
- **Connectivity:** Backend application connects to RDS using database connection settings.

## Security Configuration

- Database access is controlled through a VPC Security Group.
- MySQL traffic uses port `3306`.
- Access should be allowed only from the backend EC2 Security Group.
- Database credentials are stored separately and must not be committed to GitHub.

## Application Request Flow

1. Customer sends a request through the frontend.
2. CloudFront forwards API requests to the Application Load Balancer.
3. ALB routes the request to an EC2 backend instance.
4. Node.js application communicates with RDS MySQL.
5. Database returns the requested information to the backend.

## Security Best Practices

- Do not expose database credentials in source code or public repositories.
- Restrict inbound database traffic to the application security group.
- Use secure credential management.
- Enable backups according to application recovery requirements.

## Project Status

RDS MySQL is configured for the NEXORA E-Commerce backend. Application connectivity and database operations should be validated as part of end-to-end testing.
