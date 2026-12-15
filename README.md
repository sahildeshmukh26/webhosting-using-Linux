# webhosting-using-Linux

# 🚀 Zay eCommerce Website Deployment on AWS EC2 using Apache2

A hands-on Linux project demonstrating the deployment of a static eCommerce website on an AWS EC2 Ubuntu instance using the Apache2 Web Server.

## 📌 Project Overview

The objective of this project is to deploy the Zay eCommerce static website on an Ubuntu Linux server hosted on AWS EC2 and make it accessible through its public IP address.

## 🛠️ Technologies & Tools Used

- **AWS EC2** - Cloud Virtual Server
- **Ubuntu Linux** - Operating System
- **Apache2** - Web Server
- **SSH** - Secure Remote Server Access
- **SCP** - Secure File Transfer
- **AWS Security Groups** - Network Access Control
- **Linux Commands** - Server Administration

## 🏗️ Project Architecture

```text
Windows Laptop
      |
      | SSH / SCP
      |
      v
 AWS EC2 Instance
   (Ubuntu Linux)
      |
      v
  Apache2 Web Server
      |
      v
 /var/www/html/
      |
      v
 Zay eCommerce Website
      |
      v
 Browser Access (HTTP)
```

## ⚙️ Implementation Steps

### 1. Connect to AWS EC2 using SSH

```bash
ssh -i "sahil08.pem" ubuntu@<EC2-PUBLIC-IP>
```

### 2. Update Ubuntu Packages

```bash
sudo apt update
```

### 3. Install Apache2

```bash
sudo apt install apache2 -y
```

### 4. Start and Enable Apache2

```bash
sudo systemctl start apache2
sudo systemctl enable apache2
sudo systemctl status apache2
```

### 5. Configure AWS Security Group

Configure the following inbound rules:

| Type | Protocol | Port | Purpose |
|---|---|---|---|
| SSH | TCP | 22 | Remote server access |
| HTTP | TCP | 80 | Website access |

**Security:** Restrict SSH access to your own IP address.

### 6. Transfer Website Files Using SCP

Run from Windows PowerShell:

```bash
scp -i "sahil08.pem" "Zay eCommerce website files.zip" ubuntu@<EC2-PUBLIC-IP>:/home/ubuntu/
```

### 7. Create a Directory and Extract Website Files

```bash
mkdir zay_website
unzip "Zay eCommerce website files.zip" -d zay_website
```

### 8. Deploy Website into Apache Document Root

```bash
sudo rm -f /var/www/html/index.html

sudo cp -r "zay_website/Zay eCommerce website files/"* /var/www/html/
```

### 9. Set File Permissions

```bash
sudo chmod -R 755 /var/www/html
```

### 10. Restart Apache2

```bash
sudo systemctl restart apache2
sudo systemctl status apache2
```

### 11. Verify Listening Ports

```bash
sudo ss -tlnp
```

Apache2 should be listening on TCP port 80.

## 🌐 Final Deployment

Access the deployed website using your EC2 public IP:

```text
http://<EC2-PUBLIC-IP>
```

**Public IP recorded during project testing:** `204.236.246.237`

## 📚 Key Learnings

- Understanding Linux server administration.
- Connecting to remote servers using SSH.
- Transferring files using SCP.
- Installing and managing Apache2.
- Managing Linux directories and file permissions.
- Understanding AWS Security Groups and networking.
- Hosting a static website on AWS EC2.
- Verifying web server status and deployment.

## 🔮 Future Improvements

- Configure a custom domain name.
- Enable HTTPS using SSL/TLS.
- Configure an Elastic IP.
- Automate deployment using CI/CD.
- Explore Docker-based web hosting.

## 🔐 Security Considerations

- Keep private SSH key files (`.pem`) secure.
- Never upload private keys to GitHub.
- Restrict SSH access to trusted IP addresses.
- Configure HTTPS before production use.

## 👨‍💻 Project Details

| Details | Information |
|---|---|
| Project Name | Zay eCommerce Website Deployment |
| Project Type | Linux Administration |
| Cloud Platform | AWS |
| Operating System | Ubuntu |
| Web Server | Apache2 |
| Deployment Method | SSH + SCP |

---

### ⭐ Learning by Doing

This was my first hands-on Linux project and an important step in my journey towards **Cloud Computing and DevOps Engineering**.

