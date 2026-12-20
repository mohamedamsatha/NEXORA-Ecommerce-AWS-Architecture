# 07 – Amazon S3 and CloudFront

## Overview

Amazon S3 stores the static frontend files of the NEXORA E-Commerce application. Amazon CloudFront delivers these files to users through a content delivery network (CDN).

## Amazon S3 Configuration

- **Service:** Amazon S3
- **Purpose:** Store frontend files such as HTML, CSS, and JavaScript.
- **Access:** S3 bucket is kept private.
- **Security:** CloudFront accesses S3 through Origin Access Control (OAC).

## Amazon CloudFront Configuration

- **Service:** Amazon CloudFront
- **Purpose:** Deliver frontend content and route API requests.
- **S3 Origin:** Used for static frontend content.
- **ALB Origin:** Used for backend API requests.

## CloudFront Behaviors

| Path Pattern | Origin | Purpose |
|---|---|---|
| Default (`*`) | S3 | Serve frontend files |
| `/api/*` | Application Load Balancer | Forward API requests |

## Request Flow

### Frontend Request
1. User opens the application URL.
2. CloudFront receives the request.
3. CloudFront retrieves static files from the private S3 bucket using OAC.
4. Frontend content is delivered to the user.

### Backend API Request
1. Frontend sends an API request.
2. CloudFront matches the `/api/*` behavior.
3. Request is forwarded to the Application Load Balancer.
4. ALB routes the request to an EC2 backend instance.

## Security Best Practices

- Keep S3 Block Public Access enabled.
- Use Origin Access Control (OAC).
- Avoid exposing the S3 bucket publicly.
- Use HTTPS for secure communication.

## Project Status

S3 and CloudFront are configured for frontend delivery and API routing. End-to-end behavior should be validated as part of final application testing.
