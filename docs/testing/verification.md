# Verification Checklist

Complete verification guide to ensure your email server is properly configured and ready for production use.

## Overview

This checklist covers all critical aspects of your email server setup. Work through each section to verify everything is working correctly.

## DNS Verification

### A Record

```bash
# Check A record
dig mail.covenlabs.space +short
```

**Expected:** Your server's IP address (e.g., `35.179.234.59`)

- [ ] A record exists
- [ ] Points to correct IP
- [ ] Resolves from external DNS servers

### MX Record

```bash
# Check MX record
dig covenlabs.space MX +short
```

**Expected:** `10 mail.covenlabs.space.`

- [ ] MX record exists
- [ ] Points to mail.covenlabs.space
- [ ] Priority is set (typically 10)
- [ ] Includes trailing dot

### SPF Record

```bash
# Check SPF record
dig covenlabs.space TXT +short | grep spf
```

**Expected:** `"v=spf1 mx ip4:35.179.234.59 ~all"`

- [ ] SPF record exists
- [ ] Includes your server IP
- [ ] Uses mx mechanism
- [ ] Ends with ~all or -all
- [ ] On root domain (not subdomain)

**Verify with online tool:**
```
https://mxtoolbox.com/spf.aspx
Enter: covenlabs.space
```

- [ ] No syntax errors
- [ ] Passes validation
- [ ] Under 10 DNS lookups

### DKIM Record

```bash
# Check DKIM record
dig mail._domainkey.covenlabs.space TXT +short
```

**Expected:** `"v=DKIM1; h=sha256; k=rsa; p=MIIB..."`

- [ ] DKIM record exists
- [ ] Contains public key (p=)
- [ ] Starts with v=DKIM1
- [ ] On mail._domainkey subdomain

**Test DKIM key:**
```bash
sudo opendkim-testkey -d covenlabs.space -s mail -vvv
```

**Expected:** `opendkim-testkey: key OK`

- [ ] DKIM key test passes
- [ ] No DNS errors

### DMARC Record

```bash
# Check DMARC record
dig _dmarc.covenlabs.space TXT +short
```

**Expected:** `"v=DMARC1; p=none; rua=mailto:dmarc@covenlabs.space"`

- [ ] DMARC record exists
- [ ] Starts with v=DMARC1
- [ ] Has policy (p=none, quarantine, or reject)
- [ ] On _dmarc subdomain
- [ ] Includes reporting address (rua=)

### PTR Record (Reverse DNS)

```bash
# Check PTR record
dig -x 35.179.234.59 +short
```

**Expected:** `mail.covenlabs.space.`

- [ ] PTR record exists
- [ ] Points back to mail.covenlabs.space
- [ ] Set in AWS Elastic IP settings

**Alternative check:**
```bash
host 35.179.234.59
```

**Expected:** `59.234.179.35.in-addr.arpa domain name pointer mail.covenlabs.space.`

## Server Configuration

### Hostname

```bash
# Check hostname
hostname
```

**Expected:** `mail.covenlabs.space`

- [ ] Hostname is set correctly
- [ ] FQDN (fully qualified domain name)

```bash
# Check /etc/hostname
cat /etc/hostname
```

- [ ] Contains correct hostname

```bash
# Check /etc/hosts
cat /etc/hosts
```

- [ ] Contains entry: `35.179.234.59 mail.covenlabs.space mail`

### Postfix

```bash
# Check Postfix status
sudo systemctl status postfix
```

- [ ] Postfix is active (running)
- [ ] No errors in status output

```bash
# Check Postfix configuration
postconf -n
```

- [ ] `myhostname = mail.covenlabs.space`
- [ ] `mydomain = covenlabs.space`
- [ ] `myorigin = $mydomain`
- [ ] `inet_interfaces = all`
- [ ] `mydestination` includes hostname and domain
- [ ] SASL authentication enabled
- [ ] TLS/SSL configured

```bash
# Check Postfix is listening
sudo netstat -tlnp | grep master
```

- [ ] Listening on port 25
- [ ] Listening on port 587

### Dovecot

```bash
# Check Dovecot status
sudo systemctl status dovecot
```

- [ ] Dovecot is active (running)
- [ ] No errors in status output

```bash
# Check Dovecot authentication
doveadm auth test mailuser
```

- [ ] Authentication test passes
- [ ] Returns "auth succeeded"

```bash
# Check auth socket
ls -la /var/spool/postfix/private/auth
```

- [ ] Socket exists
- [ ] Owned by postfix:postfix
- [ ] Permissions are 0660

### OpenDKIM

```bash
# Check OpenDKIM status
sudo systemctl status opendkim
```

- [ ] OpenDKIM is active (running)
- [ ] No errors in status output

```bash
# Check OpenDKIM listening
sudo netstat -tlnp | grep 8891
```

- [ ] Listening on port 8891 (localhost)

```bash
# Check DKIM configuration
sudo opendkim-testkey -d covenlabs.space -s mail -vvv
```

- [ ] Key test passes
- [ ] No DNS errors

### SSL/TLS Certificates

```bash
# Check Let's Encrypt certificates
sudo certbot certificates
```

- [ ] Certificate exists for mail.covenlabs.space
- [ ] Not expired
- [ ] Shows renewal date

```bash
# Check Postfix SSL
postconf | grep smtpd_tls_cert_file
```

- [ ] Points to `/etc/letsencrypt/live/mail.covenlabs.space/fullchain.pem`

```bash
# Check Dovecot SSL
doveconf | grep ssl_cert
```

- [ ] Points to `/etc/letsencrypt/live/mail.covenlabs.space/fullchain.pem`

```bash
# Test SSL connection
openssl s_client -connect mail.covenlabs.space:587 -starttls smtp
```

- [ ] Connection succeeds
- [ ] Shows Let's Encrypt certificate
- [ ] `Verify return code: 0 (ok)`

## AWS Configuration

### Security Group

In AWS Console, check Security Group:

- [ ] Port 22 (SSH) - Open to your IP
- [ ] Port 25 (SMTP) - Open to 0.0.0.0/0
- [ ] Port 587 (Submission) - Open to 0.0.0.0/0
- [ ] Port 80 (HTTP) - Open to 0.0.0.0/0 (for Let's Encrypt)
- [ ] Port 443 (HTTPS) - Open to 0.0.0.0/0 (optional)
- [ ] Port 993 (IMAPS) - Open if using IMAP

### Elastic IP

- [ ] Elastic IP allocated
- [ ] Associated with instance
- [ ] PTR record configured

### EC2 Instance

- [ ] Instance is running
- [ ] Instance type appropriate (t2.micro minimum)
- [ ] Storage sufficient
- [ ] No CPU/memory alerts

## Email Sending Test

### Basic Send Test

```bash
# Send test email with swaks
swaks --to your-email@gmail.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword123!' \
      --tls \
      --header "Subject: Email Server Test" \
      --body "This is a test from my new email server"
```

- [ ] Command succeeds
- [ ] Shows "250 2.0.0 Ok: queued"
- [ ] No authentication errors

### Email Delivery Verification

- [ ] Email arrives in inbox (not spam)
- [ ] Arrives within 1-2 minutes
- [ ] Subject and body correct
- [ ] From address shows correctly

### Email Headers Check

In Gmail, open email and click "Show Original":

```
Received-SPF: pass
Authentication-Results:
  spf=pass
  dkim=pass
  dmarc=pass
```

- [ ] SPF shows "pass"
- [ ] DKIM shows "pass"
- [ ] DMARC shows "pass"
- [ ] No "via" or "on behalf of" warnings

## Authentication Verification

### SPF Check

Online tool:
```
https://www.kitterman.com/spf/validate.html
Domain: covenlabs.space
IP: 35.179.234.59
```

- [ ] SPF result: Pass
- [ ] No syntax errors

### DKIM Check

Send email to:
```
https://dkimvalidator.com/
```

- [ ] DKIM signature present
- [ ] DKIM validates
- [ ] Domain matches (d=covenlabs.space)

### DMARC Check

Online tool:
```
https://mxtoolbox.com/DMARC.aspx
Domain: covenlabs.space
```

- [ ] DMARC record found
- [ ] Valid syntax
- [ ] Policy set (p=none, quarantine, or reject)

## Deliverability Tests

### Mail Tester

```
https://www.mail-tester.com/
```

1. Get test email address
2. Send email to it
3. Check score

- [ ] Score 8/10 or higher
- [ ] SPF passes
- [ ] DKIM passes
- [ ] DMARC passes
- [ ] Not on blacklists

### Gmail Deliverability

Send to Gmail address:

- [ ] Arrives in inbox (not spam)
- [ ] Shows authenticated icon (✓)
- [ ] No security warnings

### Outlook/Hotmail Deliverability

Send to Outlook.com address:

- [ ] Arrives in inbox (not spam)
- [ ] No warnings

### Yahoo Deliverability

Send to Yahoo address:

- [ ] Arrives in inbox (not spam)
- [ ] No warnings

## Security Verification

### Firewall

```bash
# Check ufw status (if using)
sudo ufw status
```

- [ ] SSH allowed
- [ ] Mail ports allowed
- [ ] No unnecessary open ports

### SSL/TLS Security

```
https://www.checktls.com/TestReceiver
Server: mail.covenlabs.space:587
```

- [ ] TLS 1.2 or 1.3 supported
- [ ] Strong ciphers only
- [ ] Certificate valid
- [ ] No SSL/TLS errors

### Open Relay Test

```
https://mxtoolbox.com/diagnostic.aspx
```

- [ ] NOT an open relay
- [ ] Authentication required for sending

### Port Security

Test that authentication is required:

```bash
# Try to send without authentication (should fail)
telnet mail.covenlabs.space 25
EHLO test
MAIL FROM:<test@test.com>
RCPT TO:<external@example.com>
```

- [ ] Relay access denied
- [ ] Authentication required

## Logs Verification

### Check for Errors

```bash
# Check Postfix logs
sudo grep -i error /var/log/mail.log | tail -20

# Check Dovecot logs
sudo journalctl -u dovecot -n 50 | grep -i error

# Check OpenDKIM logs
sudo grep opendkim /var/log/syslog | grep -i error | tail -20
```

- [ ] No critical errors
- [ ] No authentication failures
- [ ] No SSL/TLS errors

### Check Successful Deliveries

```bash
# Check sent emails
sudo grep "status=sent" /var/log/mail.log | tail -10
```

- [ ] Shows successful deliveries
- [ ] No "status=deferred" or "status=bounced"

## Performance Verification

### Mail Queue

```bash
# Check mail queue
mailq
```

- [ ] Queue is empty or
- [ ] No stuck messages

### Resource Usage

```bash
# Check system resources
top
```

- [ ] CPU usage normal
- [ ] Memory not exhausted
- [ ] No high load average

```bash
# Check disk space
df -h
```

- [ ] Adequate free space
- [ ] /var not full

## Final Checklist

Before going to production:

### DNS
- [ ] All DNS records configured
- [ ] DNS propagated globally
- [ ] PTR record set

### Services
- [ ] Postfix running
- [ ] Dovecot running
- [ ] OpenDKIM running
- [ ] All services enabled on boot

### Security
- [ ] SSL/TLS configured
- [ ] Strong passwords set
- [ ] Firewall configured
- [ ] Not an open relay

### Authentication
- [ ] SPF passes
- [ ] DKIM passes
- [ ] DMARC passes
- [ ] All three align

### Testing
- [ ] Can send email
- [ ] Email reaches inbox
- [ ] Headers show all pass
- [ ] Mail Tester score 8+

### Monitoring
- [ ] Logs accessible
- [ ] No errors in logs
- [ ] Queue monitoring setup
- [ ] Certificate renewal tested

## Troubleshooting Failed Checks

If any check fails, see:

- [Troubleshooting Guide](../reference/troubleshooting.md)
- [SMTP Testing](smtp-testing.md)
- Specific component documentation

## Documentation

Keep a record of your configuration:

```bash
# Save configuration snapshot
cat > ~/email-server-verification.txt << EOF
Email Server Verification - $(date)
=====================================

Domain: covenlabs.space
Mail Server: mail.covenlabs.space
IP Address: $(curl -s ifconfig.me)

DNS Records:
- A Record: $(dig mail.covenlabs.space +short)
- MX Record: $(dig covenlabs.space MX +short)
- SPF: $(dig covenlabs.space TXT +short | grep spf)
- DKIM: $(dig mail._domainkey.covenlabs.space TXT +short | cut -c1-50)...
- DMARC: $(dig _dmarc.covenlabs.space TXT +short)
- PTR: $(dig -x $(curl -s ifconfig.me) +short)

Services:
- Postfix: $(systemctl is-active postfix)
- Dovecot: $(systemctl is-active dovecot)
- OpenDKIM: $(systemctl is-active opendkim)

SSL Certificate:
$(sudo certbot certificates 2>/dev/null | grep -A3 "Certificate Name")

Last Verified: $(date)
EOF

cat ~/email-server-verification.txt
```

## Next Steps

Once all checks pass:

1. [Mail Tester](mail-tester.md) - Get your deliverability score
2. [Connection Details](../usage/connection-details.md) - Connect your applications
3. [Python Example](../usage/python-example.md) - Send emails from code

!!! success "Verification Complete"
    If all checks pass, your email server is properly configured and ready for production use!
