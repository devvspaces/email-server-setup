# Quick Reference

Quick command reference for managing your email server.

## Service Management

### Check Status

```bash
# Check all services
sudo systemctl status postfix
sudo systemctl status dovecot
sudo systemctl status opendkim

# Check if running
sudo systemctl is-active postfix
sudo systemctl is-active dovecot
sudo systemctl is-active opendkim
```

### Start/Stop/Restart

```bash
# Restart Postfix
sudo systemctl restart postfix

# Restart Dovecot
sudo systemctl restart dovecot

# Restart OpenDKIM
sudo systemctl restart opendkim

# Restart all
sudo systemctl restart postfix dovecot opendkim
```

### Reload Configuration

```bash
# Reload without restarting (preferred)
sudo systemctl reload postfix
sudo systemctl reload dovecot
sudo systemctl reload opendkim
```

### Enable on Boot

```bash
# Enable services to start on boot
sudo systemctl enable postfix
sudo systemctl enable dovecot
sudo systemctl enable opendkim
```

## DNS Checks

### All DNS Records

```bash
# A Record
dig mail.covenlabs.space +short

# MX Record
dig covenlabs.space MX +short

# SPF Record
dig covenlabs.space TXT +short | grep spf

# DKIM Record
dig mail._domainkey.covenlabs.space TXT +short

# DMARC Record
dig _dmarc.covenlabs.space TXT +short

# PTR Record (Reverse DNS)
dig -x 35.179.234.59 +short
```

### Quick DNS Verification

```bash
# Check all at once
echo "=== A Record ===" && dig mail.covenlabs.space +short && \
echo "=== MX Record ===" && dig covenlabs.space MX +short && \
echo "=== SPF ===" && dig covenlabs.space TXT +short | grep spf && \
echo "=== DKIM ===" && dig mail._domainkey.covenlabs.space TXT +short | cut -c1-50 && \
echo "=== DMARC ===" && dig _dmarc.covenlabs.space TXT +short
```

## Log Viewing

### Real-Time Logs

```bash
# Watch all mail activity
sudo tail -f /var/log/mail.log

# Watch Postfix only
sudo journalctl -u postfix -f

# Watch Dovecot only
sudo journalctl -u dovecot -f

# Watch OpenDKIM only
sudo journalctl -u opendkim -f
```

### Recent Logs

```bash
# Last 50 Postfix logs
sudo journalctl -u postfix -n 50

# Last 50 Dovecot logs
sudo journalctl -u dovecot -n 50

# Last 50 OpenDKIM logs
sudo journalctl -u opendkim -n 50
```

### Search Logs

```bash
# Search for errors
sudo grep -i error /var/log/mail.log | tail -20

# Search for authentication failures
sudo grep -i "authentication failed" /var/log/mail.log | tail -20

# Search for DKIM
sudo grep DKIM /var/log/mail.log | tail -20

# Search for specific email
sudo grep "user@example.com" /var/log/mail.log
```

## Mail Queue

### View Queue

```bash
# Show mail queue
mailq

# Or using postqueue
postqueue -p

# Count messages in queue
mailq | grep -c "^[A-F0-9]"
```

### Flush Queue

```bash
# Attempt delivery now
sudo postqueue -f

# Flush specific message
sudo postqueue -i QUEUE_ID
```

### Delete from Queue

```bash
# Delete all mail in queue
sudo postsuper -d ALL

# Delete deferred mail
sudo postsuper -d ALL deferred

# Delete specific message
sudo postsuper -d QUEUE_ID
```

## Testing Commands

### Test SMTP Connection

```bash
# Test port 25
telnet mail.covenlabs.space 25

# Test port 587
telnet mail.covenlabs.space 587

# Test with SSL
openssl s_client -connect mail.covenlabs.space:587 -starttls smtp
```

### Test Authentication

```bash
# Test Dovecot authentication
doveadm auth test mailuser

# Detailed test
doveadm auth test -x service=smtp mailuser password123
```

### Send Test Email

```bash
# Using swaks
swaks --to test@gmail.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword' \
      --tls

# Using mail command
echo "Test body" | mail -s "Test Subject" test@example.com
```

## Configuration Commands

### Postfix

```bash
# View configuration
postconf -n

# View specific setting
postconf myhostname
postconf mynetworks

# Change setting
sudo postconf -e "setting = value"

# Check configuration
sudo postfix check

# Reload after changes
sudo postfix reload
```

### Dovecot

```bash
# View configuration
doveconf -n

# View specific setting
doveconf protocols

# Check configuration
doveconf -n | grep error
```

### OpenDKIM

```bash
# Test DKIM key
sudo opendkim-testkey -d covenlabs.space -s mail -vvv

# Check configuration
sudo opendkim -n
```

## User Management

### Create User

```bash
# Create mail user
sudo useradd -m -s /bin/bash username
sudo passwd username
sudo mkdir -p /home/username/Maildir/{cur,new,tmp}
sudo chown -R username:username /home/username/Maildir
sudo chmod -R 700 /home/username/Maildir

# Test
doveadm auth test username
```

### List Users

```bash
# List all users
ls -la /home/

# List system users
cat /etc/passwd | grep /home
```

### Delete User

```bash
# Delete user and home directory
sudo userdel -r username
```

## SSL Certificate Management

### Check Certificate

```bash
# View certificates
sudo certbot certificates

# Check expiration
sudo certbot certificates | grep "Expiry Date"
```

### Renew Certificate

```bash
# Test renewal (dry run)
sudo certbot renew --dry-run

# Actual renewal
sudo certbot renew

# Force renewal
sudo certbot renew --force-renewal
```

### After Renewal

```bash
# Restart services to use new certificates
sudo systemctl restart postfix dovecot
```

## Network and Ports

### Check Listening Ports

```bash
# All mail ports
sudo netstat -tlnp | grep -E ':(25|587|465|993)'

# Postfix
sudo netstat -tlnp | grep master

# Dovecot
sudo netstat -tlnp | grep dovecot

# OpenDKIM
sudo netstat -tlnp | grep 8891
```

### Test Port Accessibility

```bash
# From local
telnet localhost 587

# From remote
telnet mail.covenlabs.space 587

# Using nc
nc -zv mail.covenlabs.space 587
```

## System Information

### Server Info

```bash
# Hostname
hostname

# IP address
curl -s ifconfig.me

# System uptime
uptime

# Disk usage
df -h

# Memory usage
free -h
```

### Mail Server Info

```bash
# Postfix version
postconf mail_version

# Dovecot version
dovecot --version

# OpenDKIM version
opendkim -V
```

## Firewall (if using ufw)

```bash
# Check status
sudo ufw status verbose

# Allow port
sudo ufw allow 587/tcp

# Remove rule
sudo ufw delete allow 587/tcp

# Reload
sudo ufw reload
```

## File Locations

### Postfix

```bash
# Main config
sudo nano /etc/postfix/main.cf

# Master config
sudo nano /etc/postfix/master.cf

# Aliases
sudo nano /etc/aliases
```

### Dovecot

```bash
# Main config
sudo nano /etc/dovecot/dovecot.conf

# Auth config
sudo nano /etc/dovecot/conf.d/10-auth.conf

# Mail config
sudo nano /etc/dovecot/conf.d/10-mail.conf

# SSL config
sudo nano /etc/dovecot/conf.d/10-ssl.conf
```

### OpenDKIM

```bash
# Main config
sudo nano /etc/opendkim.conf

# Trusted hosts
sudo nano /etc/opendkim/TrustedHosts

# Key table
sudo nano /etc/opendkim/KeyTable

# Signing table
sudo nano /etc/opendkim/SigningTable
```

## Common Tasks

### Add New Domain

```bash
# 1. Update DNS (A, MX, SPF, DKIM, DMARC records)
# 2. Generate DKIM keys
cd /etc/opendkim/keys/
sudo mkdir newdomain.com
cd newdomain.com
sudo opendkim-genkey -b 2048 -d newdomain.com -s mail

# 3. Update OpenDKIM configs
# Add to KeyTable, SigningTable, TrustedHosts

# 4. Restart OpenDKIM
sudo systemctl restart opendkim
```

### Change Server IP

```bash
# 1. Update Elastic IP in AWS
# 2. Update DNS A record
# 3. Update PTR record in AWS
# 4. Update SPF record with new IP
# 5. Verify changes
dig mail.covenlabs.space +short
dig -x NEW_IP +short
```

### Backup Configuration

```bash
# Backup all mail configs
sudo tar -czf mail-server-backup-$(date +%Y%m%d).tar.gz \
  /etc/postfix/ \
  /etc/dovecot/ \
  /etc/opendkim/ \
  /etc/letsencrypt/
```

### Restore Configuration

```bash
# Restore from backup
sudo tar -xzf mail-server-backup-20240101.tar.gz -C /
sudo systemctl restart postfix dovecot opendkim
```

## Troubleshooting Quick Fixes

### Postfix Not Starting

```bash
sudo postfix check
sudo journalctl -u postfix -n 50
sudo systemctl restart postfix
```

### Authentication Failing

```bash
# Check Dovecot
sudo systemctl status dovecot
doveadm auth test mailuser

# Check socket
ls -la /var/spool/postfix/private/auth

# Restart
sudo systemctl restart dovecot postfix
```

### DKIM Not Signing

```bash
# Check OpenDKIM
sudo systemctl status opendkim
sudo opendkim-testkey -d covenlabs.space -s mail -vvv

# Check Postfix milter
postconf | grep milter

# Restart
sudo systemctl restart opendkim postfix
```

### Mail Stuck in Queue

```bash
# View queue
mailq

# Try to deliver
sudo postqueue -f

# Check logs for errors
sudo tail -f /var/log/mail.log
```

## Performance Monitoring

### System Resources

```bash
# CPU and memory
top

# Disk I/O
iostat

# Network
iftop
```

### Mail Statistics

```bash
# Count sent emails today
sudo grep "$(date +%b\ %e)" /var/log/mail.log | grep "status=sent" | wc -l

# Count failed authentications today
sudo grep "$(date +%b\ %e)" /var/log/mail.log | grep "authentication failed" | wc -l

# Most common recipients
sudo grep "to=<" /var/log/mail.log | grep "status=sent" | sed 's/.*to=<\([^>]*\)>.*/\1/' | sort | uniq -c | sort -rn | head -10
```

## Security Checks

### Check for Open Relay

```bash
# Should be denied
telnet mail.covenlabs.space 25
# Try: MAIL FROM:<test@test.com>
#      RCPT TO:<external@example.com>
# Should get: "Relay access denied"
```

### Check Failed Logins

```bash
# Recent authentication failures
sudo grep "authentication failed" /var/log/mail.log | tail -20

# Count failures by IP
sudo grep "authentication failed" /var/log/mail.log | grep -oP '\[\d+\.\d+\.\d+\.\d+\]' | sort | uniq -c | sort -rn
```

### Check SSL/TLS

```bash
# Test SSL
openssl s_client -connect mail.covenlabs.space:587 -starttls smtp

# Should see: Verify return code: 0 (ok)
```

## Emergency Commands

### Stop All Mail

```bash
# Stop accepting mail
sudo systemctl stop postfix

# Start again
sudo systemctl start postfix
```

### Delete All Queued Mail

```bash
# WARNING: Deletes all mail in queue!
sudo postsuper -d ALL
```

### Reset to Default Config

```bash
# Backup current config
sudo cp /etc/postfix/main.cf /etc/postfix/main.cf.backup

# View defaults
postconf -d > /tmp/postfix-defaults.cf

# Restore from backup
sudo cp /etc/postfix/main.cf.backup /etc/postfix/main.cf
```

## Daily Checks

```bash
# Quick health check
echo "=== Services ===" && \
systemctl is-active postfix dovecot opendkim && \
echo "=== Queue ===" && \
mailq && \
echo "=== Recent Errors ===" && \
sudo grep -i error /var/log/mail.log | tail -5 && \
echo "=== Certificate ===" && \
sudo certbot certificates | grep "Expiry Date" && \
echo "=== Done ==="
```

## Useful Aliases

Add to `~/.bashrc`:

```bash
# Mail server aliases
alias maillog='sudo tail -f /var/log/mail.log'
alias mailq='mailq'
alias mailstatus='systemctl status postfix dovecot opendkim'
alias mailrestart='sudo systemctl restart postfix dovecot opendkim'
alias checkcerts='sudo certbot certificates'
alias testmail='swaks --to test@gmail.com --from mailuser@covenlabs.space --server localhost --port 587 --auth LOGIN --auth-user mailuser --tls'
```

## Next Steps

- [Troubleshooting](troubleshooting.md) - Detailed problem solving
- [Important Files](important-files.md) - Configuration file reference
- [Ports Reference](ports.md) - Port information

!!! tip "Bookmark This Page"
    Save this page for quick access to common commands and checks!
