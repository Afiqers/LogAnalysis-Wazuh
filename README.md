# LogAnalysis-Wazuh
# Wazuh SIEM Lab (Windows + Ubuntu)

## Description

A hands-on cybersecurity lab that simulates a Security Information and Event Management (SIEM) environment using a Windows endpoint and an Ubuntu-based Wazuh server. This project is designed for learning log analysis, threat detection, and blue team fundamentals in a controlled virtual environment.

---

## Objectives

* Deploy a functional SIEM using Wazuh
* Monitor a Windows machine using Wazuh agent
* Collect and analyze logs in real time
* Understand detection workflows and security monitoring
* Build a foundation for blue team and CTF practice

---

## Lab Architecture

```
[ Windows VM ]
   (Wazuh Agent)
        ↓
[ Ubuntu Server ]
 (Wazuh Manager + Dashboard)
```

---

## Environment Setup

### Virtualization

* VMware Workstation Player

### Machines

* **Ubuntu Server** (Wazuh Manager)
* **Windows VM** (Wazuh Agent)

---

## ⚙️ Installation Steps

### 1. Setup Ubuntu Server

* Install Ubuntu Server (no GUI required)
* Enable SSH:

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable ssh
sudo systemctl start ssh
```

---

### 2. Install Wazuh Manager

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash wazuh-install.sh -a
```

---

### 3. Access Dashboard

Open browser on host machine:

```
https://<UBUNTU_IP>
```

---

### 4. Install Windows Agent

* Download Wazuh agent (matching manager version)
* Install on Windows VM

Edit config:

```
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Set manager IP:

```xml
<server>
  <address>UBUNTU_IP</address>
</server>
```

---

### 5. Register Agent

On Ubuntu:

```bash
sudo /var/ossec/bin/manage_agents
```

* Add agent
* Copy generated key

On Windows:

```cmd
manage_agents.exe
```

* Import key

---

### 6. Start Agent

```cmd
net stop WazuhSvc
net start WazuhSvc
```

---

## Troubleshooting

### Agent shows “Never connected”

* Check IP configuration
* Ensure both VMs are on same network (NAT recommended)
* Verify ports 1514 and 1515 are open

### Version mismatch

* Agent version must be **equal or lower** than manager

### Authentication key error

* Recreate agent key
* Ensure no copy-paste corruption

### No network connectivity

```cmd
ping <UBUNTU_IP>
```

---

## Expected Outcome

* Agent status: **Active**
* Logs visible in dashboard
* Real-time monitoring enabled

---

## Future Improvements

* Add more agents (Linux, macOS)
* Integrate attack simulation tools
* Create detection rules
* Practice incident response scenarios

---

## Learning Goals

* SIEM fundamentals
* Log analysis
* Threat detection
* Blue team workflows

---

## 🏁 Status

Work in progress (lab setup and debugging phase)

---

## Contribution

This is a personal learning project, but suggestions and improvements are welcome.

