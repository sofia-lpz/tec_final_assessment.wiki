# Deployment Guide

> All instances run **Debian**, except the model server which is a physical PC.

---

## Frontend

### 1. System dependencies

```bash
sudo apt update
sudo apt install git
```

Install [Node.js](https://nodejs.org/en/download) following the official instructions for Debian.

### 2. Clone the repository

```bash
git clone https://github.com/sofia-lpz/tec_final_assessment.git
cd tec_final_assessment/frontend/my-app/
```

### 3. Install dependencies and build

```bash
npm install
npm run build
```

> [!NOTE]
> Next.js does not output a static file directory from `npm run build`. The application is served directly via the Next.js server.

### 4. Start with PM2

Install PM2 globally:

```bash
npm install -g pm2
```

Start the frontend process:

```bash
pm2 start npm --name "front" -- start
pm2 startup
pm2 save
```

> [!IMPORTANT]
> Always check the logs after starting to confirm the process is running correctly.

```bash
pm2 logs front
pm2 status
```

---

## Backend

### 1. System dependencies

Same as the frontend — install **Git** and **Node.js** before proceeding.

### 2. Clone the repository and navigate to the backend

```bash
git clone https://github.com/sofia-lpz/tec_final_assessment.git
cd tec_final_assessment/backend/
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start with PM2

```bash
pm2 start app.js --name "back"
pm2 startup
pm2 save
```

> [!IMPORTANT]
> Always check the logs after starting to confirm the process is running correctly.

```bash
pm2 logs back
pm2 status
```

---

## Database

### 1. System dependencies

```bash
sudo apt update
```

Install MySQL Server following the official instructions for Debian.

### 2. Load the schema

```bash
cd tec_final_assessment/database/
mysql -u root -p < schema.sql
```

### 3. Create application user

Connect to MySQL and run the following statements, replacing the placeholder values with your actual credentials:

```sql
CREATE USER ''@'%' IDENTIFIED BY '';
GRANT ALL PRIVILEGES ON assessment.* TO ''@'%';
FLUSH PRIVILEGES;
```

---

## Nginx

### 1. Install Nginx

```bash
sudo apt update
sudo apt install nginx -y
```

### 2. Generate self-signed SSL certificate

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout selfsigned.key \
  -out selfsigned.crt
```

Move the generated files to their respective directories:

```bash
sudo mv selfsigned.key /etc/ssl/private/
sudo mv selfsigned.crt /etc/ssl/certs/
```

### 3. Create the site configuration

```bash
sudo nano /etc/nginx/sites-available/balancer.conf
```

Paste the following configuration, replacing the IP addresses if needed:

```nginx
upstream frontend {
    server 172.16.10.180:3000;
}

upstream backend {
    server 172.16.10.195:8080;
}

server {
    listen 80;
    server_name _;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name _;

    ssl_certificate     /etc/ssl/certs/selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/selfsigned.key;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;
    server_tokens       off;

    add_header X-Content-Type-Options   "nosniff";
    add_header X-Frame-Options          "DENY";
    add_header X-XSS-Protection         "1; mode=block";
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains";
    add_header Referrer-Policy          "strict-origin-when-cross-origin";
    add_header Permissions-Policy       "geolocation=(), microphone=(), camera=()";

    # WebSocket — ML model
    location /api/ws {
        proxy_pass         http://172.16.10.252:8765;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection "upgrade";
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }

    # REST API — Backend
    location /api/ {
        proxy_pass         http://backend/api/;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }

    # Frontend
    location / {
        proxy_pass         http://frontend;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
```

### 4. Enable the site and reload

```bash
sudo ln -sf /etc/nginx/sites-available/balancer.conf /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl restart nginx
```

> [!IMPORTANT]
> Only proceed with `systemctl restart` if `nginx -t` reports the configuration as successful.

---

## Model

### 1. System dependencies

Install **Node.js** and **Python 3** before proceeding.

### 2. Clone the repository and navigate to the model folder

```bash
git clone https://github.com/sofia-lpz/tec_final_assessment.git
cd tec_final_assessment/ml/darkForest/
```

### 3. Create virtual environment and install dependencies

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 4. Start with PM2

Install PM2 globally:

```bash
npm install -g pm2
```

Start the WebSocket server:

```bash
pm2 start vizWebsocket.py --name "ml-websocket" --interpreter venv/bin/python -- --host 0.0.0.0 --port 8765
```

> [!IMPORTANT]
> Always check the logs after starting to confirm the process is running correctly.

```bash
pm2 logs ml-websocket
pm2 status
```