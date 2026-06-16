# Ubuntu Server Security Guide

A complete checklist to secure your Ubuntu server with best practices, preventive measures, and hardening steps.

---

## 1. Initial Server Setup

### Update & Upgrade System

```bash
sudo apt update && sudo apt upgrade -y
```

### Disable Root Login

```bash
sudo passwd -l root
```

---

## 2. Secure SSH Access

### Change Default SSH Port (Optional but Recommended)

```bash
sudo nano /etc/ssh/sshd_config
```

```
Port 2222
```

### Disable Root Login via SSH

```
PermitRootLogin no
```

### Disable Password Authentication (Use SSH Keys Only)

```
PasswordAuthentication no
```

### Enable Public Key Authentication

```
PubkeyAuthentication yes
```

### Restart SSH

```bash
sudo systemctl restart ssh
```

---

## 3. Set up SSH Key Authentication

On your local machine:

```bash
ssh-keygen -t ed25519
ssh-copy-id -p 2222 youruser@your_server_ip
```

```bash
mkdir ~/.ssh/
chmod 700 ~/.ssh  # this is important.
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

---

## 4. Configure Firewall (UFW)

### Install UFW

```bash
sudo apt install ufw
```

### Allow Required Ports

```bash
sudo ufw allow 2222/tcp   # SSH
sudo ufw allow 80/tcp     # HTTP
sudo ufw allow 443/tcp    # HTTPS
```

### Enable Firewall

```bash
sudo ufw enable
sudo ufw status
```

---

## 5. Install Fail2Ban (Prevent Brute Force)

```bash
sudo apt install fail2ban
```

### Basic Configuration

```bash
sudo nano /etc/fail2ban/jail.local
```

Example:

```
[sshd]
enabled = true
port = 2222
maxretry = 5
bantime = 3600
```

### Restart Fail2Ban

```bash
sudo systemctl restart fail2ban
```

---

## 6. Disable Unused Services

Check running services:

```bash
sudo systemctl list-units --type=service
```

Disable unnecessary ones:

```bash
sudo systemctl disable service_name
sudo systemctl stop service_name
```

---

## 7. Automatic Security Updates

```bash
sudo apt install unattended-upgrades
sudo dpkg-reconfigure unattended-upgrades
```

---

## 8. Secure Shared Memory

```bash
sudo nano /etc/fstab
```

Add:

```
tmpfs /run/shm tmpfs defaults,noexec,nosuid 0 0
```

---

## 9. Set Strong Password Policies

```bash
sudo apt install libpam-pwquality
sudo nano /etc/pam.d/common-password
```

Example:

```
password requisite pam_pwquality.so retry=3 minlen=12 ucredit=-1 lcredit=-1 dcredit=-1 ocredit=-1
```

---

## 10. Monitor Logs

### Check Auth Logs

```bash
sudo tail -f /var/log/auth.log
```

### Install Logwatch

```bash
sudo apt install logwatch
```

---

## 11. Disable USB (Optional for VPS/Cloud)

```bash
sudo nano /etc/modprobe.d/blacklist.conf
```

Add:

```
blacklist usb-storage
```

---

## 12. Secure Web Server (If Applicable)

### For Nginx/Apache:

* Disable directory listing
* Use HTTPS (SSL via Let's Encrypt)

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx
```

---

## 13. Install Rootkit Detection

```bash
sudo apt install rkhunter chkrootkit
```

Run scan:

```bash
sudo rkhunter --check
```

---

## 📡 14. Network Security

### Disable IPv6 (Optional)

```bash
sudo nano /etc/sysctl.conf
```

Add:

```
net.ipv6.conf.all.disable_ipv6 = 1
```

Apply:

```bash
sudo sysctl -p
```

---

## 15. Secure Cron Jobs

```bash
sudo chmod 600 /etc/crontab
```

---

## 🧾 16. File Permissions & Ownership

Check important files:

```bash
chmod 600 ~/.ssh/authorized_keys
chmod 700 ~/.ssh
```

---

## 17. Regular Backups

Use tools like:

* rsync
* cron jobs
* cloud backups

Example:

```bash
rsync -avz /important/data user@backup-server:/backup/
```

---

## 18. General Best Practices

* Never expose unnecessary ports
* Keep software updated
* Use minimal packages
* Monitor login attempts
* Use VPN for admin access
* Avoid using default usernames like `admin`

---
