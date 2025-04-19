### **Steps to Deploy**
1. **Setup Cloud Environment**  
   - Choose a provider (AWS/GCP/etc.)  
   - Set up a virtual machine/container  
2. **Backend Deployment**  
   - Install dependencies  
   - Run Node.js server  
3. **Frontend Deployment**  
   - Host on a static site provider  
4. **Database Configuration**  
   - Set up MongoDB  
5. **AI Model Deployment**  
   - Deploy Python API for AI insights  

---

### ✅ Step 1: Setup Cloud Environment (Amazon AWS)

#### a. Launch EC2 Instance
- Go to [AWS EC2 Console](https://console.aws.amazon.com/ec2/)
- Click **Launch Instance**
- Choose **Ubuntu Server (20.04 LTS or 22.04 LTS)**
- Select **t2.micro** (Free tier eligible)
- Create or select an existing **key pair** (e.g., `TrueNida Key Pair`) and download the `.pem` file
- Configure **Security Group**:
  - Allow the following inbound rules:
    - **SSH (port 22)** – for remote login
    - **HTTP (port 80)** – for serving web frontend
    - **Custom TCP (port 5000)** – for Node.js backend
    - **Custom TCP (port 8000)** – for Python AI API
- Launch the instance

#### b. Allocate and Associate Elastic IP
- Navigate to **Elastic IPs** in the EC2 dashboard
- Click **Allocate Elastic IP**
- Click **Associate Elastic IP**
  - Select the newly launched instance
  - Confirm association

#### c. SSH into the Instance
Use the following command to connect via SSH:

```bash
chmod 400 "TrueNida Key Pair.pem"
ssh -i "TrueNida Key Pair.pem" ubuntu@<your-elastic-ip>
