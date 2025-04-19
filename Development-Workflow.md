# Development & Deployment Guide

## 1️⃣ Install Required Software  
Install the following tools:  
- **Git** → [Download](https://git-scm.com/downloads)  
- **Node.js** → [Download](https://nodejs.org/)  
- **Python** → [Download](https://www.python.org/downloads/)  
- **VS Code** → [Download](https://code.visualstudio.com/)  
- **Nginx** (For deployment)  

If using **Chocolatey**, install everything in one command:  
```sh
choco install git nodejs python vscode
```

---  

## 2️⃣ Clone the Repository  
Run the following command:  
```sh
git clone https://<USERNAME>:<TOKEN>@github.com/TrueNidaGitCode/Truenida_Website.git 
cd Truenida_Website  
```  

---  

## 3️⃣ Install Backend Dependencies  

### **FastAPI Backend**  
```sh
cd backend/fastapi-backend  
pip install -r requirements.txt  
```  

### **Node.js Backend**  
```sh
cd backend/truenida-backend  
npm install  
```  

---  

## 4️⃣ Run the Backend  

### **Start FastAPI Backend**  
```sh
cd backend/fastapi-backend  
uvicorn app:app --host 0.0.0.0 --port 8000  
```  

### **Start Node.js Backend**  
```sh
cd backend/truenida-backend  
npm start  
```  

---  

## 5️⃣ Run the Frontend  
Open `frontend/index.html` in **VS Code**, then:  
1. Install the **Live Server** extension  
2. Right-click `index.html` → **Open with Live Server**  

---  

## 6️⃣ Deploy on AWS  

### **1️⃣ Setup EC2 Instance**  
1. Launch an **Ubuntu EC2 instance**  
2. Select an appropriate **instance type** (e.g., `t2.medium` or higher)  
3. Configure **security group rules**:  
   - **SSH (Port 22)** → Your IP (`x.x.x.x/32`)  
   - **HTTP (Port 80)** → `0.0.0.0/0`  
   - **HTTPS (Port 443)** → `0.0.0.0/0`  
   - **FastAPI (Port 8000)** → `0.0.0.0/0` (for testing)  
   - **Node.js (Port 5000)** → `0.0.0.0/0` (for testing)  
4. Download the **private key (`.pem` file)** and change its permission:  
   ```sh
   chmod 400 TrueNida_Key_Pair.pem  
   ```  

### **2️⃣ Connect to EC2 Instance**  
```sh
ssh -i TrueNida_Key_Pair.pem ubuntu@<EC2_PUBLIC_IP>  
```  

### **3️⃣ Install Required Packages**  
```sh
sudo apt update && sudo apt upgrade -y  
sudo apt install -y nginx git python3-pip nodejs npm  
```  

### **4️⃣ Clone Repository on Server**  
```sh
git clone https://github.com/TrueNidaGitCode/Truenida_Website.git  
cd Truenida_Website  
```  

### **5️⃣ Start Backend Services**  

#### **Start FastAPI Backend**  
```sh
cd backend/fastapi-backend  
nohup uvicorn app:app --host 0.0.0.0 --port 8000 > fastapi.log 2>&1 &  
```  

#### **Start Node.js Backend**  
```sh
cd backend/truenida-backend  
nohup node server.js > node.log 2>&1 &  
```  

### **6️⃣ Configure Nginx for Frontend**  
```sh
sudo cp -r frontend/* /var/www/html/  
sudo nano /etc/nginx/sites-available/truenida  
```  
Paste the following:  
```nginx
server {  
    listen 80;  
    server_name <EC2_PUBLIC_IP>;  

    root /var/www/html;  
    index index.html;  

    location / {  
        try_files $uri $uri/ /index.html;  
    }  
}  
```
```sh
sudo ln -s /etc/nginx/sites-available/truenida /etc/nginx/sites-enabled/  
sudo systemctl restart nginx  
```  

### **7️⃣ Test the Deployment**  
- Open browser and visit:  
  ```sh
  http://<EC2_PUBLIC_IP>  
  ```  
- Test APIs in Postman:  
  - `http://<EC2_PUBLIC_IP>:5000/api/ai/future-price`  
  - `http://<EC2_PUBLIC_IP>:5000/api/users/login`  
  - `http://<EC2_PUBLIC_IP>:8000/api`  

---  

## 7️⃣ Push Changes to GitHub  
After making changes:  
```sh
git add .  
git commit -m "Updated feature"  
git push origin main  
```  

On the AWS server, pull updates:  
```sh
cd ~/TrueNida_Website  
git pull origin main  
```  
Restart services after update.  

---  

## 8️⃣ Debugging  

### **Check Running Processes**  
```sh
ps aux | grep node  
ps aux | grep uvicorn 
sudo lsof -i :8000
 
```  

### **Kill Process if Port is in Use**  
```sh
sudo kill -9 <PID>  
```  

### **Check Logs**  
```sh
tail -f fastapi.log  
tail -f node.log  
sudo journalctl -u nginx --no-pager | tail -n 20  
```  

### **Restart Services**  
```sh
sudo systemctl restart nginx  
nohup uvicorn app:app --host 0.0.0.0 --port 8000 > fastapi.log 2>&1 &  
nohup node server.js > node.log 2>&1 &  
```  

---  

### ✅ **Setup & Deployment Complete!**  

### **Version Control**  
- GitHub repository for managing code  
- Feature branches for development  
- Regular code reviews  

### **Best Practices**  
- Write clean and modular code  
- Document API endpoints  
- Test functionality before merging  

---
