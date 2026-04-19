# 🚀 AWS Highly Available Web Application (EC2 + ALB + Auto Scaling)

## 📌 Overview

This project demonstrates deploying a highly available and scalable web application on AWS using a custom VPC, private EC2 instances, Application Load Balancer, and Auto Scaling Group.

The application is hosted on Nginx servers inside private subnets and is accessible through a public-facing Load Balancer.

---

## 🧩 Architecture Components

* **VPC**: Custom VPC (10.0.0.0/16)
* **Subnets**:

  * Public Subnet (Bastion Host)
  * Private Subnets (2 EC2 instances)
* **Bastion Host**:

  * Used to securely access private EC2 instances
* **EC2 Instances**:

  * 2 instances running Nginx inside private subnets
* **Application Load Balancer (ALB)**:

  * Internet-facing
  * Routes traffic to private instances
* **Target Group**:

  * Registered EC2 instances
  * Health checks enabled
* **Auto Scaling Group (ASG)**:

  * Desired capacity: 2
  * Min: 1 | Max: 5
* **CloudWatch**:

  * Monitoring CPU utilization

---

## 🌐 Application

* Static website (EcoLume template)
* Hosted using Nginx
* Deployed on both private EC2 instances
* Accessed via Load Balancer DNS

---

## 🔐 Security

* Private EC2 instances have **no public IP**
* Access only via **Bastion Host**
* Load Balancer communicates with EC2 instances
* Security groups restrict traffic appropriately

---

## 📊 Monitoring

* CloudWatch Dashboard created
* CPU utilization tracked for EC2 instances

---

## 🛠️ Deployment Steps

1. Created VPC and configured CIDR block
2. Created public and private subnets
3. Attached Internet Gateway
4. Configured route tables
5. Launched Bastion Host in public subnet
6. Launched EC2 instances in private subnets
7. Installed Nginx and deployed website
8. Created Target Group and registered instances
9. Configured Application Load Balancer
10. Created Auto Scaling Group using Launch Template
11. Set up CloudWatch dashboard

---

## 🎯 Outcome

* Highly available web application deployed across multiple Availability Zones
* Load-balanced traffic distribution
* Auto scaling enabled for high availability
* Secure architecture using private subnets and bastion host

