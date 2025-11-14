# 🚀 Project 2: Host a Website on EC2 using Apache/Nginx

This project demonstrates how to deploy a fully accessible web server on AWS EC2 using Apache/Nginx.

---

## 🎯 Skills Learned
- EC2 basics
- SSH authentication
- Security Groups (Inbound/Outbound traffic)
- Installing web servers (Apache/Nginx)
- Serving static websites on EC2
- Linux commands & systemctl management

---

## 🏗 Architecture
![Architecture](architecture/ec2-webserver-diagram.png)

---

## ⚙️ Steps

### 1️⃣ Launch EC2
- Amazon Linux 2
- t2.micro
- SG → Allow HTTP (80) & SSH (22)

### 2️⃣ SSH Connection
```bash
ssh -i "shipra-key.pem" ec2-user@PUBLIC_IP

