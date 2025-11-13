# Configuring-Cross-Platform-Access-Connecting-from-Linux-to-a-Windows-Instance-on-AWS

📺 Project Demonstration (YouTube Video)
👉 Watch the full project demo here:  
**https://youtu.be/YOUR_VIDEO_LINK_HERE**

## 🚀 Step-by-Step Process

### 1. Login to AWS Console
- Open https://console.aws.amazon.com and sign in.

### 2. Open EC2 Dashboard
- Navigate to **EC2** from the Services menu.

### 3. Launch a New Instance
- Click **Launch Instance**.

### 4. Configure Instance Details
- Instance Name: **mywindows**
- AMI: **Windows Server 2022 Base**
- Instance Type: **t2.micro**

### 5. Create and Download Key Pair
- Key Pair Name: **varsha**
- Key Type: RSA  
- Format: **.pem**  
- File: **varsha.pem**

### 6. Configure Security Group
- Add inbound rule:
  - Type: **RDP**
  - Protocol: TCP
  - Port: 3389
  - Source: 0.0.0.0/0

### 7. Launch the Instance
- Click **Launch Instance**.
- Wait until:
  - State = **Running**
  - Status Checks = **2/2 Passed**

### 8. Retrieve Windows Administrator Password
- Select instance → **Connect**
- Choose **RDP Client**
- Click **Get Password**
- Upload **varsha.pem**
- Decrypt and copy Administrator password.

### 9. Start Ubuntu (Local Machine)
- Open Ubuntu running in Oracle VirtualBox.

### 10. Install Remmina RDP Client (Snap Version)
```bash
sudo snap install remmina

### 11. Open Remmina and Create Connection
- Protocol: **RDP**
- Server: **Your EC2 Public IPv4**
- Username: **Administrator**
- Password: **Decrypted password**

### 12. Connect to Windows Server
- Click **Connect**
- Accept the certificate
- Windows Server desktop will load successfully
