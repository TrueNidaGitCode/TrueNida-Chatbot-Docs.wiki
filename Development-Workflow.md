# 🏗️ TrueNida - Development & Deployment Guide

This document provides a complete step-by-step guide for development and deployment of the **TrueNida** project.

---

## 1️⃣ Prerequisites & Setup

### Install Required Tools

Install the following tools:

- **Git** → [Download](https://git-scm.com/downloads)  
- **Node.js** → [Download](https://nodejs.org/)  
- **Python** → [Download](https://www.python.org/downloads/)  
- **VS Code** → [Download](https://code.visualstudio.com/)  
- **Nginx** (for server setup)

**Optional (Windows users):** Use Chocolatey:
```sh
choco install git nodejs python vscode
```

---

## 2️⃣ Clone the Repository

```sh
git clone https://<USERNAME>:<TOKEN>@github.com/TrueNidaGitCode/Truenida_Website.git
cd Truenida_Website
```

---

## 3️⃣ Install Backend Dependencies

### FastAPI Backend

```sh
cd backend/fastapi-backend
pip install -r requirements.txt
```

### Node.js Backend

```sh
cd backend/truenida-backend
npm install
```

---

## 4️⃣ Start Backend Services Locally

### Start FastAPI Backend

```sh
cd backend/fastapi-backend
uvicorn app:app --host 0.0.0.0 --port 8000
```

### Start Node.js Backend

```sh
cd backend/truenida-backend
npm start
```

---

## 5️⃣ Start Frontend Locally

1. Open `frontend/index.html` in **VS Code**
2. Install the **Live Server** extension
3. Right-click `index.html` → **Open with Live Server**

---

## 6️⃣ AWS Deployment Guide

### 1️⃣ Launch EC2 Instance

- Choose **Ubuntu**
- Instance Type: `t2.medium` or higher
- Create & download `.pem` key
- **Security Groups:**
  - Port 22 (SSH): Your IP
  - Port 80 (HTTP): 0.0.0.0/0
  - Port 443 (HTTPS): 0.0.0.0/0
  - Port 5000 (Node.js backend): 0.0.0.0/0
  - Port 8000 (FastAPI): 0.0.0.0/0

```sh
chmod 400 TrueNida_Key_Pair.pem
ssh -i TrueNida_Key_Pair.pem ubuntu@<EC2_PUBLIC_IP>
```

---

### 2️⃣ Install Required Packages on EC2

```sh
sudo apt update && sudo apt upgrade -y
sudo apt install -y nginx git python3-pip nodejs npm curl
```

---

### 3️⃣ Clone the Repository on EC2

```sh
git clone https://github.com/TrueNidaGitCode/Truenida_Website.git
cd Truenida_Website
```

---

### 4️⃣ Start Backends in Background

```sh
# FastAPI
cd backend/fastapi-backend
nohup uvicorn app:app --host 0.0.0.0 --port 8000 > fastapi.log 2>&1 &

# Node.js
cd ../truenida-backend
nohup node server.js > node.log 2>&1 &
```

---

### 5️⃣ Setup Nginx for HTTPS (Let’s Encrypt)

#### Install Certbot & Obtain SSL

```sh
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d truenida.com -d www.truenida.com
```

Follow prompts to allow HTTPS and enable auto-renew.

---

### 6️⃣ Nginx Configuration

```sh
sudo nano /etc/nginx/sites-available/truenida
```

Paste:

```nginx
server {
    listen 80;
    server_name truenida.com www.truenida.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name truenida.com www.truenida.com;

    ssl_certificate /etc/letsencrypt/live/truenida.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/truenida.com/privkey.pem;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://localhost:5000/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Enable it:

```sh
sudo ln -s /etc/nginx/sites-available/truenida /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

### 7️⃣ Deploy Frontend

```sh
sudo cp -r frontend/* /var/www/html/
```

---

## 7️⃣ Postman API Testing

- **Login API:**
```http
POST https://truenida.com/api/users/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

- **Other APIs:**
  - `https://truenida.com/api/ai/future-price`
  - `https://truenida.com/api/ai/rank`

---

## 8️⃣ Git Version Control

Push changes:
```sh
git add .
git commit -m "Updated feature"
git push origin main
```

Update on EC2:
```sh
cd ~/Truenida_Website
git pull origin main
```

---

## 9️⃣ Debugging Tips

### View Logs

```sh
tail -f fastapi.log
tail -f node.log
sudo journalctl -u nginx --no-pager | tail -n 20
```

### Check Running Processes

```sh
ps aux | grep node
ps aux | grep uvicorn
```

### Kill Process on Port

```sh
sudo lsof -i :5000
sudo kill -9 <PID>
```

---

## 🔟 Final Checklist

✅ Backends up  
✅ Nginx configured  
✅ SSL working  
✅ APIs accessible at `https://truenida.com/api/...`  
✅ Postman tests pass  
✅ Frontend loads correctly

---

### 🚀 You're All Set!

Next time, just follow this markdown to deploy quickly and avoid surprises!
