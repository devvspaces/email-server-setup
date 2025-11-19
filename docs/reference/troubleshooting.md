# Troubleshooting Guide

Comprehensive troubleshooting guide for common email server issues.

## Diagnostic Approach

When encountering issues:

1. **Check service status** - Is the service running?
2. **Review logs** - What errors are shown?
3. **Test connectivity** - Can you connect to the service?
4. **Verify configuration** - Are settings correct?
5. **Check DNS** - Are records resolving properly?

## Service Issues

### Postfix Won't Start

**Symptoms:**
- `systemctl status postfix` shows failed
- Can't connect to port 25 or 587

**Diagnosis:**

```bash
# Check status
sudo systemctl status postfix

# Check logs
sudo journalctl -u postfix -n 50

# Test configuration
sudo postfix check
```

**Common Causes and Solutions:**

**1. Configuration Error**
```bash
# Check for syntax errors
sudo postfix check

# Common issues:
# - Typos in main.cf
# - Missing or incorrect paths
# - Invalid parameter values

# Fix errors and restart
sudo systemctl restart postfix
```

**2. Port Already in Use**
```bash
# Check what's using port 25
sudo lsof -i :25

# If another service is using it:
sudo systemctl stop sendmail  # or exim4
sudo systemctl restart postfix
```

**3. Permission Issues**
```bash
# Fix Postfix permissions
sudo postfix set-permissions
sudo postfix check
sudo systemctl restart postfix
```

### Dovecot Won't Start

**Symptoms:**
- `systemctl status dovecot` shows failed
- Authentication not working

**Diagnosis:**

```bash
# Check status
sudo systemctl status dovecot

# Check logs
sudo journalctl -u dovecot -n 50

# Test configuration
doveconf -n
```

**Common Causes:**

**1. Configuration Error**
```bash
# Check configuration
doveconf -n | grep error

# Common issues:
# - SSL certificate paths wrong
# - auth socket path incorrect
# - Protocol errors

# Fix and restart
sudo systemctl restart dovecot
```

**2. SSL Certificate Issues**
```bash
# Check certificate paths in config
doveconf | grep ssl_cert
doveconf | grep ssl_key

# Verify files exist
ls -la /etc/letsencrypt/live/mail.covenlabs.space/

# Fix paths in /etc/dovecot/conf.d/10-ssl.conf
sudo systemctl restart dovecot
```

**3. Port Conflict**
```bash
# Check if something else is using ports
sudo lsof -i :993
sudo lsof -i :143

# Stop conflicting service
sudo systemctl restart dovecot
```

### OpenDKIM Won't Start

**Symptoms:**
- `systemctl status opendkim` shows failed
- Emails sent without DKIM signature

**Diagnosis:**

```bash
# Check status
sudo systemctl status opendkim

# Check logs
sudo journalctl -u opendkim -n 50

# Test configuration
sudo opendkim -n
```

**Common Causes:**

**1. Invalid Key or Configuration**
```bash
# Check key exists
ls -la /etc/opendkim/keys/covenlabs.space/mail.private

# Test key
sudo opendkim-testkey -d covenlabs.space -s mail -vvv

# Check permissions
sudo chown -R opendkim:opendkim /etc/opendkim
sudo chmod 600 /etc/opendkim/keys/*/mail.private
sudo systemctl restart opendkim
```

**2. Configuration File Errors**
```bash
# Check tables exist
ls -la /etc/opendkim/TrustedHosts
ls -la /etc/opendkim/KeyTable
ls -la /etc/opendkim/SigningTable

# Verify syntax
sudo opendkim -n

# Fix errors and restart
sudo systemctl restart opendkim
```

## Connection Issues

### Can't Connect to Server

**Symptoms:**
- Connection refused
- Connection timeout
- Can't telnet to port 587

**Diagnosis:**

```bash
# Test from server itself
telnet localhost 587

# Test from external
telnet mail.covenlabs.space 587

# Check if Postfix is listening
sudo netstat -tlnp | grep 587
```

**Solutions:**

**1. Firewall Blocking**

Check AWS Security Group:
- Port 25: 0.0.0.0/0
- Port 587: 0.0.0.0/0
- Port 465: 0.0.0.0/0 (if used)

Check local firewall (if using ufw):
```bash
sudo ufw status
sudo ufw allow 587/tcp
sudo ufw reload
```

**2. Postfix Not Running**
```bash
sudo systemctl status postfix
sudo systemctl restart postfix
```

**3. Wrong Hostname**
```bash
# Check DNS resolves to correct IP
dig mail.covenlabs.space +short

# Should match server IP
curl -s ifconfig.me
```

### Connection Timeout

**Symptoms:**
- Connection hangs
- Times out after 30-60 seconds

**Causes:**
- AWS Security Group not configured
- ISP blocking port 25
- Network firewall

**Solutions:**

**Port 25 Blocked by ISP:**
- Use port 587 instead (submission port)
- Port 587 is rarely blocked

**AWS Security Group:**
- Verify all mail ports are open
- Ensure rules allow 0.0.0.0/0

## Authentication Issues

### Authentication Failed

**Symptoms:**
- Error: `535 5.7.8 Error: authentication failed`
- Can't send email
- Password rejected

**Diagnosis:**

```bash
# Test authentication
doveadm auth test mailuser

# Test with password
doveadm auth test -x service=smtp mailuser password123

# Check logs
sudo grep "authentication failed" /var/log/mail.log | tail -20
```

**Common Causes:**

**1. Wrong Username/Password**
```bash
# Reset password
sudo passwd mailuser

# Test again
doveadm auth test mailuser
```

**2. Dovecot Not Running**
```bash
sudo systemctl status dovecot
sudo systemctl restart dovecot
```

**3. Auth Socket Not Working**
```bash
# Check socket exists
ls -la /var/spool/postfix/private/auth

# Should show:
# srw-rw---- 1 postfix postfix 0 ... /var/spool/postfix/private/auth

# If missing, check Dovecot config
sudo nano /etc/dovecot/conf.d/10-master.conf
# Verify unix_listener path is correct

sudo systemctl restart dovecot postfix
```

**4. Postfix Not Configured for SASL**
```bash
# Check Postfix SASL settings
postconf | grep sasl

# Should show:
# smtpd_sasl_type = dovecot
# smtpd_sasl_path = private/auth
# smtpd_sasl_auth_enable = yes

# If not, add to /etc/postfix/main.cf
sudo systemctl reload postfix
```

### Relay Access Denied

**Symptoms:**
- Error: `554 5.7.1 Relay access denied`
- Can't send to external addresses

**Cause:** Not authenticated

**Solution:**

Ensure your application:
1. Connects to port 587 (not 25)
2. Enables STARTTLS
3. Provides username/password
4. Authentication succeeds before sending

```python
# Python example
server = smtplib.SMTP('mail.covenlabs.space', 587)
server.starttls()  # Enable TLS
server.login('mailuser', 'password')  # Authenticate
server.send_message(msg)
```

## Email Delivery Issues

### Emails Not Being Delivered

**Symptoms:**
- Email accepted but never arrives
- Recipient doesn't receive email
- No error message

**Diagnosis:**

```bash
# Check mail queue
mailq

# Check logs for delivery attempts
sudo grep "to=<recipient@example.com>" /var/log/mail.log | tail -20

# Look for status
sudo grep "status=sent\|status=deferred\|status=bounced" /var/log/mail.log | tail -20
```

**Common Scenarios:**

**1. Mail Stuck in Queue**
```bash
# View queue
mailq

# Try to flush (deliver now)
sudo postqueue -f

# If still stuck, check logs for error
sudo tail -f /var/log/mail.log
```

**2. Port 25 Blocked (Outbound)**
```bash
# Test if you can reach Gmail's MX
telnet gmail-smtp-in.l.google.com 25

# If connection refused:
# - AWS may be blocking port 25
# - Request removal of port 25 restriction from AWS
# - Or use external SMTP relay
```

**3. IP Blacklisted**
```bash
# Check blacklists
# https://mxtoolbox.com/blacklists.aspx
# Enter your IP: 35.179.234.59

# If blacklisted:
# - Request delisting from each blacklist
# - Investigate why you were listed
# - Ensure you're not sending spam
```

### Emails Go to Spam

**Symptoms:**
- Emails delivered to spam folder
- Low deliverability
- Marked as suspicious

**Diagnosis:**

```bash
# Check SPF
dig covenlabs.space TXT +short | grep spf

# Check DKIM
dig mail._domainkey.covenlabs.space TXT +short

# Check DMARC
dig _dmarc.covenlabs.space TXT +short

# Check PTR
dig -x 35.179.234.59 +short

# Send test and check headers
# In Gmail: Show Original → Check authentication results
```

**Solutions:**

**1. SPF Not Configured or Failing**
```bash
# Verify SPF
dig covenlabs.space TXT +short | grep spf

# Should include your IP
# v=spf1 mx ip4:35.179.234.59 ~all

# If wrong, update DNS record
```

**2. DKIM Not Signing**
```bash
# Check OpenDKIM running
sudo systemctl status opendkim

# Test DKIM key
sudo opendkim-testkey -d covenlabs.space -s mail -vvv

# Check logs for signing
sudo grep DKIM /var/log/mail.log | tail -10

# Restart if needed
sudo systemctl restart opendkim postfix
```

**3. DMARC Failing**
```bash
# Check DMARC record
dig _dmarc.covenlabs.space TXT +short

# Should exist:
# "v=DMARC1; p=none; rua=mailto:dmarc@covenlabs.space"
```

**4. No Reverse DNS (PTR)**
```bash
# Check PTR
dig -x YOUR_IP +short

# Should show: mail.covenlabs.space

# If not, set in AWS Elastic IP settings
```

**5. Poor Content**
- Avoid spam trigger words
- Include unsubscribe link
- Valid From address
- Balanced text-to-image ratio

## SSL/TLS Issues

### SSL Certificate Errors

**Symptoms:**
- Certificate verify failed
- Self-signed certificate
- Certificate expired

**Diagnosis:**

```bash
# Test SSL
openssl s_client -connect mail.covenlabs.space:587 -starttls smtp

# Look for:
# - Verify return code: 0 (ok)
# - Certificate details

# Check certificates
sudo certbot certificates
```

**Solutions:**

**1. Using Self-Signed Certificate**
```bash
# Get Let's Encrypt certificate
sudo certbot certonly --standalone -d mail.covenlabs.space

# Update Postfix
sudo nano /etc/postfix/main.cf
# smtpd_tls_cert_file=/etc/letsencrypt/live/mail.covenlabs.space/fullchain.pem
# smtpd_tls_key_file=/etc/letsencrypt/live/mail.covenlabs.space/privkey.pem

# Update Dovecot
sudo nano /etc/dovecot/conf.d/10-ssl.conf
# ssl_cert = </etc/letsencrypt/live/mail.covenlabs.space/fullchain.pem
# ssl_key = </etc/letsencrypt/live/mail.covenlabs.space/privkey.pem

# Restart
sudo systemctl restart postfix dovecot
```

**2. Certificate Expired**
```bash
# Renew certificate
sudo certbot renew

# Restart services
sudo systemctl restart postfix dovecot
```

**3. Wrong Certificate File**
```bash
# Use fullchain.pem NOT cert.pem
# fullchain.pem includes intermediate certificates

# Check config
postconf | grep smtpd_tls_cert_file
# Should point to fullchain.pem

# Fix if needed
sudo postconf -e "smtpd_tls_cert_file=/etc/letsencrypt/live/mail.covenlabs.space/fullchain.pem"
sudo systemctl reload postfix
```

## DNS Issues

### DNS Records Not Resolving

**Symptoms:**
- `dig` returns nothing
- DNS lookup failed
- Records not found

**Diagnosis:**

```bash
# Test each record
dig mail.covenlabs.space +short
dig covenlabs.space MX +short
dig covenlabs.space TXT +short | grep spf
dig mail._domainkey.covenlabs.space TXT +short
dig _dmarc.covenlabs.space TXT +short
```

**Solutions:**

**1. Wait for Propagation**
- DNS changes can take 5-30 minutes
- Sometimes up to 24 hours globally
- Test with different DNS servers:

```bash
# Google DNS
dig @8.8.8.8 mail.covenlabs.space +short

# Cloudflare DNS
dig @1.1.1.1 mail.covenlabs.space +short
```

**2. Wrong Host Field**

Common mistakes:
- SPF: Host should be `@` not `mail`
- DKIM: Host should be `mail._domainkey` not `mail._domainkey.covenlabs.space`
- DMARC: Host should be `_dmarc` not `_dmarc.covenlabs.space`

**3. Record Not Saved**
- Verify record was actually saved in DNS panel
- Check for errors in DNS provider UI

## DKIM Issues

### DKIM Not Signing Emails

**Symptoms:**
- No DKIM-Signature header in emails
- DKIM test fails
- mail-tester.com shows DKIM fail

**Diagnosis:**

```bash
# Check OpenDKIM running
sudo systemctl status opendkim

# Check logs
sudo grep DKIM /var/log/mail.log | tail -20

# Test key
sudo opendkim-testkey -d covenlabs.space -s mail -vvv
```

**Solutions:**

**1. OpenDKIM Not Running**
```bash
sudo systemctl restart opendkim
sudo systemctl status opendkim
```

**2. Postfix Not Connected to OpenDKIM**
```bash
# Check milter settings
postconf | grep milter

# Should show:
# smtpd_milters = inet:localhost:8891
# non_smtpd_milters = inet:localhost:8891

# If not:
sudo nano /etc/postfix/main.cf
# Add milter settings
sudo systemctl reload postfix
```

**3. DKIM Key DNS Not Published**
```bash
# Test DNS
sudo opendkim-testkey -d covenlabs.space -s mail -vvv

# If fails:
# - Check DNS record exists
# - Wait for propagation
# - Verify public key matches DNS record
```

**4. Wrong Permissions**
```bash
# Fix permissions
sudo chown -R opendkim:opendkim /etc/opendkim
sudo chmod 600 /etc/opendkim/keys/*/mail.private
sudo chmod 700 /etc/opendkim/keys/*
sudo systemctl restart opendkim
```

## Performance Issues

### Server Running Slow

**Diagnosis:**

```bash
# Check CPU/memory
top

# Check disk
df -h
iostat

# Check mail queue
mailq
```

**Solutions:**

**1. Large Mail Queue**
```bash
# Count messages
mailq | grep -c "^[A-F0-9]"

# If many messages, flush queue
sudo postqueue -f

# Or delete old deferred messages
sudo postsuper -d ALL deferred
```

**2. High CPU Usage**
```bash
# Check what's using CPU
top

# If postfix processes are high:
# - May be under attack (spam attempts)
# - Implement rate limiting in /etc/postfix/main.cf
```

**3. Disk Full**
```bash
# Check disk space
df -h

# If /var is full:
# - Clean old logs
sudo journalctl --vacuum-time=7d

# - Clean mail queue
sudo postsuper -d ALL deferred

# - Rotate logs
sudo logrotate -f /etc/logrotate.conf
```

## Common Error Messages

### "Connection refused"
- Service not running → Start service
- Firewall blocking → Open ports
- Wrong hostname/port → Check connection details

### "Authentication failed"
- Wrong password → Reset password
- Dovecot not running → Start Dovecot
- Auth socket missing → Check Dovecot config

### "Relay access denied"
- Not authenticated → Enable auth in client
- Using port 25 → Use port 587
- Auth not enabled → Check Postfix config

### "Certificate verify failed"
- Self-signed cert → Get Let's Encrypt cert
- Wrong cert file → Use fullchain.pem
- Cert expired → Renew certificate

### "Temporary lookup failure"
- DNS issue → Check DNS records
- Network problem → Check connectivity
- Timeout → Increase timeout in config

## Getting Help

### Collect Information

When seeking help, provide:

```bash
# System info
uname -a
cat /etc/os-release

# Service status
systemctl status postfix dovecot opendkim

# Recent logs
sudo journalctl -u postfix -n 50
sudo journalctl -u dovecot -n 50
sudo journalctl -u opendkim -n 50

# Configuration
postconf -n
doveconf -n

# DNS records
dig mail.covenlabs.space +short
dig covenlabs.space MX +short
dig mail._domainkey.covenlabs.space TXT +short

# Error message (exact text)
```

### Support Resources

- **Postfix**: http://www.postfix.org/docs.html
- **Dovecot**: https://doc.dovecot.org/
- **OpenDKIM**: http://www.opendkim.org/docs.html
- **Stack Overflow**: Tag questions with `postfix`, `dovecot`, `opendkim`

## Prevention

### Regular Maintenance

```bash
# Weekly:
- Check disk space: `df -h`
- Check mail queue: `mailq`
- Review logs for errors: `sudo grep error /var/log/mail.log`
- Verify services running: `systemctl status postfix dovecot opendkim`

# Monthly:
- Update packages: `sudo apt update && sudo apt upgrade`
- Review user accounts
- Check certificate expiration: `sudo certbot certificates`
- Test email delivery: Send test emails
- Check Mail-Tester score

# Quarterly:
- Review DNS records
- Audit user accounts
- Review and update documentation
- Test backup/restore procedures
```

## Next Steps

- [Quick Reference](quick-reference.md) - Common commands
- [Important Files](important-files.md) - Configuration files
- [Ports Reference](ports.md) - Port information

!!! tip "Can't Find Your Issue?"
    If your specific problem isn't covered here, check the logs first (`/var/log/mail.log`), then search for the exact error message online.
