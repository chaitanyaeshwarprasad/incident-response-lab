## 🐧 Linux Investigation Checklist

Run these commands in your Linux Terminal to find the attacker's traces:

### Step 1: Check for Secret Users (Backdoor Accounts)
* **Goal**: Find new user accounts created by the hacker.
* **Command**:
  ```bash
  cat /etc/passwd | tail -n 5
  ```
* **🔍 Red Flag**: An unfamiliar user named `support-agent`.
* **Check admin rights**: Run `grep "sudo" /etc/group`. If `support-agent` is listed, they have full admin access.

---

### Step 2: Check SSH Keys (Password Bypass)
* **Goal**: See if the attacker added a digital key to log in without a password.
* **Command**:
  ```bash
  cat ~/.ssh/authorized_keys
  ```
* **🔍 Red Flag**: A line starting with `ssh-rsa` and ending with `simulated-attacker@c2-server`.

---

### Step 3: Check for Open Backdoors (Listening Sockets)
* **Goal**: Locate programs waiting for incoming connections.
* **Command**:
  ```bash
  sudo ss -tulpn | grep 4444
  ```
* **🔍 Red Flag**: A process (like `nc` or `python3`) listening on port `4444`.

---

### Step 4: Check Automated Schedules (Cron Jobs)
* **Goal**: Find scripts scheduled to run automatically every minute.
* **Command**:
  ```bash
  cat /etc/cron.d/sysmaintenance
  ```
* **🔍 Red Flag**: A line that runs `* * * * * root /dev/shm/.sysupdate.sh`.
* **Check the script**: Run `cat /dev/shm/.sysupdate.sh` to read the hidden script running out of memory.

---

### Step 5: Check Background Services (Systemd)
* **Goal**: Locate new system services registered to keep malware alive.
* **Command**:
  ```bash
  cat /etc/systemd/system/sysmaintenance.service
  ```
* **🔍 Red Flag**: A service configuration designed to automatically restart the script `/dev/shm/.sysupdate.sh`.

---

### Step 6: Read Web Logs (Initial Compromise)
* **Goal**: Find how the attacker gained entry via the web server.
* **Command**:
  ```bash
  cat /var/log/nginx/access.log | grep cmd.php
  ```
* **🔍 Red Flag**: Logs showing requests to `/uploads/cmd.php` with command queries like `cmd=whoami` and `cmd=nc -lvnp 4444...`.

---

## 🛠️ Linux Manual Cleanup (How to Fix / Stop Them)

If you want to manually stop and clear the compromise artifacts on Linux without running the simulation script, run these commands in your Terminal as **sudo/root**:

### 1. Delete the Backdoor User Account
Remove the hacker's account and delete their home folder:
```bash
sudo userdel -r support-agent
```

### 2. Remove the Backdoor SSH Key
Delete the attacker's key line from your authorized keys file:
```bash
sed -i '/simulated-attacker/d' ~/.ssh/authorized_keys
```
*(This automatically searches for the attacker's email ID and deletes that specific line).*

### 3. Kill the Backdoor Connection (Stop Port 4444)
Use the Process ID (PID) you found in **Step 3** of the Linux checklist to stop the listening script:
```bash
sudo kill -9 <PID>
```
*(Replace `<PID>` with the actual process ID number, e.g., `sudo kill -9 14552`)*

### 4. Delete the Scheduled Cron Job
Remove the auto-run cron script:
```bash
sudo rm -f /etc/cron.d/sysmaintenance
sudo rm -f /dev/shm/.sysupdate.sh
```

### 5. Remove the Background Systemd Service
Stop the background service, disable it, and delete the service configuration:
```bash
sudo systemctl stop sysmaintenance.service
sudo systemctl disable sysmaintenance.service
sudo rm -f /etc/systemd/system/sysmaintenance.service
sudo systemctl daemon-reload
```

### 6. Clean the Web Access Logs
Remove Nginx log files containing the attack traces:
```bash
sudo rm -f /var/log/nginx/access.log
```

---

* **On Linux** (Terminal):
  ```bash
  sudo ./linux_compromise_sim.sh cleanup
  ```

---

## 👤 Author / About Me

This lab is created and maintained by **Chaitanya Eshwar Prasad**. Feel free to connect, collaborate, or follow my work across these platforms:

* **Website**: [chaitanyaeshwarprasad.com](https://chaitanyaeshwarprasad.com)
* **GitHub**: [github.com/chaitanyaeshwarprasad](https://github.com/chaitanyaeshwarprasad)
* **LinkedIn**: [linkedin.com/in/chaitanya-eshwar-prasad](https://linkedin.com/in/chaitanya-eshwar-prasad)
* **YouTube**: [youtube.com/@chaitanya.eshwar.prasad](https://www.youtube.com/@chaitanya.eshwar.prasad)
* **Instagram**: [instagram.com/acep.tech.in.telugu](https://instagram.com/acep.tech.in.telugu)
* **YesWeHack**: [yeswehack.com/hunters/chaitanya-eshwar-prasad](https://yeswehack.com/hunters/chaitanya-eshwar-prasad)
