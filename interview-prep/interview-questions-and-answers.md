# Interview Questions and Answers

## Why did you use an Application Load Balancer?
An ALB distributes HTTP traffic across application instances and integrates with Target Groups and Auto Scaling.

## What is a Target Group?
A Target Group is a collection of registered targets, such as EC2 instances, that receive traffic from a load balancer. It also performs health checks.

## Why use RDS instead of MySQL on EC2?
RDS is managed by AWS, provides easier backups, monitoring and availability options, and separates the database from application instances.

## What happens if the EC2 instance fails?
Auto Scaling detects that capacity is below the desired value and launches a replacement instance using the Launch Template.

## Why create an AMI?
The AMI captures the configured application server so replacement instances can launch with the application already installed.

## How would you improve this for production?
Use HTTPS, private subnets for EC2, CloudWatch alarms, CI/CD, infrastructure as code, WAF and centralized logging.
