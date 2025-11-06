# Amazon-EC2 Lab

# AWS re/Start Lab – EC2 Web Server Setup

## 📘 Overview
This repository contains files and documentation for the AWS re/Start Lab focused on **Amazon EC2**.  
In this lab, we launched, configured, monitored, and terminated an EC2 instance while enabling termination protection.

---

## 🎯 Objectives
By completing this lab, you will be able to:
- Launch a web server with termination protection enabled  
- Monitor your EC2 instance  
- Modify the security group to allow HTTP access  
- Resize the EC2 instance to scale  
- Test termination protection  
- Terminate your EC2 instance  

---

## 🧰 Technologies Used
- **Amazon EC2**
- **AWS Management Console**
- **Amazon CloudWatch**
- **Linux (Amazon Linux 2)**
- **Apache Web Server**

---

## ⚙️ Steps Summary
1. **Launch an EC2 Instance**
   - Chose Amazon Linux 2 AMI  
   - Enabled termination protection  
2. **Connect to EC2**
   - Used SSH via terminal or EC2 Instance Connect  
3. **Install and Configure Apache**
   ```bash
   sudo yum update -y
   sudo yum install httpd -y
   sudo systemctl start httpd
   sudo systemctl enable httpd
