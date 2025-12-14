/var/www
 └── your-repo
     ├── backend   ← backend commands
     ├── frontend  ← React build commands
     └── frontend-2 (optional)





# 🚀 Deploying MERN Stack on VPS (Hostinger)

**Complete Single‑File Explanation of Every Command**

This document explains **what each command does and why it is used**, so you can understand VPS deployment instead of just copy‑pasting.

---

## 🔐 1. Login to VPS

```bash
ssh root@your_vps_ip
```

**What it does:**

* Securely connects your local computer to the VPS
* `root` is the admin user
* After this, all commands run **on the server**, not your PC

---

## 🔄 2. Update & Upgrade System

```bash
sudo apt update
```

* Refreshes the list of available software packages

```bash
sudo apt upgrade -y
```

* Updates installed software to latest versions
* `-y` auto‑confirms updates

**Why:** Security, stability, and bug fixes

---

## 🟢 3. Install Node.js using NVM

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

* Installs **NVM (Node Version Manager)**
* Allows multiple Node versions

```bash
\. "$HOME/.nvm/nvm.sh"
```

* Loads NVM into the terminal session

```bash
nvm install 22
```

* Installs Node.js v22 with npm

---

## 🧬 4. Install Git

```bash
sudo apt install -y git
```

* Git is required to clone repositories from GitHub

---

## 📁 5. Project Directory Setup

```bash
mkdir /var/www
cd /var/www
```

* Standard Linux directory for web projects

```bash
git clone https://github.com/yourusername/your-repo.git
```

* Downloads your project from GitHub

```bash
cd your-repo/backend
```

* Moves into backend folder where server runs

---

## 📦 6. Install Backend Dependencies

```bash
npm install
```

* Reads `package.json`
* Installs Express, Mongoose, dotenv, etc.

---

## 🔐 7. Environment Variables

```bash
nano .env
```

* Creates `.env` file
* Stores secrets (DB URL, JWT secret, API keys)
* Not committed to GitHub

---

## ⚙️ 8. PM2 (Backend Process Manager)

```bash
npm install -g pm2
```

* Installs PM2 globally

```bash
pm2 start server.js --name project-backend
```

* Starts backend in background
* Auto‑restart on crash

```bash
pm2 startup
```

* Enables backend to start after server reboot

```bash
pm2 save
```

* Saves running apps list

---

## 🔥 9. Firewall Configuration (UFW)

```bash
sudo ufw status
```

* Shows firewall state

```bash
sudo ufw enable
```

* Activates firewall

```bash
sudo ufw allow 'OpenSSH'
```

* Prevents locking yourself out

```bash
sudo ufw allow 4000
```

* Opens backend port (if accessed directly)

---

## ⚛️ 10. Move Back to Main Project Folder

```bash
cd ..
```

* Moves you **out of backend folder**
* You are now inside `your-repo`

📌 **Why this step is important:**

* Beginners often stay in backend by mistake
* React frontend lives in a **different folder**

---

## ⚛️ 11. React Frontend Build (Beginner Friendly)

```bash
cd frontend
```

* Moves into React frontend folder

```bash
npm install
```

* Installs frontend dependencies

```bash
nano .env
```

* Create frontend environment variables (if required)

```bash
npm run build
```

* Converts React app into optimized static files
* Output folder: `build` or `dist`

📌 **Important:**

* Repeat these same steps for **second or multiple React apps**
* Always `cd ..` first, then enter the next React folder

---

## 🌐 11. Install Nginx

```bash
sudo apt install -y nginx
```

* Web server for React & reverse proxy

```bash
sudo ufw allow 'Nginx Full'
```

* Opens ports 80 (HTTP) & 443 (HTTPS)

---

## 📄 12. Nginx Config for React

```bash
nano /etc/nginx/sites-available/yourdomain.com.conf
```

```nginx
server {
  listen 80;
  server_name yourdomain.com www.yourdomain.com;

  location / {
    root /var/www/your-repo/frontend/dist;
    try_files $uri /index.html;
  }
}
```

* `root` → where React build files exist
* `try_files` → enables React routing

```bash
ln -s /etc/nginx/sites-available/yourdomain.com.conf /etc/nginx/sites-enabled/
nginx -t
systemctl restart nginx
```

---

## 🔁 13. Reverse Proxy for Backend

```bash
nano /etc/nginx/sites-available/api.yourdomain.com.conf
```

```nginx
server {
  listen 80;
  server_name api.yourdomain.com;

  location / {
    proxy_pass http://localhost:4000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

* Maps domain to backend port
* Hides port from public access

---

## 🌍 14. Domain Connection

* Add **A Records** in DNS
* Point domain & subdomains to VPS IP

---

## 🔒 15. SSL (HTTPS)

```bash
sudo apt install certbot python3-certbot-nginx
```

* Installs Let’s Encrypt SSL tool

```bash
certbot --nginx -d yourdomain.com -d api.yourdomain.com
```

* Generates SSL certificates
* Auto‑configures Nginx

```bash
certbot renew --dry-run
```

* Tests auto renewal (every 90 days)

---

## ✅ Final Architecture

* React → Nginx (Static)
* Backend → Node + PM2
* Proxy → Nginx
* SSL → Certbot
* Server → Secured with UFW

---

📌 **This file is GitHub‑ready and printable**

mughaljawad12@gmail.com
