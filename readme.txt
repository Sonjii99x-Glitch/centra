# 💰 PISONET - Centralized Timer & Coin Control System

A fully offline, centralized, coin-operated network access control system using Orange Pi One + Windows clients.

## 📋 Table of Contents

- [Overview](#overview)
- [Hardware Requirements](#hardware-requirements)
- [System Architecture](#system-architecture)
- [Installation Guide](#installation-guide)
  - [Orange Pi Setup](#orange-pi-setup)
  - [Windows Client Setup](#windows-client-setup)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [Troubleshooting](#troubleshooting)

---

## 🎯 Overview

This system transforms a traditional per-PC timer + coin slot setup into a centralized, offline-controlled system:

- **Orange Pi One** acts as the central controller (server + hardware interface)
- **Windows PCs** run lockscreen client apps
- **Shared 12V Coin Slot** with session locking to prevent conflicts
- **Entire system runs offline** over LAN (router/switch)

### Features

✅ Secure PC lock environment  
✅ Shared coin slot with conflict prevention  
✅ Real-time credit handling  
✅ Admin control panel (F10)  
✅ Custom branding + UI  
✅ Sales tracking and logs  
✅ Fully offline LAN architecture  

---

## 🔧 Hardware Requirements

### Orange Pi One
- 1GB RAM minimum
- MicroSD card (8GB+ recommended)
- Ethernet cable
- Power supply (5V/2A)

### Coin Slot
- Standard PISONET 12V coin acceptor
- 12V power supply
- Pulse output (NO/COM terminals)

### Relay Module
- 5V relay module with optocoupler
- Controls coin slot power

### Network
- Router or network switch
- Ethernet cables
- Windows 10 PCs

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         LOCAL NETWORK                            │
│                                                                   │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐  │
│  │  PC #1   │    │  PC #2   │    │  PC #3   │    │  PC #4   │  │
│  │ (Client) │    │ (Client) │    │ (Client) │    │ (Client) │  │
│  └────┬─────┘    └────┬─────┘    └────┬─────┘    └────┬─────┘  │
│       │               │               │               │         │
│       └───────────────┴───────┬───────┴───────────────┘         │
│                               │                                  │
│                        ┌──────┴──────┐                          │
│                        │   Router    │                          │
│                        └──────┬──────┘                          │
│                               │                                  │
│                        ┌──────┴──────┐                          │
│                        │ Orange Pi   │                          │
│                        │  (Server)   │                          │
│                        └──────┬──────┘                          │
│                               │                                  │
│                   ┌───────────┴───────────┐                    │
│                   │                       │                    │
│            ┌──────┴──────┐        ┌───────┴──────┐            │
│            │    Relay    │        │  Coin Slot   │            │
│            │   Module    │        │    (12V)     │            │
│            └─────────────┘        └──────────────┘            │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📥 Installation Guide

### Part 1: Orange Pi Setup

#### Step 1: Flash Armbian OS

1. **Download Armbian** for Orange Pi One:
   - Go to: https://www.armbian.com/orange-pi-one/
   - Download the latest Debian/Ubuntu image

2. **Download Balena Etcher**:
   - Go to: https://etcher.balena.io/
   - Install on your computer

3. **Flash the image**:
   - Insert MicroSD card
   - Open Balena Etcher
   - Select Armbian image
   - Select MicroSD card
   - Click "Flash"

4. **Insert and boot**:
   - Insert MicroSD into Orange Pi One
   - Connect ethernet cable to router
   - Connect power supply

#### Step 2: Find Orange Pi IP Address

Since Orange Pi One has no screen, find the IP via your router:

1. Open browser → Go to `192.168.1.1` (or your router's IP)
2. Login to router admin panel
3. Find "Connected Devices" or "DHCP Clients"
4. Look for "orangepione" or "armbian"
5. Note the IP address (e.g., `192.168.1.105`)

**Alternative**: Use network scanner apps like "Fing" (mobile) or "Advanced IP Scanner" (PC)

#### Step 3: SSH Into Orange Pi

**Using PowerShell/CMD:**
```bash
ssh root@192.168.1.105
```

**Default credentials:**
- Username: `root`
- Password: `1234`

**Or use PuTTY**: Download from https://putty.org

#### Step 4: Initial Setup

```bash
# Update system
apt update && apt upgrade -y

# Install Python and dependencies
apt install python3 python3-pip python3-venv git -y

# Install GPIO library for Orange Pi
apt install python3-rpi.gpio -y

# Set timezone (optional)
dpkg-reconfigure tzdata
```

#### Step 5: Install PISONET Server

```bash
# Create project directory
mkdir -p /opt/pisonet
cd /opt/pisonet

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install Python packages
pip install flask flask-cors
```

#### Step 6: Transfer Files Using FileZilla

1. **Download FileZilla**: https://filezilla-project.org/

2. **Connect to Orange Pi**:
   - Host: `192.168.1.105`
   - Username: `root`
   - Password: `1234`
   - Port: `22`

3. **Upload files**:
   - Navigate to `/opt/pisonet/` on the server
   - Upload `server.py` from `backend/` folder
   - Upload the `dist/` folder contents to `/opt/pisonet/dist/`

4. **Set permissions**:
   ```bash
   chmod +x /opt/pisonet/server.py
   ```

#### Step 7: Create Systemd Service (Auto-Start)

```bash
# Create service file
nano /etc/systemd/system/pisonet.service
```

Paste this content:
```ini
[Unit]
Description=PISONET Server
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/pisonet
ExecStart=/opt/pisonet/venv/bin/python3 /opt/pisonet/server.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Save with `Ctrl+X`, then `Y`, then `Enter`.

Enable and start:
```bash
systemctl daemon-reload
systemctl enable pisonet
systemctl start pisonet
systemctl status pisonet
```

#### Step 8: Hardware Wiring

```
ORANGE PI ONE GPIO PINS:
─────────────────────────
PIN 26 (GPIO 7)  → Coin Slot Pulse Output
PIN 22 (GPIO 3)  → Relay Module IN
PIN 6  (GND)     → Common Ground
PIN 4  (5V)      → Relay Module VCC

COIN SLOT CONNECTIONS:
──────────────────────
Pulse Output → Orange Pi PIN 26
12V+         → Relay NO (Normally Open)
12V-         → Common Ground

RELAY MODULE:
─────────────
IN   → Orange Pi PIN 22
VCC  → Orange Pi PIN 4 (5V)
GND  → Orange Pi PIN 6 (GND)
COM  → Coin Slot 12V+
NO   → Coin Slot Power Supply 12V+
```

⚠️ **Warning**: Always disconnect power before making wiring connections!

---

### Part 2: Windows Client Setup

#### Step 1: Install Python

1. Download Python 3.8+ from https://python.org
2. Run installer
3. ✅ **Check "Add Python to PATH"**
4. Click "Install Now"

#### Step 2: Install Required Packages

Open **Command Prompt as Administrator**:
```bash
pip install PyQt5 requests
```

#### Step 3: Configure Client

1. Copy the `backend/` folder to each PC
2. Edit `config.json`:
```json
{
    "server_ip": "192.168.1.105",
    "server_port": 5000,
    "client_id": "PC1",
    "admin_password": "123",
    "sync_interval": 1
}
```

**Important**: Each PC needs a unique `client_id` (PC1, PC2, PC3, etc.)

#### Step 4: Test the Client

```bash
cd C:\path\to\backend
python client.py
```

#### Step 5: Auto-Start on Boot (Optional)

**Method 1: Startup Folder**
1. Press `Win + R`
2. Type: `shell:startup`
3. Create a shortcut to `run.bat` in the `backend/` folder

**Method 2: Task Scheduler**
1. Open Task Scheduler
2. Create Basic Task
3. Trigger: "When the computer starts"
4. Action: "Start a program"
5. Program: `python.exe`
6. Arguments: `C:\path\to\client.py`

---

## ⚙️ Configuration

### Access Web Dashboard

Open browser and go to:
```
http://192.168.1.105:5000
```

**Default login:**
- Username: `admin`
- Password: `admin`

### Settings Available

| Setting | Description | Default |
|---------|-------------|---------|
| Brand Name | Displayed on lock screen | PISONET |
| Coin Value | Pesos per coin | ₱5 |
| Minutes Per Coin | Time per coin | 10 min |
| Session Timeout | Wait time for coin | 60 sec |
| Free Trial | Free minutes per day | 5 min |

---

## 📡 API Reference

### Base URL
```
http://192.168.1.105:5000/api
```

### Endpoints

#### Start Coin Session
```http
POST /start_coin_session
Content-Type: application/json

{
    "client_id": "PC1"
}
```

**Response (Success):**
```json
{
    "status": "started"
}
```

**Response (Busy):**
```json
{
    "status": "busy",
    "message": "Coin slot is currently busy"
}
```

#### Check Coin Status
```http
GET /coin_status
```

**Response:**
```json
{
    "busy": true,
    "client": "PC1",
    "coins": 2,
    "timeout": 45
}
```

#### Stop Coin Session
```http
POST /stop_coin_session
```

**Response:**
```json
{
    "coins": 2,
    "revenue": 10
}
```

#### Client Heartbeat
```http
POST /heartbeat
Content-Type: application/json

{
    "client_id": "PC1",
    "status": "active",
    "time_remaining": 600
}
```

#### Get All Clients
```http
GET /clients
```

#### Add Time
```http
POST /add_time
Content-Type: application/json

{
    "client_id": "PC1",
    "minutes": 10
}
```

#### Force Unlock
```http
POST /force_unlock
Content-Type: application/json

{
    "client_id": "PC1"
}
```

#### Force Lock
```http
POST /force_lock
Content-Type: application/json

{
    "client_id": "PC1"
}
```

---

## 🔧 Troubleshooting

### Cannot Connect to Orange Pi

1. Check if Orange Pi is powered on (LED lights)
2. Verify ethernet cable connection
3. Try pinging: `ping 192.168.1.105`
4. Check router DHCP client list
5. Re-flash Armbian if SSH not working

### Coin Slot Not Detecting Coins

1. Check GPIO wiring (PIN 26 for pulse)
2. Verify coin slot has 12V power
3. Test GPIO: `gpio readall`
4. Check coin slot DIP switch settings
5. Ensure ground wire is connected

### Client Shows "System Offline"

1. Check if server is running:
   ```bash
   systemctl status pisonet
   ```
2. Verify server IP in client `config.json`
3. Check firewall:
   ```bash
   ufw allow 5000
   ```
4. Test API:
   ```bash
   curl http://localhost:5000/api/coin_status
   ```

### Lock Screen Can Be Bypassed

1. Run client as Administrator
2. Check Windows version compatibility
3. Disable Fast User Switching via Group Policy

### Useful Commands

```bash
# Check server logs
journalctl -u pisonet -f

# Restart server
systemctl restart pisonet

# Check GPIO status
gpio readall

# Check network
ip addr show

# Test API manually
curl http://localhost:5000/api/coin_status
```

---

## 📁 File Structure

```
PISONET/
├── README.md                 # This file
├── index.html               # Dashboard HTML
├── src/                     # Dashboard source code
│   ├── App.tsx
│   ├── components/
│   │   ├── Login.tsx
│   │   ├── Dashboard.tsx
│   │   ├── Sidebar.tsx
│   │   └── pages/
│   │       ├── Overview.tsx
│   │       ├── Clients.tsx
│   │       ├── Sales.tsx
│   │       ├── Settings.tsx
│   │       └── Documentation.tsx
│   └── contexts/
│       ├── AuthContext.tsx
│       └── DataContext.tsx
├── backend/
│   ├── server.py            # Orange Pi Flask server
│   ├── client.py            # Windows lock screen client
│   ├── config.json          # Client configuration
│   └── requirements.txt     # Python dependencies
└── dist/                    # Built dashboard (upload to Orange Pi)
```

---

## 🔐 Security Notes

1. **Change default passwords** after first login
2. **Disable SSH password auth** and use key-based auth
3. **Keep Orange Pi updated**: `apt update && apt upgrade`
4. **Use firewall**: `ufw enable && ufw allow 5000`

---

## 📞 Support

For issues or questions:
1. Check the Troubleshooting section
2. Review server logs: `journalctl -u pisonet -f`
3. Verify all wiring connections
4. Ensure network connectivity

---

## 📄 License

This project is provided as-is for educational and commercial use.

---

## 🙏 Credits

Built for Orange Pi One + Windows 10 clients.
Designed for offline, centralized PISONET operations.
