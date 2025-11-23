# AWS VPC + EC2 Public Web Server Project

Project Overview
This project demonstrates how to manually build a fully-functional network from architecture on AWS using:
- A Custom VPC
- Public Subnets
- Internet Gateway
- Route Tables
- EC2 instance
- Security Groups
- A running Apache (httpd) web server

It proves hands-on knowledge of AWS networking fundamentals.

---

## Architecture Overview

*Components created:*
- *Custom VPC* → practice-vpc (10.0.0.0/16)
- *Public Subnet* → public-subnet (10.0.1.0/24)
- *Internet Gateway* → practice-igw
- *Route Table* → public-rt with route to 0.0.0.0/0 via IGW
- *EC2 Instance* → Amazon Linux 2023, t2.micro
- *Security Group* → SSH (22) + HTTP (80)
- *Apache Web Server* → Hosted on EC2
- *Public Webpage* → “Hello from my EC2 server!”

---

## Architecture Diagram

![Architecture Diagram](architecture.png)

---

## Steps Performed

### 1. Created a Custom VPC
```
Name: practice-vpc CIDR: 10.0.0.0/16
```
### 2. Created a Public Subnet
```
Name: public-subnet CIDR: 10.0.1.0/24 Auto-assign public IP: Enabled
```
### 3. Created and Attached an Internet Gateway
```
Name: practice-igw Attached to: practice-vpc
```
### 4. Created Route Table for Public Subnet
```
Name: public-rt Added route → 0.0.0.0/0 → Internet Gateway
```
### 5. Associated Route Table With Subnet
```
public-rt → public-subnet
```
### 6. Launched an EC2 Instance
- AMI: Amazon Linux 2023  
- Instance type: t2.micro  
- Subnet: public-subnet  
- Public IP: Enabled  
- Security Group rules:
  - SSH (22) → 0.0.0.0/0
  - HTTP (80) → 0.0.0.0/0

### 7. Installed Apache Web Server
```bash
sudo dnf install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd

8. Added Basic Webpage
```
echo "Hello from my EC2 server!" | sudo tee /var/www/html/index.html
```

---

 Result

Visiting the EC2 Public IP in a browser displays:

Hello from my EC2 server!

This confirms:

VPC is configured correctly

Routing + IGW work

EC2 has internet access

HTTP traffic reaches the server



---

 Cleanup

Performed after testing:

Terminated EC2 instance

Deleted Internet Gateway

Deleted Route Table

Deleted Subnet

Deleted VPC



---

Skills Demonstrated

AWS VPC architecture

Subnetting

Internet routing

Security groups

EC2 provisioning

Linux server administration

Apache web server setup