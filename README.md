# AWS Student Records Application

![AWS](https://img.shields.io/badge/AWS-Cloud-orange) ![EC2](https://img.shields.io/badge/Amazon-EC2-blue) ![RDS](https://img.shields.io/badge/Amazon-RDS-blue) ![ALB](https://img.shields.io/badge/Load%20Balancer-ALB-green) ![Auto Scaling](https://img.shields.io/badge/Auto%20Scaling-Enabled-success) ![MySQL](https://img.shields.io/badge/Database-MySQL-informational)

A highly available Student Records Management System deployed on Amazon Web Services using EC2, Amazon RDS MySQL, Application Load Balancer, Target Group, Launch Template and Auto Scaling Group.

## Architecture

![Architecture Diagram](architecture/architecture-diagram.png)

## AWS Services Used

- Amazon VPC
- Public Subnets and Internet Gateway
- Amazon EC2
- Amazon RDS MySQL
- Security Groups
- Application Load Balancer
- Target Group
- AMI and Launch Template
- Auto Scaling Group

## Features

- Student records web application
- Persistent MySQL database using Amazon RDS
- Load-balanced access through ALB DNS
- Automatic EC2 replacement using Auto Scaling
- Failure test completed by terminating an EC2 instance

## Validation

The application remained available after the Auto Scaling-managed EC2 instance was terminated. AWS launched a new healthy replacement instance and the ALB continued routing traffic.

## Screenshots

Screenshots are available in the `screenshots/` folder and include:

1. Application running through ALB
2. EC2 instance termination test
3. Auto Scaling Group health
4. Application Load Balancer active
5. Target Group routing
6. Amazon RDS available

## Deployment Summary

1. Created a custom VPC and public subnets.
2. Launched an EC2 instance and deployed the Node.js application.
3. Created an RDS MySQL database and connected the application to it.
4. Created a Target Group and Application Load Balancer.
5. Created an AMI and Launch Template.
6. Created an Auto Scaling Group.
7. Terminated the managed EC2 instance and confirmed automatic replacement.

## Future Improvements

- Enable HTTPS using AWS Certificate Manager.
- Add Route 53 custom domain.
- Add CloudWatch alarms and SNS notifications.
- Move application instances to private subnets behind the ALB.
- Automate deployment using Terraform or CloudFormation.
- Add CI/CD using GitHub Actions or AWS CodePipeline.

## Resume Summary

Designed and deployed a highly available Student Records application on AWS using EC2, RDS MySQL, Application Load Balancer and Auto Scaling. Configured VPC networking, security groups, target groups, launch templates and failure testing to validate automatic EC2 replacement and application availability.
