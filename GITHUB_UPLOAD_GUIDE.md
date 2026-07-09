# GitHub Upload Guide

## Option A: Upload using GitHub website

1. Go to GitHub and create a new repository named `student-records-aws`.
2. Keep it public if you want to use it as a portfolio project.
3. Click **Add file** -> **Upload files**.
4. Drag and drop all folders from this project package.
5. Commit the files.

## Option B: Upload using terminal

```bash
git init
git add .
git commit -m "Initial AWS Student Records project"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/student-records-aws.git
git push -u origin main
```

## Suggested repository description

Highly available Student Records web application deployed on AWS using EC2, RDS MySQL, Application Load Balancer and Auto Scaling Group.

## Suggested topics

`aws`, `ec2`, `rds`, `mysql`, `load-balancer`, `auto-scaling`, `cloud-computing`, `student-project`, `high-availability`
