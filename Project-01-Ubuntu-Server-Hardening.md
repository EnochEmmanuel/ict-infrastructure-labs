# Project 01: Headless Ubuntu Server Deployment, Firewall Hardening & Automated Health Monitoring

## Executive Summary
This project demonstrates end-to-end Linux system administration, network security hardening, remote SSH management, automated infrastructure monitoring, and incident recovery. Using Oracle VirtualBox, a headless Ubuntu Server 26.04.1 LTS virtual machine (`ict-lab-node01`) was provisioned on external storage, secured with a host-based firewall (UFW), managed remotely via NAT SSH port forwarding from Windows PowerShell, monitored using a custom Python health-logging script, and tested against simulated background service downtime.

---

## 1. Objective
* Deploy a lightweight, production-style headless Linux server in a virtualized environment.
* Configure secure remote administration via OpenSSH and enforce least-privilege firewall rules using UFW.
* Automate routine ICT hardware and storage diagnostics (CPU load and disk capacity) using Python 3.
* Validate Linux `systemd` service troubleshooting and incident recovery workflows.

---

## 2. Environment & Tools
* **Hypervisor:** Oracle VirtualBox (VM storage hosted on external HDD `F:\VirtualBox-VMs`)
* **Operating System:** Ubuntu Server 26.04.1 LTS (Headless CLI, Kernel `7.0.0-30-generic`)
* **Networking & Remote Access:** OpenSSH Server, NAT Adapter with Port Forwarding (`127.0.0.1:2222 -> 22`), Windows PowerShell SSH Client
* **Security & Automation:** UFW (Uncomplicated Firewall), Python 3 (`shutil`, `os`, `datetime`), `systemd` (`systemctl`), `iproute2`

---

## 3. Implementation & Verification

### Step 1: Virtual Machine Provisioning
Provisioned a dedicated virtual machine (`Lab01-Ubuntu-Server`) configured with 2,048 MB (2 GB) RAM, 2 virtual CPU cores, and a 20 GB dynamically allocated virtual hard disk, mounting the official Ubuntu Server 26.04.1 LTS ISO (`ubuntu-26.04.1-live-server-amd64_2.iso`) for a manual CLI installation.

<img width="602" height="313" alt="01-vm-summary" src="https://github.com/user-attachments/assets/25869712-602f-459f-95a7-c5c1ef850437" />



---

### Step 2: Network Interface & Kernel Verification
Completed a manual CLI installation of Ubuntu Server 26.04.1 LTS (`ict-lab-node01`) with OpenSSH enabled. Logged into the headless server (`ictadmin@ict-lab-node01`) and verified network interface assignment (`enp0s3` receiving `10.0.2.15/24` via DHCP), system hostname, and Linux kernel architecture using `ip -br a`, `hostname`, and `uname -a`.

<img width="602" height="395" alt="02-network-verification" src="https://github.com/user-attachments/assets/14daa536-e248-4932-bf36-064678901caf" />


---

### Step 3: NAT Port Forwarding & Remote SSH Administration
Configured VirtualBox NAT port forwarding (`TCP Host Port 2222 -> Guest Port 22`) and established an authenticated remote SSH session from Windows PowerShell (`ssh -p 2222 ictadmin@127.0.0.1`).

<img width="602" height="334" alt="03-ssh-remote-login" src="https://github.com/user-attachments/assets/f14aaea3-e7ec-4391-9413-2305605d5e7f" />


---

### Step 4: Host Firewall Hardening & Python Health Monitoring
Enabled Uncomplicated Firewall (UFW) to enforce a default-deny incoming traffic policy while permitting OpenSSH connections. Authored `health_check.py` using Python's native `shutil`, `os`, and `datetime` libraries to record timestamped CPU load averages and disk capacity (`CPU Load: 0.00 | Disk Free: 4 GB / 9 GB`) into `server_health.log`.

```python
import shutil, os, datetime

total, used, free = shutil.disk_usage("/")
load = os.getloadavg()[0]
now = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")

report = f"[{now}] CPU Load: {load:.2f} | Disk Free: {free // (2**30)} GB / {total // (2**30)} GB\n"
print(report)
with open("server_health.log", "a") as f:
    f.write(report)
```

<img width="601" height="346" alt="04-ufw-and-python-log" src="https://github.com/user-attachments/assets/5fcd50bf-80f8-41e6-a6fc-34d4818ae998" />


---

### Step 5: Service Fault Simulation & Incident Recovery
Simulated an unexpected background service outage by stopping the `cron` scheduling daemon (`sudo systemctl stop cron`), verified the `inactive (dead)` state in `systemd` logs, restored service availability (`sudo systemctl start cron`), and confirmed `active (running)` status before performing a clean shutdown (`sudo shutdown now`).

<img width="601" height="249" alt="05-service-recovery" src="https://github.com/user-attachments/assets/35f08755-f58a-4b64-a47c-9e5a1be94ed1" />


---

## 4. Key Engineering Takeaways
* **Zero-Dependency Automation:** Developed a lightweight system health monitor using only built-in Python standard libraries, avoiding external package bloat on minimal server builds.
* **Defense-in-Depth Access Control:** Combined VirtualBox NAT port forwarding with host-level UFW firewall rules to restrict exposed network ports.
* **Operational Resilience:** Demonstrated structured fault diagnosis, log auditing, and rapid recovery of critical Linux background services using `systemd`.

