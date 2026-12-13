# AWS Enterprise Multi-Tier Cloud Infrastructure and Application Deployment

## Project Overview

This project demonstrates an AWS-based multi-tier cloud infrastructure designed to provide application availability, scalability, secure networking, database connectivity, and centralized monitoring.

The Unit Converter web application is deployed on Amazon EC2 using two application servers in private subnets. An Application Load Balancer distributes incoming traffic, while Auto Scaling manages the application instances.

## AWS Services Used

- **Amazon VPC:** Provides an isolated virtual network for AWS resources.
- **Amazon EC2:** Hosts the web application on two application servers.
- **Application Load Balancer (ALB):** Distributes incoming web traffic across healthy EC2 instances.
- **Auto Scaling Group:** Manages EC2 instances and maintains the configured capacity.
- **Amazon EBS:** Provides block storage for EC2 instances.
- **Amazon EFS:** Provides shared file storage across both application servers.
- **Amazon S3:** Stores project files with versioning and encryption enabled.
- **Amazon RDS (MySQL):** Provides managed relational database storage.
- **Internet Gateway:** Provides internet connectivity for public subnet resources.
- **NAT Gateway:** Allows private subnet resources to access the internet.
- **AWS Systems Manager:** Provides secure instance management through Session Manager.
- **Amazon CloudWatch:** Monitors EC2 performance through alarms.
- **AWS CloudTrail:** Records AWS account activities for auditing.

## Architecture Diagram

![AWS Enterprise Multi-Tier Cloud Architecture](Enterprise%20AWS%20Multi-Tier%20Architecture.png)

## Application

The application is deployed on Amazon EC2 using Amazon Linux and a web server.

Application: Unit Converter web application.

Application source code: "index.html"

## Infrastructure Implementation

- Created an Amazon VPC with CIDR block 10.0.0.0/16.
- Created four public and private subnets across two Availability Zones.
- Configured Internet Gateway, NAT Gateway, and route tables.
- Created security groups for application and database communication.
- Deployed two EC2 application servers in private subnets.
- Configured an Application Load Balancer and target group.
- Created a Launch Template and Auto Scaling Group.
- Attached and configured an EBS volume.
- Created an EFS file system and mounted it on both application servers.
- Created an S3 bucket with versioning and encryption.
- Deployed an RDS MySQL database and tested database connectivity.
- Configured CloudWatch alarms for EC2 monitoring.
- Enabled CloudTrail for AWS activity tracking.
- Used Systems Manager Session Manager for secure instance access.

## Application Deployment and Testing

- Deployed the Unit Converter web application on EC2.
- Accessed the application through the Application Load Balancer DNS.
- Verified that both application servers were healthy in the target group.
- Verified Auto Scaling Group instance health.
- Tested the RDS MySQL database connection.
- Verified shared-file access through EFS.
- Tested EBS storage functionality.
- Uploaded a test file to the S3 bucket.
- Checked CloudWatch alarms and CloudTrail event history.

## Monitoring and Security

CloudWatch alarms monitor EC2 CPU utilization. CloudTrail records AWS account activities.

Private application servers and the RDS database are not directly exposed to the public internet. Security groups control communication between project resources.

## Troubleshooting and Testing

The project includes application availability testing, load balancer health checks, database connectivity testing, shared-storage verification, and monitoring validation.

Detailed evidence, screenshots, and troubleshooting information are included in the project documentation.

## Project Documentation

See "Project-1-Documentation.pdf" for implementation steps, screenshots, architecture, testing, troubleshooting, and results.

## Project Outcome

Successfully implemented a practical AWS multi-tier cloud infrastructure demonstrating VPC networking, application deployment, load balancing, Auto Scaling, database integration, storage services, monitoring, and cloud auditing.

## Author

Hitesh Hari Kolte
