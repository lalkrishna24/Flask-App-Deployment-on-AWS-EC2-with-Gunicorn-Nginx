# 🚀 Flask App Deployment on AWS EC2 with Gunicorn & Nginx

> **Production-grade Python Flask application deployed on AWS EC2 using Gunicorn as the WSGI server and Nginx as a reverse proxy — the same architecture used in real-world cloud deployments.**

---

## 📌 Overview

This project demonstrates how to deploy a **Python Flask application** on **AWS EC2 (Amazon Linux 2023)** using a proper production stack instead of the built-in Flask development server.

### Architecture Flow

![Flask App Deployment Architecture](https://raw.githubusercontent.com/lalkrishna24/njnnl/4229dfa090051f33846902d118844b2189d790f4/1772038946112.jpeg)

> User Browser → Internet → **Nginx** (Port 80) → **Gunicorn** (Port 5000) → **Flask App** → Response back to User

---

## 🧰 Tech Stack

| Component | Role |
|---|---|
| **AWS EC2** | Cloud server (Amazon Linux 2023) |
| **Python 3** | Programming language |
| **Flask** | Web framework |
| **Gunicorn** | WSGI production server |
| **Nginx** | Reverse proxy (handles public traffic) |
| **systemctl** | Linux service manager |

---

## ✅ What I Built

- Launched an **Amazon Linux 2023** EC2 instance
- Configured **Security Groups** to allow HTTP (port 80) and SSH (port 22)
- Connected to the instance securely using **SSH key pair**
- Developed a **Flask web application** (`app.py`)
- Installed and configured **Gunicorn** as the WSGI server on port 5000
- Set up **Nginx** as a reverse proxy forwarding traffic from port 80 → 5000
- Enabled Nginx to start on boot using `systemctl`
- Verified live public access via the **EC2 Public IP** in a browser

---

## 📁 Project Structure

```
flask-ec2-deployment/
│
├── README.md
├── app.py                        # Flask application
├── requirements.txt              # Python dependencies
│
├── nginx/
│   └── flask.conf                # Nginx reverse proxy config
│
└── screenshots/
    ├── 1772038946112.jpeg        # Architecture diagram
    ├── 1772038934054.jpeg        # nginx.conf in nano editor
    ├── 1772038935721.jpeg        # Gunicorn running on EC2
    └── 1772038928252.jpeg        # Live app in browser
```

---

## 🔧 Step-by-Step Implementation

### Step 1 — Launch EC2 & Connect

```bash
# Launch Amazon Linux 2023 t2.micro in ap-south-1
# Security Group: Allow port 22 (SSH) and port 80 (HTTP)

# Connect via SSH
ssh -i "your-key.pem" ec2-user@<your-ec2-public-ip>
```

---

### Step 2 — Install Dependencies

```bash
# Update system packages
sudo yum update -y

# Install Python3 and pip
sudo yum install python3 python3-pip -y

# Install Flask and Gunicorn
pip3 install flask gunicorn
```

---

### Step 3 — Create the Flask App

```python
# app.py
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return '<h1>Hello from Flask on EC2 🚀</h1>'

if __name__ == '__main__':
    app.run()
```

---

### Step 4 — Install & Configure Nginx

```bash
# Install Nginx
sudo yum install nginx -y

# Start and enable Nginx
sudo systemctl start nginx
sudo systemctl enable nginx
```

**Screenshot — Nginx installation and Gunicorn startup:**

![Nginx install and Gunicorn running](https://raw.githubusercontent.com/lalkrishna24/njnnl/4229dfa090051f33846902d118844b2189d790f4/1772038935721.jpeg)

---

### Step 5 — Configure Nginx as Reverse Proxy

```bash
# Create a new Nginx config for Flask
sudo nano /etc/nginx/conf.d/flask.conf
```

Paste the following configuration:

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://localhost:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

**Screenshot — `/etc/nginx/nginx.conf` open in nano editor:**

![Nginx configuration file](https://raw.githubusercontent.com/lalkrishna24/njnnl/4229dfa090051f33846902d118844b2189d790f4/1772038934054.jpeg)

```bash
# Test Nginx configuration
sudo nginx -t
# nginx: configuration file /etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /etc/nginx/nginx.conf test is successful

# Restart Nginx to apply config
sudo systemctl restart nginx
```

---

### Step 6 — Run Flask App with Gunicorn

```bash
# Navigate to the Flask app directory
cd ~/flask

# Start Gunicorn on port 5000
gunicorn --bind 0.0.0.0:5000 app:app

# Output:
# [INFO] Starting gunicorn 23.0.0
# [INFO] Listening at: http://0.0.0.0:5000
# [INFO] Using worker: sync
# [INFO] Booting worker with pid: 27030
```

---

### Step 7 — Verify Live Access

Open browser and navigate to:
```
http://13.201.127.250
```

**Screenshot — Flask app live in browser via EC2 Public IP:**

![Flask app live in browser](https://raw.githubusercontent.com/lalkrishna24/njnnl/4229dfa090051f33846902d118844b2189d790f4/1772038928252.jpeg)

> ✅ **"Hello from Flask on EC2 🚀"** — Flask app is live and running through Nginx + Gunicorn!

---

## ⚙️ How It Works

```
┌─────────┐       ┌──────────────┐       ┌─────────────────────────────────────┐
│  User   │──────▶│   Internet   │──────▶│         EC2 Instance                │
│ Browser │       │              │       │                                     │
└─────────┘       └──────────────┘       │  ┌────────────┐    ┌────────────┐  │
                                         │  │   Nginx    │───▶│ Gunicorn   │  │
     Request: http://13.201.127.250      │  │  Port 80   │    │ Port 5000  │  │
                                         │  └────────────┘    └─────┬──────┘  │
                                         │                          │          │
                                         │                    ┌─────▼──────┐  │
                                         │                    │ Flask App  │  │
                                         │                    │  (app.py)  │  │
                                         │                    └────────────┘  │
                                         └─────────────────────────────────────┘
```

1. User sends HTTP request to the EC2 Public IP address
2. **Nginx** receives the request on port 80 and forwards it to `localhost:5000`
3. **Gunicorn** receives the forwarded request and passes it to the Flask app
4. **Flask** processes the request and returns a response
5. **Nginx** serves the response back to the user

---

## 🛡️ Security Group Configuration

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | My IP |
| HTTP | TCP | 80 | 0.0.0.0/0 |
| Custom TCP | TCP | 5000 | My IP (for testing only) |

> ⚠️ Port 5000 should only be open temporarily for testing. In production, all traffic should flow through Nginx on port 80.

---

## 💡 Why Gunicorn + Nginx Instead of Flask Dev Server?

| Feature | Flask Dev Server | Gunicorn + Nginx |
|---|---|---|
| Concurrent requests | ❌ Single-threaded | ✅ Multi-worker |
| Static file serving | ❌ Slow | ✅ Fast (Nginx handles it) |
| Security | ❌ Not production-safe | ✅ Nginx acts as a shield |
| SSL/HTTPS support | ❌ Manual | ✅ Easy with Nginx |
| Process management | ❌ Crashes stay down | ✅ Can use systemd to auto-restart |
| Production-ready | ❌ | ✅ |

---

## 🔧 Useful Commands

```bash
# Check Nginx status
sudo systemctl status nginx

# Start / Stop / Restart Nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx

# Test Nginx config syntax
sudo nginx -t

# View Nginx error logs
sudo tail -f /var/log/nginx/error.log

# View Nginx access logs
sudo tail -f /var/log/nginx/access.log

# Run Gunicorn with multiple workers
gunicorn --bind 0.0.0.0:5000 --workers 3 app:app

# Run Gunicorn in background (daemon mode)
gunicorn --bind 0.0.0.0:5000 --daemon app:app

# Check if port 5000 is in use
sudo ss -tlnp | grep 5000
```

---

## 💡 Key Learnings

- **Flask dev server is NOT for production** — it's single-threaded, has no process management, and exposes internal errors
- **Gunicorn** is a Python WSGI HTTP server that spawns multiple worker processes to handle concurrent requests
- **Nginx as reverse proxy** adds a security layer, handles static files efficiently, manages SSL termination, and load-balances between workers
- **`systemctl enable nginx`** creates a symlink so Nginx auto-starts on reboot — critical for production uptime
- **`nginx -t`** is essential before restarting — it catches configuration syntax errors and prevents downtime
- **Security Groups** in AWS act as stateful firewalls — always follow least privilege (only open ports you need)
- **Port 80 → 5000 proxy** means users never directly hit the Gunicorn server — all traffic goes through Nginx

---

## 🔗 References

- [Flask Documentation](https://flask.palletsprojects.com/)
- [Gunicorn Documentation](https://gunicorn.org/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [AWS EC2 User Guide](https://docs.aws.amazon.com/ec2/)
- [Deploy Flask on Linux – DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-serve-flask-applications-with-gunicorn-and-nginx-on-ubuntu)

---

## 🏷️ Tags

`AWS` `EC2` `Flask` `Python` `Gunicorn` `Nginx` `DevOps` `Cloud Deployment` `WSGI` `Reverse Proxy` `Amazon Linux 2023` `Web Deployment` `ap-south-1` `Hands-On` `Production Deployment`

---

> 🌐 *Deployed and tested on a live AWS EC2 instance in the Asia Pacific (Mumbai) region — `http://13.201.127.250`*
