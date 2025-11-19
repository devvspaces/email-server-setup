# Initial Setup

Before installing the mail server components, let's prepare the system.

## Prerequisites Check

Before proceeding, make sure you have completed:

- [x] AWS instance is running and updated
- [x] Hostname is set to `mail.yourdomain.com`
- [x] DNS A and MX records are configured
- [x] SPF record is added
- [x] PTR record is set in AWS
- [x] Security group allows required ports

If any of these are not complete, go back and finish them first.

## System Update

Ensure your system is fully updated:

```bash
# Update package lists
sudo apt update

# Upgrade installed packages
sudo apt upgrade -y

# Reboot if kernel was updated
sudo reboot  # Only if needed
```

## Set Timezone (Optional)

It's helpful to set the correct timezone for log files:

```bash
# List available timezones
timedatectl list-timezones

# Set timezone (example: UTC)
sudo timedatectl set-timezone UTC

# Or set to your local timezone
sudo timedatectl set-timezone America/New_York

# Verify
timedatectl
```

## Install Basic Tools

Install useful tools for mail server management and debugging:

```bash
sudo apt install -y \
    software-properties-common \
    net-tools \
    dnsutils \
    curl \
    wget \
    telnet \
    mailutils \
    vim \
    ufw
```

**What these tools do:**

| Package | Purpose |
|---------|---------|
| `dnsutils` | DNS testing (`dig`, `nslookup`) |
| `net-tools` | Network utilities (`netstat`, `ifconfig`) |
| `telnet` | Testing SMTP connections |
| `mailutils` | Sending test emails from command line |
| `vim` | Text editor (or use `nano`) |
| `ufw` | Firewall management |
| `curl/wget` | HTTP requests and downloads |

## Configure Firewall (Optional)

If you're using `ufw` (Ubuntu's firewall):

```bash
# Check status
sudo ufw status

# If inactive, enable it
sudo ufw enable

# Allow SSH (important - do this first!)
sudo ufw allow 22/tcp

# Allow mail server ports
sudo ufw allow 25/tcp    # SMTP
sudo ufw allow 587/tcp   # Submission
sudo ufw allow 465/tcp   # SMTPS
sudo ufw allow 80/tcp    # HTTP (for Let's Encrypt)
sudo ufw allow 443/tcp   # HTTPS
sudo ufw allow 993/tcp   # IMAPS (optional)

# Check rules
sudo ufw status verbose
```

!!! warning "AWS Security Groups"
    If you're using AWS Security Groups (recommended), you don't need ufw. AWS Security Groups provide firewall protection at the cloud level. You can leave ufw disabled.

## Verify Hostname Configuration

Double-check your hostname is set correctly:

```bash
# Check hostname
hostname

# Should output: mail.covenlabs.space
```

```bash
# Check /etc/hostname
cat /etc/hostname

# Should contain: mail.covenlabs.space
```

```bash
# Check /etc/hosts
cat /etc/hosts

# Should contain a line like:
# 35.179.234.59 mail.covenlabs.space mail
```

If any of these are incorrect, fix them now:

```bash
# Set hostname
sudo hostnamectl set-hostname mail.covenlabs.space

# Edit /etc/hosts
sudo nano /etc/hosts
```

## Verify DNS Resolution

Make sure your server can resolve DNS correctly:

```bash
# Test DNS resolution
dig google.com +short

# Test your own domain
dig covenlabs.space MX +short

# Test your mail hostname
dig mail.covenlabs.space +short
```

All of these should return results. If not, check your server's DNS configuration:

```bash
# Check DNS servers
cat /etc/resolv.conf

# Should contain nameservers like:
# nameserver 8.8.8.8
# nameserver 8.8.4.4
```

## Create Mail Directory Structure

Create directories for mail storage (if not already present):

```bash
# Create mail directory
sudo mkdir -p /var/mail

# Set permissions
sudo chmod 755 /var/mail
```

## Disable IPv6 (Optional)

If you're not using IPv6, you can disable it to simplify configuration:

```bash
# Edit sysctl.conf
sudo nano /etc/sysctl.conf
```

Add these lines at the end:

```
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
```

Apply changes:

```bash
sudo sysctl -p
```

Verify IPv6 is disabled:

```bash
cat /proc/sys/net/ipv6/conf/all/disable_ipv6
# Should output: 1
```

!!! note "IPv6 Note"
    This is optional. If you plan to use IPv6 for email, skip this step and configure IPv6 properly.

## Check for Existing Mail Software

Make sure no other mail server is already installed:

```bash
# Check for Postfix
dpkg -l | grep postfix

# Check for Sendmail
dpkg -l | grep sendmail

# Check for Exim
dpkg -l | grep exim

# Check what's listening on mail ports
sudo netstat -tlnp | grep -E ':(25|587|465|993)'
```

If you see any existing mail software, remove it:

```bash
# Remove Sendmail (if present)
sudo apt remove sendmail -y

# Remove Exim (if present)
sudo apt remove exim4 exim4-base exim4-config exim4-daemon-light -y

# Clean up
sudo apt autoremove -y
```

## Pre-Installation Checklist

Before proceeding to install Postfix, verify:

- [ ] System is updated
- [ ] Hostname is set correctly
- [ ] Basic tools are installed
- [ ] Firewall is configured (if using ufw)
- [ ] DNS resolution works
- [ ] No conflicting mail software is installed
- [ ] All DNS records are configured:
    - [ ] A record (mail.domain → IP)
    - [ ] MX record (domain → mail.domain)
    - [ ] SPF record (TXT)
    - [ ] PTR record (set in AWS)

## System Information

Before continuing, note down your configuration:

```bash
# Create a reference file
cat > ~/mail-server-info.txt << EOF
Mail Server Configuration
========================

Hostname: $(hostname)
IP Address: $(curl -s ifconfig.me)
Domain: covenlabs.space (replace with yours)
Mail Hostname: mail.covenlabs.space (replace with yours)

DNS Records to verify:
- A Record: mail.covenlabs.space
- MX Record: covenlabs.space
- SPF Record: v=spf1 mx ip4:$(curl -s ifconfig.me) ~all
- PTR Record: $(curl -s ifconfig.me) → mail.covenlabs.space

Setup Date: $(date)
EOF

# View the file
cat ~/mail-server-info.txt
```

This file will be useful for reference during installation.

## Next Steps

Your system is now ready for mail server installation. Continue to:

1. [Installing Postfix](postfix.md) - The SMTP server
2. [Installing Dovecot](dovecot.md) - Authentication and IMAP server

## Quick Command Reference

```bash
# Check hostname
hostname

# Check IP
curl ifconfig.me

# Check DNS
dig mail.covenlabs.space +short
dig covenlabs.space MX +short

# Check open ports
sudo netstat -tlnp | grep -E ':(25|587|465)'

# Check running services
sudo systemctl status postfix
sudo systemctl status dovecot

# View system logs
sudo tail -f /var/log/syslog
```
