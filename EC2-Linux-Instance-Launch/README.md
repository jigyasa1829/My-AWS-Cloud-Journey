# AWS Cloud Project: Detailed EC2 Instance Provisioning 🚀

## 🎯 Project Objective
The goal of this project is to document the complete workflow of launching an Amazon EC2 instance, from initial configuration to advanced user data scripts.

---

## 🛠️ Step-by-Step Implementation

### 1. Navigation & Dashboard
* **Access:** Logged into the AWS Management Console and navigated to the **EC2 Service**.
* **Dashboard:** Reviewed the EC2 Dashboard for a summary of running instances, security groups, and volumes.
![EC2-Dashboard](./Screenshots/Dashboard.png)
**Above:Overview of the EC2 Dashboard before launching the Instance**

### 2. Launch Instance Configuration
* **Naming:** Assigned a Name and Tags. (Note: AWS allows up to 50 tags for better resource management).
* **AMI Selection:** Selected the **Amazon Machine Image (AMI)** which provides the OS, software, and application stack.
* **Architecture:** Chose the appropriate 64-bit (x86) architecture.
![NAME-IMAGE-OVERVIEW](./Screenshots/Name-image-archiecture.png)

### 3. Authentication (Key Pair)
* **Mechanism:** Used a Key Pair for secure SSH login.
* **Creation:** Created a new key pair in **.pem** format and safely downloaded the private key to the local desktop.
![KEY-PAIR-OVERVIEW](./Screenshots/Key-pair.png)
### 4. Network Settings (VPC & Connectivity)
* **Infrastructure:** Used the **Default VPC** and Subnets for this practical.
* **Public IP:** Enabled 'Auto-assign Public IP' to ensure the instance is reachable via the internet.
* **Security Group (Firewall):** Configured rules to allow:
    * **SSH (Port 22):** For remote management.
    * **HTTP (Port 80):** For web application access.
![NETWORK-OVERVIEW](./Screenshots/Network.png)

### 5. Storage & Volumes (EBS)
* **Configuration:** Verified the default Root Volume.
* **Customization:** Explored options to add new **EBS Volumes** or reconfigure existing storage (General Purpose SSD gp3).
![STORAGE-OVERVIEW](./Screenshots/Screenshot%202026-02-21%20135211.png)

### 6. Advanced Settings & Automation
* **User Data:** Utilized the 'Advanced Details' section to input a **Shell Script**.
* **Automation:** This script runs automatically during the first boot to install software (like Apache/Nginx) or update the system.
* **Instance Count:** Set the number of instances to launch (Single instance for this practical).
![ADVANCED-USERDATA-OVERVIEW](./Screenshots/Userdata.png)
---
## 💻 Connection & Verification
Once the instance status changed to **"Running"**, I used the following command to connect via Desktop Terminal:
![RUNNING](./Screenshots/Running.png)

# Command to connect
ssh -i "your-key.pem" ec2-user@your-public-ip
![SSH-Successfull](./Screenshots/SSH-Successfull.png)

