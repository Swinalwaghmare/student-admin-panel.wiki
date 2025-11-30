# 🖥️ **Frontend Guide**

Follow this guide to run the **Streamlit frontend using Nginx reverse proxy** on your server. 🚀

---

## 🧑‍💻 **1. Switch to root user**

```
sudo su -
```

---

## 📥 **2. Install Git**

```
yum install git -y
```

---

## 📦 **3. Clone the repository**

```
git clone https://github.com/Swinalwaghmare/student-admin-panel.git
```

---

## 📂 **4. Go inside the project folder**

```
cd student-admin-panel
```

---

## 📁 **5. Go inside the frontend folder**

```
cd frontend
```

---

## 🐍 **6. Install Python & Create Virtual Environment**

### Install Python & pip

```
sudo dnf install -y python3-pip
```

### Create virtual environment

```
python3 -m venv venv
```

### Activate the environment

```
source venv/bin/activate
```

### Upgrade pip

```
pip install --upgrade pip
```

### Install the required dependencies

```
pip install -r requirements.txt
```

---

## ⚙️ **7. Create the Frontend systemd Service**

Create the service file:

```
vi /etc/systemd/system/frontend.service
```

Paste the following configuration:
- If you have not created internal load balancer create one or give the `PRIVATE IP:8084` inside the `Environment`

```
[Unit]
Description=Streamlit Frontend Service
After=network.target

[Service]
User=root
WorkingDirectory=/root/student-admin-panel/frontend
ExecStart=/root/student-admin-panel/frontend/venv/bin/python -m streamlit run /root/student-admin-panel/frontend/app.py --server.port=8501 --server.address=0.0.0.0
Environment=API_URL=http://internal-Internal-ALB-524961690.us-east-1.elb.amazonaws.com
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### 🔎 Notes:

* The `API_URL` must be an **internal load balancer URL** pointing to the backend.
* Ensure the backend **target group listens on port 8084**.

---

## 🔄 **8. Manage the Frontend Service**

### Reload systemd daemon

```
systemctl daemon-reload
```

### Enable the frontend service

```
systemctl enable frontend
```

### Start the service

```
systemctl start frontend
```

### Restart if you make config changes

```
systemctl restart frontend
```

### Check the service status

```
systemctl status frontend
```

---

# 🌐 **Nginx Reverse Proxy Setup**

Streamlit runs on **port 8501**, and you should not expose it publicly.
Using **Nginx as a reverse proxy** gives you better security & control.

---

## 📦 **1. Install Nginx**

```
yum install nginx -y
```

---

## 🛠️ **2. Create Nginx configuration file**

Go to nginx config directory and create file:

```
vi /etc/nginx/conf.d/frontend.conf
```

Paste the following:

```
server {
    listen 80;
    listen [::]:80;
    server_name _;

    client_max_body_size 50M;

    location / {
        proxy_pass http://127.0.0.1:8501;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $http_connection;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_read_timeout 86400;
        proxy_send_timeout 86400;
        proxy_buffering off;
        proxy_buffers 16 4k;
    }

    location = /health {
        return 200 'OK';
        add_header Content-Type text/plain;
    }
}
```

---

## ✔️ **3. Test Nginx configuration**

```
sudo nginx -t
```

---

## 🔁 **4. Restart Nginx**

```
sudo systemctl restart nginx
```

---

## 📊 **5. Check Nginx status**

```
sudo systemctl status nginx
```

---

# 🎉 Frontend Setup Completed!

Your Streamlit frontend is now:

✨ Running on a background service \
✨ Accessible through Nginx on port 80 \
✨ Securely connected to backend via Internal Load Balancer

---

