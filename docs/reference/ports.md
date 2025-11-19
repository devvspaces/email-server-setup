# Port Reference

Complete reference guide for all ports used by your email server.

## Port Overview

### Quick Reference Table

| Port | Protocol | Service | Encryption | Purpose | Required |
|------|----------|---------|------------|---------|----------|
| **25** | SMTP | Postfix | None/STARTTLS | Server-to-server email | Yes |
| **587** | Submission | Postfix | STARTTLS | **Client-to-server (recommended)** | **Yes** |
| 465 | SMTPS | Postfix | SSL/TLS | Legacy client-to-server | Optional |
| 143 | IMAP | Dovecot | None/STARTTLS | Email retrieval (plain) | Optional |
| 993 | IMAPS | Dovecot | SSL/TLS | Email retrieval (secure) | Optional |
| 110 | POP3 | Dovecot | None/STARTTLS | Email retrieval (plain) | Optional |
| 995 | POP3S | Dovecot | SSL/TLS | Email retrieval (secure) | Optional |
| 80 | HTTP | - | None | Let's Encrypt validation | Yes |
| 443 | HTTPS | - | SSL/TLS | HTTPS (if webmail) | Optional |
| 8891 | Milter | OpenDKIM | None | DKIM signing (localhost only) | Yes |

## SMTP Ports (Postfix)

### Port 25 - SMTP

**Purpose:** Server-to-server email delivery

**Protocol:** SMTP (Simple Mail Transfer Protocol)

**Encryption:**
- None by default
- STARTTLS optional

**Direction:**
- **Inbound:** Other mail servers connecting to you
- **Outbound:** Your server connecting to other mail servers

**Who Uses It:**
- Gmail servers sending email to you
- Your server sending email to other servers
- NOT for email clients (use port 587)

**AWS Security Group:**
```
Type: Custom TCP
Port: 25
Source: 0.0.0.0/0
Description: SMTP - Server to server
```

**Test:**
```bash
telnet mail.covenlabs.space 25
```

!!! warning "AWS Throttling"
    AWS may throttle or block port 25 by default to prevent spam. You may need to request removal of this restriction from AWS Support.

### Port 587 - Submission (Recommended)

**Purpose:** Email submission from clients (apps, email programs)

**Protocol:** SMTP Submission

**Encryption:**
- STARTTLS (required)
- Starts unencrypted, upgrades to TLS

**Direction:** Inbound (clients connecting to you)

**Who Uses It:**
- Your applications
- Email clients (Outlook, Thunderbird, etc.)
- Any authenticated sender

**Why Use This:**
- ✓ Modern standard
- ✓ Requires authentication
- ✓ Not throttled by ISPs/AWS
- ✓ Widely supported
- ✓ Encrypted communication

**AWS Security Group:**
```
Type: Custom TCP
Port: 587
Source: 0.0.0.0/0
Description: SMTP Submission - Client to server
```

**Test:**
```bash
telnet mail.covenlabs.space 587
# Then: EHLO test
# Should see STARTTLS in response
```

**Use in Applications:**
```python
# Python
server = smtplib.SMTP('mail.covenlabs.space', 587)
server.starttls()
server.login('mailuser', 'password')
```

### Port 465 - SMTPS (Legacy)

**Purpose:** Email submission with implicit SSL/TLS

**Protocol:** SMTPS (SMTP over SSL)

**Encryption:**
- SSL/TLS from start
- No STARTTLS needed

**Direction:** Inbound (clients connecting to you)

**Status:** Legacy but still supported

**When to Use:**
- Older email clients that don't support STARTTLS
- Some applications specifically require port 465
- Preference for implicit SSL

**AWS Security Group:**
```
Type: Custom TCP
Port: 465
Source: 0.0.0.0/0
Description: SMTPS - Legacy secure submission
```

**Test:**
```bash
openssl s_client -connect mail.covenlabs.space:465
```

!!! note "587 vs 465"
    Port 587 with STARTTLS is the modern standard. Use port 465 only if you have a specific requirement for it.

## IMAP Ports (Dovecot)

### Port 143 - IMAP

**Purpose:** Email retrieval (unencrypted)

**Protocol:** IMAP (Internet Message Access Protocol)

**Encryption:**
- None by default
- STARTTLS optional

**Direction:** Inbound (clients connecting to you)

**When Needed:**
- If you want to retrieve emails via IMAP
- For email clients (Thunderbird, Apple Mail, etc.)
- NOT needed for SMTP-only setup

**AWS Security Group:**
```
Type: Custom TCP
Port: 143
Source: 0.0.0.0/0 (or restrict to your IPs)
Description: IMAP
```

**Test:**
```bash
telnet mail.covenlabs.space 143
```

### Port 993 - IMAPS

**Purpose:** Secure email retrieval

**Protocol:** IMAP over SSL/TLS

**Encryption:** SSL/TLS from start

**Direction:** Inbound (clients connecting to you)

**When Needed:**
- Secure email retrieval
- Recommended over port 143
- For email clients

**AWS Security Group:**
```
Type: Custom TCP
Port: 993
Source: 0.0.0.0/0 (or restrict to your IPs)
Description: IMAPS - Secure IMAP
```

**Test:**
```bash
openssl s_client -connect mail.covenlabs.space:993
```

!!! tip "SMTP-Only Setup"
    If you're only sending emails (not receiving/retrieving), you don't need IMAP ports open.

## POP3 Ports (Dovecot)

### Port 110 - POP3

**Purpose:** Email retrieval (downloads to client)

**Protocol:** POP3 (Post Office Protocol)

**Encryption:** None by default

**Direction:** Inbound

**Status:** Legacy, rarely used today

**When Needed:**
- Older email clients that don't support IMAP
- Preference for POP3 over IMAP

**AWS Security Group:**
```
Type: Custom TCP
Port: 110
Source: 0.0.0.0/0
Description: POP3
```

### Port 995 - POP3S

**Purpose:** Secure email retrieval via POP3

**Protocol:** POP3 over SSL/TLS

**Encryption:** SSL/TLS from start

**Direction:** Inbound

**When Needed:**
- Secure POP3 access
- Alternative to IMAP

**AWS Security Group:**
```
Type: Custom TCP
Port: 995
Source: 0.0.0.0/0
Description: POP3S - Secure POP3
```

!!! note "IMAP vs POP3"
    IMAP is recommended over POP3 for modern email access. IMAP leaves messages on the server, POP3 typically downloads and deletes them.

## HTTP/HTTPS Ports

### Port 80 - HTTP

**Purpose:** Let's Encrypt certificate validation

**Protocol:** HTTP

**Encryption:** None

**Direction:** Inbound

**When Needed:**
- Required for Let's Encrypt certificate issuance
- Required for certificate renewal
- Can be closed after getting certificate (not recommended)

**AWS Security Group:**
```
Type: HTTP
Port: 80
Source: 0.0.0.0/0
Description: HTTP - For Let's Encrypt
```

**Test:**
```bash
curl -I http://mail.covenlabs.space
```

### Port 443 - HTTPS

**Purpose:** HTTPS access (webmail, admin panels)

**Protocol:** HTTPS

**Encryption:** SSL/TLS

**Direction:** Inbound

**When Needed:**
- If hosting webmail (Roundcube, etc.)
- If hosting admin panel
- Not needed for SMTP-only setup

**AWS Security Group:**
```
Type: HTTPS
Port: 443
Source: 0.0.0.0/0
Description: HTTPS
```

## Internal Ports

### Port 8891 - OpenDKIM

**Purpose:** DKIM signing via milter protocol

**Protocol:** Milter

**Encryption:** None (localhost only)

**Direction:** Internal only

**Binding:**
```
127.0.0.1:8891 (localhost only)
```

**Not accessible from internet**

**Check:**
```bash
sudo netstat -tlnp | grep 8891
# Should show: 127.0.0.1:8891
```

**Test:**
```bash
# Only works from server itself
telnet localhost 8891
```

!!! danger "Security"
    This port should ONLY listen on localhost (127.0.0.1), never 0.0.0.0. Check with `netstat` command above.

## Port Configuration

### Check Which Ports Are Open

```bash
# Check all listening ports
sudo netstat -tlnp

# Check specific mail ports
sudo netstat -tlnp | grep -E ':(25|587|465|993)'

# Check what's using a port
sudo lsof -i :587
```

### Test Port Connectivity

#### From Server (Local)

```bash
# Test SMTP
telnet localhost 25
telnet localhost 587

# Test IMAP
telnet localhost 993

# Test OpenDKIM (internal)
telnet localhost 8891
```

#### From External

```bash
# Test from your local computer
telnet mail.covenlabs.space 587

# Or use nc (netcat)
nc -zv mail.covenlabs.space 587

# Test SSL ports
openssl s_client -connect mail.covenlabs.space:465
openssl s_client -connect mail.covenlabs.space:993
```

#### Online Port Checker

```
https://www.yougetsignal.com/tools/open-ports/

Enter:
- Host: mail.covenlabs.space
- Port: 587
```

## AWS Security Group Configuration

### Minimal Configuration (SMTP Only)

For sending emails only:

```
SSH         22    TCP   Your IP         SSH access
SMTP        25    TCP   0.0.0.0/0       Server-to-server
Submission  587   TCP   0.0.0.0/0       Client to server
HTTP        80    TCP   0.0.0.0/0       Let's Encrypt
```

### Full Configuration (With IMAP)

For sending and receiving:

```
SSH         22    TCP   Your IP         SSH access
SMTP        25    TCP   0.0.0.0/0       Server-to-server
Submission  587   TCP   0.0.0.0/0       Client to server
SMTPS       465   TCP   0.0.0.0/0       Legacy submission
HTTP        80    TCP   0.0.0.0/0       Let's Encrypt
HTTPS       443   TCP   0.0.0.0/0       Web interface (optional)
IMAPS       993   TCP   0.0.0.0/0       Secure IMAP
```

## Firewall Configuration (ufw)

If using `ufw` firewall on Ubuntu:

```bash
# Allow SSH (important!)
sudo ufw allow 22/tcp

# Allow SMTP ports
sudo ufw allow 25/tcp
sudo ufw allow 587/tcp
sudo ufw allow 465/tcp

# Allow HTTP/HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Allow IMAP (if needed)
sudo ufw allow 993/tcp

# Enable firewall
sudo ufw enable

# Check status
sudo ufw status verbose
```

!!! warning "AWS Security Groups vs ufw"
    If using AWS Security Groups, you typically don't need `ufw`. AWS Security Groups provide cloud-level firewall protection.

## Port Usage by Service

### Postfix (SMTP)

**Listens on:**
- Port 25 (SMTP)
- Port 587 (Submission)
- Port 465 (SMTPS) - if configured

**Check:**
```bash
sudo netstat -tlnp | grep master
```

### Dovecot (IMAP/POP3)

**Listens on:**
- Port 143 (IMAP)
- Port 993 (IMAPS)
- Port 110 (POP3) - if enabled
- Port 995 (POP3S) - if enabled

**Check:**
```bash
sudo netstat -tlnp | grep dovecot
```

### OpenDKIM

**Listens on:**
- Port 8891 (localhost only)

**Check:**
```bash
sudo netstat -tlnp | grep opendkim
```

## Common Port Issues

### Port Already in Use

**Error:** `Address already in use`

**Diagnosis:**
```bash
# Find what's using the port
sudo lsof -i :587

# Or
sudo netstat -tlnp | grep :587
```

**Solution:**
```bash
# Stop conflicting service
sudo systemctl stop conflicting-service

# Or kill the process
sudo kill -9 PID
```

### Port Not Accessible

**Error:** `Connection refused` or `Connection timeout`

**Diagnosis:**
```bash
# Check if service is listening
sudo netstat -tlnp | grep :587

# Check firewall
sudo ufw status

# Test locally
telnet localhost 587

# Test externally
telnet mail.covenlabs.space 587
```

**Solutions:**
1. Start the service: `sudo systemctl start postfix`
2. Open in AWS Security Group
3. Open in firewall: `sudo ufw allow 587/tcp`

### SSL Ports Not Working

**Error:** SSL handshake failed

**Diagnosis:**
```bash
# Test SSL connection
openssl s_client -connect mail.covenlabs.space:993

# Check certificate
sudo certbot certificates
```

**Solution:**
- Ensure SSL certificates are valid
- Check certificate paths in configuration
- Restart services after updating certificates

## Port Security Best Practices

1. **Only open needed ports** - Don't open IMAP if you're only sending email
2. **Use AWS Security Groups** - Preferred over local firewall
3. **Restrict SSH** - Limit port 22 to your IP
4. **Keep HTTP open** - Needed for Let's Encrypt renewal
5. **Use encrypted ports** - Prefer 587, 993, 995 over unencrypted versions
6. **Monitor access** - Check logs for unusual connections
7. **Regular audits** - Review open ports periodically

## Quick Port Tests

### Test All Mail Ports

```bash
#!/bin/bash
echo "Testing mail ports..."

echo -n "Port 25 (SMTP): "
nc -zv -w2 mail.covenlabs.space 25 2>&1 | grep -q succeeded && echo "✓ Open" || echo "✗ Closed"

echo -n "Port 587 (Submission): "
nc -zv -w2 mail.covenlabs.space 587 2>&1 | grep -q succeeded && echo "✓ Open" || echo "✗ Closed"

echo -n "Port 993 (IMAPS): "
nc -zv -w2 mail.covenlabs.space 993 2>&1 | grep -q succeeded && echo "✓ Open" || echo "✗ Closed"

echo "Done"
```

## Summary

### For SMTP-Only Setup (Sending Email)

**Required Ports:**
- 25 (incoming, server-to-server)
- 587 (outgoing, client-to-server)
- 80 (Let's Encrypt)

### For Full Mail Server (Send + Receive)

**Required Ports:**
- 25 (SMTP)
- 587 (Submission)
- 80 (Let's Encrypt)
- 993 (IMAPS)

### Never Expose to Internet

- 8891 (OpenDKIM) - localhost only

## Next Steps

- [Quick Reference](quick-reference.md) - Common commands
- [Troubleshooting](troubleshooting.md) - Fix port issues
- [Important Files](important-files.md) - Configuration files

!!! tip "Port 587 is King"
    For client-to-server email sending, always use port 587 with STARTTLS. It's the modern standard and works everywhere.
