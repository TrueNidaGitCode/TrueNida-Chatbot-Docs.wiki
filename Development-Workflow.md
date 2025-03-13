### **Version Control**
- GitHub repository for managing code  
- Feature branches for development  
- Regular code reviews

# Development Environment Setup Guide

## 1️⃣ Install Required Software  
Install the following tools:
- **Git** → [Download](https://git-scm.com/downloads)  
- **Node.js** → [Download](https://nodejs.org/)  
- **Python** → [Download](https://www.python.org/downloads/)  
- **VS Code** → [Download](https://code.visualstudio.com/)

If using **Chocolatey**, install everything in one command:
```sh
choco install git nodejs python vscode
```

---

## 2️⃣ Clone the Repository
Run the following command:
```sh
git clone https://github.com/TrueNidaGitCode/Truenida_Website.git
cd Truenida_Website
```

---

## 3️⃣ Install Backend Dependencies
```sh
cd backend
npm install
```

---

## 4️⃣ Run the Backend
```sh
npm start
```

---

## 5️⃣ Run the Frontend
Open `frontend/index.html` in **VS Code**, then:  
1. Install the Live Server extension  
2. Right-click `index.html` → **Open with Live Server**

---

## 6️⃣ Push Changes to GitHub
After making changes:
```sh
git add .
git commit -m "Updated code"
git push origin main
```

---

### ✅ **Setup Complete!**
  

### **Best Practices**
- Write clean and modular code  
- Document API endpoints  
- Test functionality before merging  

---