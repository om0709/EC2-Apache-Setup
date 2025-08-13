
# EC2 Apache Server Setup

This project demonstrates how to set up and configure an Apache HTTP Server on an AWS EC2 instance running Amazon Linux to host a static website.

## Overview
Apache HTTP Server is one of the most widely used web servers. This guide walks through:
- Launching an EC2 instance on AWS
- Installing and enabling Apache
- Deploying a simple HTML website

## Prerequisites
Before you begin:
- An AWS account
- Basic knowledge of EC2 instances
- SSH access to your EC2 instance
- Security group with **port 80 (HTTP)** open

## Setup Instructions

### 1. Launch an EC2 Instance
1. Go to the **AWS Management Console** → **EC2** → **Launch Instance**
2. Select **Amazon Linux 2 AMI**
3. Choose an instance type (e.g., `t2.micro` for free tier)
4. Configure security group:
   - Allow **HTTP** (Port 80) from anywhere
   - Allow **SSH** (Port 22) from your IP
5. Launch the instance and download the `.pem` key

### 2. Connect to EC2 via SSH
```

ssh -i /path/to/key.pem ec2-user\@YOUR\_EC2\_PUBLIC\_IP

```

### 3. Install and Start Apache
Run the provided `setup.sh` script:
```

\#!/bin/bash
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd

```

### 4. Deploy Your Website
1. Upload your `index.html` to the Apache document root:
```

sudo mv index.html /var/www/html/

```
2. Restart Apache:
```

sudo systemctl restart httpd

```

### 5. Test in Browser
Open your browser and go to:
```

http\://YOUR\_EC2\_PUBLIC\_IP

```
You should see your hosted web page.

## Files in This Repo
- `index.html` → Sample web page content
- `setup.sh` → Script to install and configure Apache

## Author
**Om Chaudhari**  
Cloud & DevOps Enthusiast
