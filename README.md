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
## Learning Goals

* SIEM fundamentals
* Log analysis
* Threat detection
* Blue team workflows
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
<img width="552" height="290" alt="Screenshot 2026-05-08 232826" src="https://github.com/user-attachments/assets/93114779-7a82-4234-a318-b09c672b42f9" />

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

## What i learned from this mini project?

Some of the screenshots of my Wazuh Dashboard
<img width="1838" height="530" alt="Screenshot 2026-05-08 232422" src="https://github.com/user-attachments/assets/3caafc90-4afc-4b5e-aac3-d7c5bcfceeb6" />

<img width="1838" height="866" alt="Screenshot 2026-05-08 232617" src="https://github.com/user-attachments/assets/c0773f40-5d58-4c4c-aef3-38bc3d4a0c7e" />

<img width="1838" height="953" alt="Screenshot 2026-05-08 232629" src="https://github.com/user-attachments/assets/5bca231e-e774-4c0d-869e-d3c9e16e53fd" />

Wazuh logs all of the activities in the Windows. In the 1st picture, you can see that there are some failed attempts to log into the account. I purposely try enter the wrong password to make sure my SIEM is working properly. And other pictures shows important informations about the agent.

---

## Future Improvements

* Integrate attack simulation tools or use my Kali to attack
* Create detection rules
* Practice incident response scenarios

---

## 🏁 Status

Completed

---

## Contribution

This is a personal learning project, but suggestions and improvements are welcome.

