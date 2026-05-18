# MedGenius Deployment Guide

**Complete instructions for deploying MedGenius in real healthcare environments.**

---

## 📋 Pre-Deployment Checklist

- [ ] Licensed physician available for supervision
- [ ] Informed patient consent process documented
- [ ] Legal liability insurance in place
- [ ] Audit/logging system configured
- [ ] Emergency escalation procedures documented
- [ ] Staff training completed (2-3 hours)
- [ ] Performance validation (>90% accuracy on local cases)
- [ ] Backup power/internet plans established

---

## 🏢 Scenario 1: Rural Clinic Deployment

### Hardware Requirements

**Option A: Raspberry Pi 5 (Recommended for cost)**
```
Cost: $120-150
Specs:
  - 8GB RAM (minimum)
  - 128GB microSD card
  - USB-C power adapter
  - Optional: Solar panel kit (48W, $80-100)
  - Optional: Uninterruptible Power Supply (UPS) ($50-80)
```

**Option B: Mini PC (Better performance)**
```
Cost: $200-300
Specs:
  - Intel N100 or similar (~$250)
  - 16GB RAM
  - 512GB SSD
  - USB power adapter
```

### Installation Steps

#### Step 1: Install Operating System

**For Raspberry Pi 5:**
```bash
# Use Raspberry Pi Imager
# https://www.raspberrypi.com/software/

# Select: Ubuntu Server 24.04 LTS (64-bit)
# This gives Ollama better compatibility
```

**For Mini PC:**
```bash
# Install: Ubuntu Server 24.04 LTS or Windows 11
```

#### Step 2: Install Ollama

**Linux (Raspberry Pi / Mini PC):**
```bash
# Download and run installer
curl https://ollama.ai/install.sh | sh

# Add user to ollama group
sudo usermod -aG ollama $USER
newgrp ollama

# Start Ollama as systemd service
sudo systemctl enable ollama
sudo systemctl start ollama

# Verify
curl http://localhost:11434/api/tags
```

**Windows:**
```powershell
# Download: https://ollama.ai/download/windows
# Run installer
# Ollama will start automatically

# Verify
Invoke-WebRequest http://localhost:11434/api/tags
```

#### Step 3: Pull Gemma 4 Model

```bash
# For Raspberry Pi 5 (8GB) - Use quantized version
ollama pull gemma4:7b-q4    # ~4GB

# For Mini PC (16GB) - Use full precision
ollama pull gemma4:13b      # ~8GB

# Check download
ollama list
```

**Estimated download times:**
- On 4G LTE: 20-40 minutes
- On WiFi (50 Mbps): 10-20 minutes
- On fiber (500 Mbps): 2-5 minutes

#### Step 4: Deploy Web App

**Option A: Simple file server**
```bash
# Copy medgenius_v2.html to /home/ollama/medgenius/
mkdir -p ~/medgenius
cp medgenius_v2.html ~/medgenius/

# Start Python HTTP server
cd ~/medgenius
python3 -m http.server 5500

# Access from browser:
# http://[raspberry-pi-ip]:5500/medgenius_v2.html
```

**Option B: Nginx (production)**
```bash
# Install Nginx
sudo apt update
sudo apt install nginx

# Copy app
sudo cp medgenius_v2.html /var/www/html/index.html

# Configure Nginx (edit /etc/nginx/sites-available/default)
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    
    root /var/www/html;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}

# Enable and restart
sudo systemctl enable nginx
sudo systemctl restart nginx

# Access: http://[device-ip]/
```

### Network Configuration

**For offline-only clinic (no internet):**
```
No network configuration needed.
Ollama runs locally.
Browser on same device accesses app.
```

**For WiFi-enabled clinic (optional data backup):**
```bash
# Configure WiFi (for periodic backups, not required)
sudo nmtui  # Network Manager TUI

# Or edit /etc/netplan/
sudo nano /etc/netplan/01-netcfg.yaml

network:
  version: 2
  wifis:
    wlan0:
      dhcp4: true
      access-points:
        ClinicWiFi:
          password: "password123"
```

### Power & Backup

**Solar Setup (for off-grid clinics):**
```
Hardware needed:
  - 50W solar panel ($80-120)
  - 100W inverter ($50-80)
  - 12V 50Ah lithium battery ($300-500)
  - MPPT charge controller ($100-150)

Total cost: ~$600-850

Setup:
  Solar Panel → Charge Controller → Battery → Inverter → Raspberry Pi
  
Estimated uptime:
  - Sunny day: 8+ hours continuous
  - Rainy day: 2-4 hours with battery
  - Night: Battery only (~3-5 hours)
```

**UPS (Uninterruptible Power Supply):**
```bash
# Install NUT (Network UPS Tools)
sudo apt install nut

# Connect UPS via USB
# Configure auto-shutdown on low battery
sudo nano /etc/nut/nutmon.conf

# Restart NUT
sudo systemctl restart nut-server
```

---

## 🏥 Scenario 2: District Hospital Integration

### Hardware Requirements

```
Server Specifications:
  - CPU: Intel i7 / AMD Ryzen 5 (8+ cores recommended)
  - RAM: 32GB minimum (64GB recommended for multiple concurrent users)
  - Storage: 500GB SSD minimum
  - GPU: NVIDIA RTX 3060+ (optional, ~3x speedup)
  - Network: Gigabit Ethernet connection
  - Power: Redundant UPS (48-72 hour backup)
  
Estimated cost: $1500-3000
```

### Installation Steps

#### Step 1: Server Setup

```bash
# Install Ubuntu Server 24.04 LTS
# Configure static IP
sudo nano /etc/netplan/01-netcfg.yaml

network:
  version: 2
  ethernets:
    eth0:
      addresses:
        - 192.168.1.50/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]

sudo netplan apply
```

#### Step 2: Install Docker (for containerization)

```bash
# Install Docker
sudo apt update
sudo apt install docker.io docker-compose

# Add user to docker group
sudo usermod -aG docker $USER

# Enable Docker service
sudo systemctl enable docker
sudo systemctl start docker
```

#### Step 3: Deploy MedGenius with Docker Compose

**Create docker-compose.yml:**
```yaml
version: '3.8'
services:
  ollama:
    image: ollama/ollama:latest
    container_name: medgenius-ollama
    volumes:
      - ollama_data:/root/.ollama
    ports:
      - "11434:11434"
    environment:
      OLLAMA_HOST: 0.0.0.0:11434
    restart: always
    
  medgenius:
    image: nginx:alpine
    container_name: medgenius-web
    volumes:
      - ./medgenius_v2.html:/usr/share/nginx/html/index.html
      - ./nginx.conf:/etc/nginx/nginx.conf
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      - ollama
    restart: always

volumes:
  ollama_data:
```

**Deploy:**
```bash
# Start services
docker-compose up -d

# Verify
docker-compose logs -f

# Pull model (runs inside container)
docker exec medgenius-ollama ollama pull gemma4:27b
```

#### Step 4: EHR Integration

**Create REST API for EHR integration:**

```python
# /opt/medgenius/api.py
from flask import Flask, request, jsonify
import requests
import json
from datetime import datetime

app = Flask(__name__)
OLLAMA_URL = "http://localhost:11434"

@app.route('/api/consult', methods=['POST'])
def consult():
    """Main consultation endpoint for EHR integration"""
    data = request.json
    
    # Patient data
    patient = data.get('patient', {})
    symptoms = data.get('symptoms', '')
    vitals = data.get('vitals', {})
    
    # Call Ollama/Gemma
    response = requests.post(
        f"{OLLAMA_URL}/api/chat",
        json={
            "model": "gemma4:27b",
            "messages": [{
                "role": "user",
                "content": f"Patient: {patient}\nSymptoms: {symptoms}\nVitals: {vitals}\n\nProvide clinical assessment."
            }]
        }
    )
    
    # Log consultation
    log_entry = {
        "timestamp": datetime.now().isoformat(),
        "patient_id": patient.get('id'),
        "request": data,
        "response": response.json()
    }
    
    with open('/var/log/medgenius/consultations.log', 'a') as f:
        f.write(json.dumps(log_entry) + '\n')
    
    return jsonify(response.json())

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=False)
```

**Run API:**
```bash
# Install Flask
pip install flask requests

# Run service
python /opt/medgenius/api.py &

# EHR calls: POST http://localhost:5000/api/consult
```

#### Step 5: SSL/TLS Setup (for HIPAA compliance)

```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx

# Get free SSL certificate
sudo certbot certonly --standalone -d medgenius.hospital.local

# Configure Nginx
sudo nano /etc/nginx/sites-available/default

server {
    listen 443 ssl http2;
    ssl_certificate /etc/letsencrypt/live/medgenius.hospital.local/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/medgenius.hospital.local/privkey.pem;
    
    root /var/www/html;
    index index.html;
}

# Restart Nginx
sudo systemctl restart nginx
```

---

## 📊 Performance Tuning

### Model Selection by Hardware

| Hardware | Recommended Model | Latency | Cost |
|----------|-------------------|---------|------|
| Raspberry Pi 5 | Gemma 7B Q4 | 5-8s | $150 |
| MacBook M1/M2 | Gemma 13B Q4 | 2-3s | $1500 |
| Mid-range Server | Gemma 27B | 1-2s | $2000 |
| GPU Server (RTX 3090) | Gemma 27B FP32 | <1s | $3000 |

### Optimization Tips

**1. Quantization:**
```bash
# 4-bit quantization (50% memory reduction)
ollama pull gemma4:7b-q4

# 8-bit quantization (25% reduction)
ollama pull gemma4:13b-q8
```

**2. Context Window Optimization:**
```bash
# Edit Ollama config
sudo nano /etc/ollama/config

OLLAMA_NUM_GPU=1      # Use GPU if available
OLLAMA_NUM_THREAD=8   # CPU threads
OLLAMA_MEMORY=8000    # Memory limit (MB)
```

**3. Caching:**
```python
# Browser-side caching for repeated queries
localStorage.setItem('diagnosis_' + hash, result);
```

---

## 🔐 Security & Compliance

### HIPAA Compliance (US)

```
Requirements:
  - Encryption in transit (TLS/SSL)
  - Encryption at rest
  - Access control
  - Audit logging
  - Business Associate Agreement
```

**Implementation:**
```bash
# Enable disk encryption (Linux)
sudo apt install cryptsetup
sudo cryptsetup luksFormat /dev/sda3

# File permissions
chmod 700 /var/log/medgenius/
chown medgenius:medgenius /var/log/medgenius/

# Regular backups
crontab -e
# 0 2 * * * tar -czf /backup/medgenius-$(date +\%Y\%m\%d).tar.gz /var/log/medgenius/
```

### Patient Data Privacy

- **Data Minimization**: Store only essential patient info
- **Retention Policy**: Delete logs after 7 years (legal minimum)
- **Access Control**: Role-based access (physician-only)
- **Audit Trails**: All consultations logged with timestamp

---

## 📞 Support & Troubleshooting

### Common Issues

**Issue: High CPU usage**
```bash
# Monitor
top -p $(pgrep ollama)

# Solution: Reduce model precision
ollama pull gemma4:7b-q4

# Limit threads
OLLAMA_NUM_THREAD=4
```

**Issue: Out of Memory**
```bash
# Check RAM
free -h

# Solution: Enable swap
sudo fallocate -l 16G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

**Issue: Slow response**
```bash
# Check inference time
curl -d '{"model":"gemma4:7b","prompt":"test"}' http://localhost:11434/api/generate

# Solution: Use GPU or smaller model
```

---

## 🎓 Staff Training

### 2-Hour Training Module

**Part 1: System Overview (30 min)**
- What is MedGenius? (Educational AI)
- Limitations and when to escalate
- Emergency detection workflows

**Part 2: Hands-On Usage (60 min)**
- Patient data entry
- Running consultations
- Interpreting confidence scores
- Emergency triage responses

**Part 3: Edge Cases (30 min)**
- System offline scenarios
- Ambiguous diagnoses
- When to escalate to physician

---

**Deployment Complete!** ✅

Your MedGenius instance is now running. Start by testing with sample patients, then gradually integrate into clinical workflows.
