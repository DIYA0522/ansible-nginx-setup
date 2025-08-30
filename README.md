# Ansible Nginx Setup

This project contains an **Ansible playbook** and **inventory file** to install and start Nginx on an EC2 instance.  

---

## Steps Followed

### 1. Launch EC2 Instance
- Launched an Ubuntu EC2 instance in AWS.
- Created and used a key pair (`demo-key.pem`) for SSH access.
- Configured **Security Group** with:
  - SSH (Port 22) → Anywhere (0.0.0.0/0)
  - HTTP (Port 80) → Anywhere (0.0.0.0/0)

### 2. SSH into EC2
```bash
ssh -i /c/Users/diya.philip/Desktop/AWS/my_first_ec2_instance/demo-key.pem ubuntu@<your-public-ip>
``` 

### 3. Install Ansible
sudo apt update
sudo apt install ansible -y

### 4. Create Project

Made a directory ansible-nginx-setup.

Added:

inventory.ini → Contains server details.

playbook.yml → Installs and starts Nginx.

### 5. Run Playbook

ansible-playbook -i inventory.ini playbook.yml

✅ Nginx installed successfully.
✅ Verified by entering EC2 public IP in the browser.

### 6. Fixes & Mistakes

Issue: Couldn’t SSH with private IP → Fixed by using public IP.
Issue: EC2 unreachable → Fixed by adding correct inbound rules in security group.
             The rule added:

Type: HTTP
Protocol: TCP
Port Range: 80
Source: Anywhere (IPv4) → 0.0.0.0/0

That’s what allowed to access the Nginx default page in your browser

### 7. Push to GitHub

git init
git add .
git commit -m "Initial commit - Ansible playbook for Nginx"
git remote add origin https://github.com/<username>/ansible-nginx-setup.git
git branch -M main
git push -u origin main

# Files
inventory.ini → Inventory file with server info.

playbook.yml → Ansible playbook for Nginx setup.

README.md → Project documentation.

# ✍️ Author: Diya Philip
