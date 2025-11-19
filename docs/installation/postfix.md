# Installing Postfix

Postfix is the SMTP server that will handle sending your emails. It's secure, reliable, and widely used in production environments.

## What is Postfix?

Postfix is a Mail Transfer Agent (MTA) that routes and delivers email. When your application sends an email, Postfix:

1. Receives the email via SMTP
2. Authenticates the sender (via Dovecot)
3. Signs the email with DKIM
4. Delivers it to the recipient's mail server

## Installation

Install Postfix on your Ubuntu server:

```bash
# Update package lists
sudo apt update

# Install Postfix
sudo apt install postfix -y
```

During installation, you'll see a configuration screen:

### Configuration Wizard

**1. General type of mail configuration:**
- Select: **Internet Site**
- This configures Postfix to send and receive email directly

**2. System mail name:**
- Enter: `covenlabs.space` (your domain)
- This is the domain for outgoing email

!!! tip "Non-Interactive Installation"
    To skip the prompts and configure later:
    ```bash
    DEBIAN_FRONTEND=noninteractive apt install -y postfix
    ```

## Verify Installation

Check that Postfix is installed and running:

```bash
# Check Postfix status
sudo systemctl status postfix

# Should show: active (running)
```

```bash
# Check Postfix version
postconf -d | grep mail_version

# Output: mail_version = 3.x.x
```

```bash
# Check if Postfix is listening
sudo netstat -tlnp | grep master

# Should show port 25 listening
```

## Basic Configuration

Edit the main Postfix configuration file:

```bash
sudo nano /etc/postfix/main.cf
```

### Essential Settings

Replace or add these settings:

```bash
# Domain settings
myhostname = mail.covenlabs.space
mydomain = covenlabs.space
myorigin = $mydomain

# Network settings
inet_interfaces = all
inet_protocols = ipv4

# Mail delivery
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128

# Mailbox settings
home_mailbox = Maildir/
mailbox_size_limit = 0
recipient_delimiter = +

# SMTP settings
smtpd_banner = $myhostname ESMTP
biff = no
append_dot_mydomain = no
readme_directory = no
compatibility_level = 2
```

### Configuration Explained

| Setting | Purpose | Example Value |
|---------|---------|---------------|
| `myhostname` | Server's fully qualified domain name | mail.covenlabs.space |
| `mydomain` | Your domain name | covenlabs.space |
| `myorigin` | Domain for locally-posted mail | $mydomain |
| `inet_interfaces` | Network interfaces to listen on | all |
| `inet_protocols` | IP version (IPv4 only) | ipv4 |
| `mydestination` | Domains to receive mail for | $myhostname, localhost, $mydomain |
| `home_mailbox` | Mailbox format (Maildir) | Maildir/ |

!!! warning "IPv6 Disabled"
    We set `inet_protocols = ipv4` because we disabled IPv6 earlier. If you use IPv6, change to `inet_protocols = all`

## SMTP Authentication Setup

Configure Postfix to use Dovecot for authentication:

```bash
# Add to /etc/postfix/main.cf
sudo nano /etc/postfix/main.cf
```

Add these lines at the end:

```bash
# SMTP Authentication
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
smtpd_sasl_security_options = noanonymous
smtpd_sasl_local_domain = $myhostname
broken_sasl_auth_clients = yes
```

## SMTP Security Settings

Add restrictions to prevent spam and unauthorized relay:

```bash
# Add to /etc/postfix/main.cf
sudo nano /etc/postfix/main.cf
```

```bash
# SMTP Restrictions
smtpd_recipient_restrictions =
    permit_mynetworks,
    permit_sasl_authenticated,
    reject_unauth_destination,
    reject_invalid_hostname,
    reject_non_fqdn_sender,
    reject_non_fqdn_recipient,
    reject_unknown_sender_domain,
    reject_unknown_recipient_domain,
    reject_rbl_client zen.spamhaus.org,
    reject_rbl_client bl.spamcop.net

smtpd_helo_restrictions =
    permit_mynetworks,
    permit_sasl_authenticated,
    reject_invalid_helo_hostname,
    reject_non_fqdn_helo_hostname,
    reject_unknown_helo_hostname

smtpd_sender_restrictions =
    permit_mynetworks,
    permit_sasl_authenticated,
    reject_non_fqdn_sender,
    reject_unknown_sender_domain

# Relay restrictions
smtpd_relay_restrictions =
    permit_mynetworks,
    permit_sasl_authenticated,
    defer_unauth_destination
```

### What These Restrictions Do

- `permit_mynetworks` - Allow from localhost
- `permit_sasl_authenticated` - Allow authenticated users
- `reject_unauth_destination` - Block unauthorized relay attempts
- `reject_invalid_hostname` - Block malformed hostnames
- `reject_rbl_client` - Block known spam sources (RBL = Realtime Blackhole List)

## Configure Submission Port (587)

Port 587 is the modern standard for email submission with authentication.

Edit the master configuration:

```bash
sudo nano /etc/postfix/master.cf
```

Find the `submission` section and uncomment/modify it:

```bash
submission inet n       -       y       -       -       smtpd
  -o syslog_name=postfix/submission
  -o smtpd_tls_security_level=encrypt
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_tls_auth_only=yes
  -o smtpd_reject_unlisted_recipient=no
  -o smtpd_client_restrictions=$myna_client_restrictions
  -o smtpd_helo_restrictions=permit_sasl_authenticated,reject
  -o smtpd_sender_restrictions=permit_sasl_authenticated,reject
  -o smtpd_recipient_restrictions=
  -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
  -o milter_macro_daemon_name=ORIGINATING
```

!!! info "Port 587 vs Port 25"
    - **Port 25**: Server-to-server communication (unauthenticated)
    - **Port 587**: Client-to-server submission (requires authentication)
    - Always use port 587 for your applications

## Complete main.cf Configuration

Here's a complete, production-ready `/etc/postfix/main.cf`:

```bash
# See /usr/share/postfix/main.cf.dist for a commented, more complete version

# Debian specific
smtpd_banner = $myhostname ESMTP $mail_name (Ubuntu)
biff = no
append_dot_mydomain = no
readme_directory = no
compatibility_level = 2

# Basic settings
myhostname = mail.covenlabs.space
mydomain = covenlabs.space
myorigin = $mydomain
inet_interfaces = all
inet_protocols = ipv4
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128

# Mailbox settings
home_mailbox = Maildir/
mailbox_size_limit = 0
recipient_delimiter = +
alias_maps = hash:/etc/aliases
alias_database = hash:/etc/aliases

# SMTP Authentication (Dovecot SASL)
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
smtpd_sasl_security_options = noanonymous
smtpd_sasl_local_domain = $myhostname
broken_sasl_auth_clients = yes

# TLS parameters (will be configured in SSL/TLS section)
smtpd_tls_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem
smtpd_tls_key_file=/etc/ssl/private/ssl-cert-snakeoil.key
smtpd_use_tls=yes
smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache
smtpd_tls_security_level = may
smtp_tls_security_level = may

# SMTP Restrictions
smtpd_recipient_restrictions =
    permit_mynetworks,
    permit_sasl_authenticated,
    reject_unauth_destination,
    reject_invalid_hostname,
    reject_non_fqdn_sender,
    reject_non_fqdn_recipient,
    reject_unknown_sender_domain,
    reject_unknown_recipient_domain

smtpd_helo_restrictions =
    permit_mynetworks,
    permit_sasl_authenticated,
    reject_invalid_helo_hostname,
    reject_non_fqdn_helo_hostname

smtpd_sender_restrictions =
    permit_mynetworks,
    permit_sasl_authenticated,
    reject_non_fqdn_sender,
    reject_unknown_sender_domain

smtpd_relay_restrictions =
    permit_mynetworks,
    permit_sasl_authenticated,
    defer_unauth_destination

# Rate limiting (optional but recommended)
smtpd_client_connection_count_limit = 10
smtpd_client_connection_rate_limit = 30
smtpd_error_sleep_time = 1s
smtpd_soft_error_limit = 10
smtpd_hard_error_limit = 20

# Message size limit (50 MB)
message_size_limit = 52428800

# Milter configuration (for DKIM - will be configured later)
milter_protocol = 2
milter_default_action = accept
smtpd_milters = inet:localhost:8891
non_smtpd_milters = inet:localhost:8891
```

!!! tip "Backup Configuration"
    Before making changes, backup the original:
    ```bash
    sudo cp /etc/postfix/main.cf /etc/postfix/main.cf.backup
    ```

## Apply Configuration

After editing configuration files:

```bash
# Check configuration for syntax errors
sudo postfix check

# If no errors, reload Postfix
sudo systemctl reload postfix

# Or restart Postfix
sudo systemctl restart postfix
```

## Verify Configuration

Check that Postfix is working correctly:

### 1. Check Service Status

```bash
sudo systemctl status postfix

# Should show: active (running)
```

### 2. Check Listening Ports

```bash
sudo netstat -tlnp | grep master

# Should show:
# tcp        0      0 0.0.0.0:25              0.0.0.0:*               LISTEN      1234/master
# tcp        0      0 0.0.0.0:587             0.0.0.0:*               LISTEN      1234/master
```

### 3. Check Configuration Values

```bash
# Check specific settings
postconf myhostname
postconf mydomain
postconf myorigin
postconf inet_interfaces

# Or view all non-default settings
postconf -n
```

### 4. Test SMTP Connection

```bash
# Test port 25
telnet localhost 25

# You should see:
# 220 mail.covenlabs.space ESMTP Postfix (Ubuntu)

# Type: QUIT
# 221 2.0.0 Bye
```

## Common Issues

### Postfix Won't Start

**Problem**: `systemctl status postfix` shows failed

**Solutions**:
```bash
# Check for configuration errors
sudo postfix check

# Check system logs
sudo journalctl -u postfix -n 50

# Check mail log
sudo tail -f /var/log/mail.log
```

### Port Already in Use

**Problem**: "Address already in use" error

**Solution**:
```bash
# Check what's using port 25
sudo lsof -i :25

# Kill the process or remove conflicting software
sudo systemctl stop sendmail
sudo apt remove sendmail -y
```

### Permission Denied Errors

**Problem**: Permission errors in logs

**Solution**:
```bash
# Fix Postfix directory permissions
sudo postfix set-permissions

# Restart Postfix
sudo systemctl restart postfix
```

### Cannot Send to External Domains

**Problem**: Can send locally but not to Gmail, etc.

**Check**:
- Port 25 must be open on your AWS Security Group
- Your IP must not be blacklisted
- PTR record must be configured

```bash
# Test if port 25 is blocked
telnet gmail-smtp-in.l.google.com 25
```

## Postfix Logs

Monitor Postfix activity:

```bash
# Watch mail log in real-time
sudo tail -f /var/log/mail.log

# View recent errors
sudo grep -i error /var/log/mail.log

# View recent rejections
sudo grep -i reject /var/log/mail.log

# View all Postfix logs
sudo journalctl -u postfix -f
```

## Useful Postfix Commands

```bash
# Check mail queue
mailq

# View queue details
postqueue -p

# Flush mail queue (attempt delivery now)
postqueue -f

# Delete all mail in queue
sudo postsuper -d ALL

# Delete deferred mail
sudo postsuper -d ALL deferred

# Show Postfix configuration
postconf

# Show non-default configuration
postconf -n

# Test configuration
sudo postfix check

# Reload configuration
sudo postfix reload
```

## Security Hardening

Additional security measures:

```bash
# Disable vrfy command (prevents user enumeration)
sudo postconf -e "disable_vrfy_command = yes"

# Limit message size (50MB)
sudo postconf -e "message_size_limit = 52428800"

# Limit mailbox size (0 = unlimited)
sudo postconf -e "mailbox_size_limit = 0"

# Set bounce queue lifetime (5 days)
sudo postconf -e "bounce_queue_lifetime = 5d"

# Set max queue lifetime (5 days)
sudo postconf -e "maximal_queue_lifetime = 5d"

# Reload after changes
sudo postfix reload
```

## Next Steps

Now that Postfix is installed and configured, you need to:

1. [Install Dovecot](dovecot.md) - For authentication and IMAP
2. [Configure SSL/TLS](../security/ssl-tls.md) - For encrypted connections
3. [Set up DKIM](../authentication/dkim.md) - For email signing

!!! warning "Don't Skip Dovecot"
    Postfix needs Dovecot for authentication. Continue to the Dovecot installation before testing email sending.
