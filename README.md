# Terraform EC2 + ALB Project

This project demonstrates how to deploy a **highly available web application** on AWS using **Terraform**.  

## Features

- Creates a **VPC** with two public subnets
- Launches **two EC2 instances** with Apache web server
- Runs **user data script** to display instance ID on the webpage
- Creates an **Application Load Balancer (ALB)** with target group and listener
- Outputs **public IPs, DNS names, and ALB DNS**