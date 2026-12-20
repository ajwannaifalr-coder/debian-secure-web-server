# debian-secure-web-server
# Secure Debian Web Server

A Debian Linux web server built on a VirtualBox VM and hardened with a firewall and brute-force protection.

## What I did
- Installed Debian on VirtualBox
- Configured users and sudo privileges
- Installed and configured Nginx
- Enabled UFW firewall (ports 22 and 80 only)
- Installed Fail2ban to protect SSH

## Commands used
```
sudo apt update && sudo apt upgrade -y
sudo apt install nginx ufw fail2ban -y
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw enable
sudo systemctl enable --now fail2ban
```

## Screenshots
(see below)
![Website](website.png)
![Firewall](ufw.png)
![Fail2ban](fail2ban.png)

## Skills
Linux, Debian, Nginx, UFW, Fail2ban, Server Hardening
