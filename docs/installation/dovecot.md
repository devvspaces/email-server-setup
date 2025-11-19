# Installing Dovecot

Dovecot is an IMAP and POP3 server that provides authentication for Postfix and allows email clients to access mailboxes.

## What is Dovecot?

In our email server setup, Dovecot serves two critical functions:

1. **Authentication Server** - Verifies usernames and passwords for SMTP
2. **IMAP Server** - Allows email clients to retrieve emails (optional for SMTP-only setup)

Even if you only need to send emails, Dovecot is required for SMTP authentication.

## Installation

Install Dovecot core and IMAP components:

```bash
# Update package lists
sudo apt update

# Install Dovecot
sudo apt install -y dovecot-core dovecot-imapd
```

### Verify Installation

```bash
# Check Dovecot version
dovecot --version

# Output: 2.3.x (Ubuntu)
```

```bash
# Check Dovecot status
sudo systemctl status dovecot

# Should show: active (running)
```

## Configure Dovecot for Authentication

Dovecot will provide SASL authentication for Postfix.

### 1. Configure Authentication Mechanisms

Edit the authentication configuration:

```bash
sudo nano /etc/dovecot/conf.d/10-auth.conf
```

Find and modify these lines:

```bash
# Enable plain and login authentication
auth_mechanisms = plain login

# Disable plain auth over non-SSL (we'll use SSL)
disable_plaintext_auth = yes
```

!!! warning "Plaintext Authentication"
    We set `disable_plaintext_auth = yes` to require SSL/TLS. After configuring SSL certificates, this will enforce encrypted authentication.

### 2. Configure Mail Location

Edit the mail configuration:

```bash
sudo nano /etc/dovecot/conf.d/10-mail.conf
```

Find and set:

```bash
# Mail location (Maildir format)
mail_location = maildir:~/Maildir

# Mail user/group
mail_privileged_group = mail

# Set the mail_location
mail_home = /home/%u
```

### 3. Configure Master Process

Edit the master configuration:

```bash
sudo nano /etc/dovecot/conf.d/10-master.conf
```

Find the `service auth` section and modify it:

```bash
service auth {
  # Postfix smtp-auth
  unix_listener /var/spool/postfix/private/auth {
    mode = 0660
    user = postfix
    group = postfix
  }

  # Auth process is run as this user.
  user = dovecot
}
```

This creates a socket that Postfix can use for authentication.

### 4. Configure SSL

Edit the SSL configuration:

```bash
sudo nano /etc/dovecot/conf.d/10-ssl.conf
```

For now, set:

```bash
# SSL/TLS support: yes, no, required
ssl = yes

# SSL certificate paths (will be updated with Let's Encrypt later)
ssl_cert = </etc/ssl/certs/ssl-cert-snakeoil.pem
ssl_key = </etc/ssl/private/ssl-cert-snakeoil.key

# SSL protocols
ssl_min_protocol = TLSv1.2

# SSL cipher preferences
ssl_cipher_list = ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!3DES:!MD5:!PSK

# Prefer server cipher order
ssl_prefer_server_ciphers = yes
```

!!! note "Temporary SSL Certificates"
    We're using self-signed certificates for now. These will be replaced with Let's Encrypt certificates in the SSL/TLS section.

## Create Mail User

Create a system user for sending/receiving email:

```bash
# Create mail user
sudo useradd -m -s /bin/bash mailuser

# Set a strong password
sudo passwd mailuser

# Example password: YourStrongPassword123!
```

!!! tip "Password Security"
    Use a strong, unique password. This will be used by your applications to authenticate with the SMTP server.

### Create Maildir Structure

```bash
# Create Maildir for the user
sudo mkdir -p /home/mailuser/Maildir/{cur,new,tmp}

# Set ownership
sudo chown -R mailuser:mailuser /home/mailuser/Maildir

# Set permissions
sudo chmod -R 700 /home/mailuser/Maildir
```

## Test Dovecot Authentication

Test that Dovecot can authenticate users:

```bash
# Test authentication (replace with your password)
doveadm auth test mailuser

# Or use this more detailed test
doveadm auth test -x service=smtp mailuser YourStrongPassword123!
```

**Expected output:**
```
passdb: mailuser auth succeeded
extra fields:
  user=mailuser
```

If you see "auth succeeded", Dovecot authentication is working!

## Configure Postfix to Use Dovecot

Ensure Postfix is configured to use Dovecot SASL (this should already be done from Postfix installation):

```bash
# Verify these lines are in /etc/postfix/main.cf
sudo grep -E 'smtpd_sasl' /etc/postfix/main.cf
```

Should show:
```
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
```

If not, add them:

```bash
sudo nano /etc/postfix/main.cf
```

Add:
```bash
# SMTP Authentication
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
smtpd_sasl_security_options = noanonymous
smtpd_sasl_local_domain = $myhostname
broken_sasl_auth_clients = yes
```

## Restart Services

Apply all configuration changes:

```bash
# Restart Dovecot
sudo systemctl restart dovecot

# Restart Postfix
sudo systemctl restart postfix

# Check status
sudo systemctl status dovecot
sudo systemctl status postfix
```

## Verify Configuration

### 1. Check Dovecot is Running

```bash
# Check service status
sudo systemctl status dovecot

# Should show: active (running)
```

### 2. Check Listening Ports

```bash
# Check IMAP ports
sudo netstat -tlnp | grep dovecot

# Should show:
# tcp        0      0 0.0.0.0:143             0.0.0.0:*               LISTEN      1234/dovecot
# tcp        0      0 0.0.0.0:993             0.0.0.0:*               LISTEN      1234/dovecot
```

### 3. Check Authentication Socket

```bash
# Verify the auth socket exists and has correct permissions
ls -la /var/spool/postfix/private/auth

# Should show:
# srw-rw---- 1 postfix postfix 0 Nov 19 12:00 /var/spool/postfix/private/auth
```

This is the socket Postfix uses to communicate with Dovecot.

### 4. Test SMTP Authentication

```bash
# Generate base64 encoded credentials
echo -ne '\000mailuser\000YourStrongPassword123!' | base64

# Output: AG1haWx1c2VyAFlvdXJTdHJvbmdQYXNzd29yZDEyMyE=
```

Test with telnet:

```bash
telnet localhost 587
```

Type these commands:

```
EHLO localhost
AUTH PLAIN AG1haWx1c2VyAFlvdXJTdHJvbmdQYXNzd29yZDEyMyE=
QUIT
```

**Expected response:**
```
235 2.7.0 Authentication successful
```

!!! success "Authentication Working"
    If you see "Authentication successful", Postfix and Dovecot are working together correctly!

## Dovecot Configuration Files

Key Dovecot configuration files:

| File | Purpose |
|------|---------|
| `/etc/dovecot/dovecot.conf` | Main configuration |
| `/etc/dovecot/conf.d/10-auth.conf` | Authentication settings |
| `/etc/dovecot/conf.d/10-mail.conf` | Mail location and format |
| `/etc/dovecot/conf.d/10-master.conf` | Service configuration |
| `/etc/dovecot/conf.d/10-ssl.conf` | SSL/TLS settings |
| `/etc/dovecot/conf.d/10-logging.conf` | Logging configuration |

## Useful Dovecot Commands

```bash
# Check Dovecot configuration
doveconf

# Check for configuration errors
doveconf -n

# Test authentication
doveadm auth test username

# Reload Dovecot configuration
sudo systemctl reload dovecot

# Restart Dovecot
sudo systemctl restart dovecot

# View Dovecot logs
sudo journalctl -u dovecot -f

# Check user's mailbox
doveadm mailbox list -u mailuser

# Check mail location
doveadm user mailuser
```

## Common Issues

### Authentication Socket Not Found

**Problem**: Postfix can't find `/var/spool/postfix/private/auth`

**Solution**:
```bash
# Check the socket exists
ls -la /var/spool/postfix/private/auth

# If not, check Dovecot configuration
sudo nano /etc/dovecot/conf.d/10-master.conf

# Ensure the unix_listener path is correct
# Restart Dovecot
sudo systemctl restart dovecot
```

### Permission Denied Errors

**Problem**: "Permission denied" in logs

**Solution**:
```bash
# Check socket permissions
ls -la /var/spool/postfix/private/auth

# Should be owned by postfix:postfix with mode 0660

# Fix if needed
sudo chown postfix:postfix /var/spool/postfix/private/auth
sudo chmod 0660 /var/spool/postfix/private/auth
```

### Authentication Fails

**Problem**: `doveadm auth test` fails

**Solutions**:

1. Check password is correct:
```bash
# Try to login as the user
su - mailuser
```

2. Check auth mechanisms:
```bash
sudo grep auth_mechanisms /etc/dovecot/conf.d/10-auth.conf
# Should include: plain login
```

3. Check logs:
```bash
sudo tail -f /var/log/dovecot.log
sudo journalctl -u dovecot -n 50
```

### Dovecot Won't Start

**Problem**: `systemctl status dovecot` shows failed

**Solutions**:
```bash
# Check configuration for errors
doveconf -n

# Check system logs
sudo journalctl -u dovecot -n 50

# Check for port conflicts
sudo lsof -i :143
sudo lsof -i :993
```

## Dovecot Logs

Monitor Dovecot activity:

```bash
# Watch Dovecot logs in real-time
sudo journalctl -u dovecot -f

# View recent Dovecot logs
sudo journalctl -u dovecot -n 100

# Check mail log
sudo tail -f /var/log/mail.log | grep dovecot

# View authentication attempts
sudo grep -i auth /var/log/mail.log
```

## Security Hardening

Additional security measures for Dovecot:

```bash
sudo nano /etc/dovecot/conf.d/10-auth.conf
```

Add:
```bash
# Delay before sending authentication failure
auth_failure_delay = 2 secs

# Maximum number of auth attempts
auth_max_attempts = 3

# Log auth failures
auth_verbose = yes
```

## Advanced Configuration

### Multiple Mail Users

To add more mail users:

```bash
# Create additional users
sudo useradd -m -s /bin/bash user2
sudo passwd user2

# Create Maildir
sudo mkdir -p /home/user2/Maildir/{cur,new,tmp}
sudo chown -R user2:user2 /home/user2/Maildir
sudo chmod -R 700 /home/user2/Maildir

# Test authentication
doveadm auth test user2
```

### Virtual Users (Optional)

For virtual users not in system accounts, see [Creating Mail Users](../usage/creating-users.md).

## Next Steps

Now that Dovecot is configured, you can:

1. [Configure SSL/TLS](../security/ssl-tls.md) - Get Let's Encrypt certificates
2. [Set up DKIM](../authentication/dkim.md) - Sign your emails
3. [Test SMTP](../testing/smtp-testing.md) - Send test emails

!!! info "What We've Accomplished"
    - Installed Dovecot for authentication
    - Created a mail user (mailuser)
    - Configured Postfix to authenticate via Dovecot
    - Verified authentication is working

    Your mail server can now authenticate users for sending email!
