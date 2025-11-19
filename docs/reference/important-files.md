# Important Files Reference

Complete reference of important configuration files and directories for your email server.

## Postfix Files

### Main Configuration

#### /etc/postfix/main.cf

**Purpose:** Primary Postfix configuration file

**Key Settings:**
```bash
myhostname = mail.covenlabs.space
mydomain = covenlabs.space
myorigin = $mydomain
inet_interfaces = all
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
smtpd_tls_cert_file = /etc/letsencrypt/live/mail.covenlabs.space/fullchain.pem
smtpd_tls_key_file = /etc/letsencrypt/live/mail.covenlabs.space/privkey.pem
```

**View:**
```bash
sudo nano /etc/postfix/main.cf
```

**Backup:**
```bash
sudo cp /etc/postfix/main.cf /etc/postfix/main.cf.backup
```

#### /etc/postfix/master.cf

**Purpose:** Postfix master daemon configuration

**Key Sections:**
- smtp (port 25) configuration
- submission (port 587) configuration
- smtps (port 465) configuration

**View:**
```bash
sudo nano /etc/postfix/master.cf
```

#### /etc/aliases

**Purpose:** Email aliases (redirections)

**Example:**
```
postmaster: root
abuse: root
support: mailuser
info: support
```

**Update after changes:**
```bash
sudo newaliases
sudo postfix reload
```

### Postfix Directories

#### /var/spool/postfix/

**Purpose:** Postfix queue and spool directory

**Key Subdirectories:**

| Directory | Purpose |
|-----------|---------|
| `active/` | Messages being delivered |
| `deferred/` | Messages that failed, will retry |
| `hold/` | Messages on hold |
| `incoming/` | New messages |
| `maildrop/` | Messages from sendmail |
| `private/` | Private sockets (including auth) |

**Check:**
```bash
ls -la /var/spool/postfix/
```

#### /var/spool/postfix/private/auth

**Purpose:** Dovecot authentication socket

**Permissions:**
```bash
# Should be:
srw-rw---- 1 postfix postfix 0 ... auth
```

**Check:**
```bash
ls -la /var/spool/postfix/private/auth
```

## Dovecot Files

### Main Configuration

#### /etc/dovecot/dovecot.conf

**Purpose:** Main Dovecot configuration file

**Usually includes:**
```bash
!include conf.d/*.conf
```

**View:**
```bash
sudo nano /etc/dovecot/dovecot.conf
```

#### /etc/dovecot/conf.d/10-auth.conf

**Purpose:** Authentication configuration

**Key Settings:**
```bash
auth_mechanisms = plain login
disable_plaintext_auth = yes
```

**View:**
```bash
sudo nano /etc/dovecot/conf.d/10-auth.conf
```

#### /etc/dovecot/conf.d/10-mail.conf

**Purpose:** Mail location and format

**Key Settings:**
```bash
mail_location = maildir:~/Maildir
mail_privileged_group = mail
```

**View:**
```bash
sudo nano /etc/dovecot/conf.d/10-mail.conf
```

#### /etc/dovecot/conf.d/10-master.conf

**Purpose:** Service and listener configuration

**Key Section:**
```bash
service auth {
  unix_listener /var/spool/postfix/private/auth {
    mode = 0660
    user = postfix
    group = postfix
  }
}
```

**View:**
```bash
sudo nano /etc/dovecot/conf.d/10-master.conf
```

#### /etc/dovecot/conf.d/10-ssl.conf

**Purpose:** SSL/TLS configuration

**Key Settings:**
```bash
ssl = required
ssl_cert = </etc/letsencrypt/live/mail.covenlabs.space/fullchain.pem
ssl_key = </etc/letsencrypt/live/mail.covenlabs.space/privkey.pem
ssl_min_protocol = TLSv1.2
```

**View:**
```bash
sudo nano /etc/dovecot/conf.d/10-ssl.conf
```

### All Dovecot Configuration Files

```bash
/etc/dovecot/
├── dovecot.conf              # Main config
└── conf.d/
    ├── 10-auth.conf          # Authentication
    ├── 10-director.conf      # Director settings
    ├── 10-logging.conf       # Logging
    ├── 10-mail.conf          # Mail location
    ├── 10-master.conf        # Services
    ├── 10-ssl.conf           # SSL/TLS
    ├── 15-lda.conf           # Local delivery
    ├── 15-mailboxes.conf     # Mailbox definitions
    ├── 20-imap.conf          # IMAP settings
    ├── 20-lmtp.conf          # LMTP settings
    ├── 20-pop3.conf          # POP3 settings
    ├── 90-acl.conf           # Access control
    ├── 90-plugin.conf        # Plugin settings
    ├── 90-quota.conf         # Quota settings
    └── auth-*.conf.ext       # Auth backends
```

## OpenDKIM Files

### Main Configuration

#### /etc/opendkim.conf

**Purpose:** Main OpenDKIM configuration

**Key Settings:**
```bash
Mode                    sv
KeyTable                refile:/etc/opendkim/KeyTable
SigningTable            refile:/etc/opendkim/SigningTable
ExternalIgnoreList      refile:/etc/opendkim/TrustedHosts
InternalHosts           refile:/etc/opendkim/TrustedHosts
Socket                  inet:8891@localhost
```

**View:**
```bash
sudo nano /etc/opendkim.conf
```

#### /etc/opendkim/TrustedHosts

**Purpose:** Hosts trusted to sign mail

**Example:**
```
127.0.0.1
localhost
mail.covenlabs.space
covenlabs.space
```

**View:**
```bash
sudo nano /etc/opendkim/TrustedHosts
```

#### /etc/opendkim/KeyTable

**Purpose:** Maps selectors to private keys

**Format:**
```
selector._domainkey.domain domain:selector:/path/to/key
```

**Example:**
```
mail._domainkey.covenlabs.space covenlabs.space:mail:/etc/opendkim/keys/covenlabs.space/mail.private
```

**View:**
```bash
sudo nano /etc/opendkim/KeyTable
```

#### /etc/opendkim/SigningTable

**Purpose:** Maps email addresses to signing keys

**Format:**
```
pattern selector._domainkey.domain
```

**Example:**
```
*@covenlabs.space mail._domainkey.covenlabs.space
```

**View:**
```bash
sudo nano /etc/opendkim/SigningTable
```

### DKIM Keys

#### /etc/opendkim/keys/domain/mail.private

**Purpose:** Private signing key (keep secret!)

**Permissions:**
```bash
-rw------- 1 opendkim opendkim ... mail.private
```

**View (DO NOT share):**
```bash
sudo cat /etc/opendkim/keys/covenlabs.space/mail.private
```

#### /etc/opendkim/keys/domain/mail.txt

**Purpose:** Public key for DNS

**View:**
```bash
cat /etc/opendkim/keys/covenlabs.space/mail.txt
```

**Copy this to DNS TXT record at `mail._domainkey.covenlabs.space`**

### OpenDKIM Directory Structure

```bash
/etc/opendkim/
├── opendkim.conf         # Main configuration
├── TrustedHosts          # Trusted hosts
├── KeyTable              # Key mappings
├── SigningTable          # Signing mappings
└── keys/
    └── covenlabs.space/
        ├── mail.private  # Private key (secret!)
        └── mail.txt      # Public key for DNS
```

## SSL/TLS Certificates

### Let's Encrypt Files

#### /etc/letsencrypt/live/mail.covenlabs.space/

**Purpose:** Current SSL certificates (symlinks)

**Files:**

| File | Purpose |
|------|---------|
| `cert.pem` | Server certificate only |
| `chain.pem` | Intermediate certificates |
| `fullchain.pem` | cert.pem + chain.pem **(use this)** |
| `privkey.pem` | Private key |

**View:**
```bash
ls -la /etc/letsencrypt/live/mail.covenlabs.space/
```

**Check expiration:**
```bash
sudo certbot certificates
```

#### /etc/letsencrypt/renewal/

**Purpose:** Auto-renewal configuration

**View:**
```bash
ls -la /etc/letsencrypt/renewal/
```

### Certificate Renewal Hooks

#### /etc/letsencrypt/renewal-hooks/post/

**Purpose:** Scripts to run after certificate renewal

**Example: restart-mail.sh**
```bash
#!/bin/bash
systemctl restart postfix
systemctl restart dovecot
```

**View:**
```bash
ls -la /etc/letsencrypt/renewal-hooks/post/
```

## Log Files

### Mail Logs

#### /var/log/mail.log

**Purpose:** Main mail server log

**Contains:**
- Postfix logs
- Dovecot logs (if configured)
- OpenDKIM logs

**View:**
```bash
# Real-time
sudo tail -f /var/log/mail.log

# Recent entries
sudo tail -100 /var/log/mail.log

# Search
sudo grep "error" /var/log/mail.log
```

#### Journal Logs

**Purpose:** Systemd journal logs

**View:**
```bash
# Postfix
sudo journalctl -u postfix -n 50

# Dovecot
sudo journalctl -u dovecot -n 50

# OpenDKIM
sudo journalctl -u opendkim -n 50

# Follow (real-time)
sudo journalctl -u postfix -f
```

### Log Rotation

#### /etc/logrotate.d/postfix

**Purpose:** Postfix log rotation configuration

**View:**
```bash
cat /etc/logrotate.d/postfix
```

## User Mail Directories

### Maildir Structure

#### /home/username/Maildir/

**Purpose:** User's email storage

**Structure:**
```bash
/home/username/Maildir/
├── cur/      # Current (seen) messages
├── new/      # New (unseen) messages
└── tmp/      # Temporary files
```

**Check:**
```bash
ls -la /home/mailuser/Maildir/
```

**Count emails:**
```bash
# New emails
find /home/mailuser/Maildir/new/ -type f | wc -l

# All emails
find /home/mailuser/Maildir/ -type f | wc -l
```

## System Files

### User Database

#### /etc/passwd

**Purpose:** User account information

**Format:**
```
username:x:UID:GID:comment:home:shell
```

**View:**
```bash
cat /etc/passwd | grep mailuser
```

#### /etc/shadow

**Purpose:** Encrypted passwords

**Permissions:** Only readable by root

**Check user:**
```bash
sudo grep mailuser /etc/shadow
```

### Hostname Configuration

#### /etc/hostname

**Purpose:** System hostname

**Should contain:**
```
mail.covenlabs.space
```

**View:**
```bash
cat /etc/hostname
```

#### /etc/hosts

**Purpose:** Host name resolution

**Should contain:**
```
127.0.0.1 localhost
35.179.234.59 mail.covenlabs.space mail
```

**View:**
```bash
cat /etc/hosts
```

## Backup Checklist

### Critical Files to Backup

```bash
# Postfix configuration
/etc/postfix/main.cf
/etc/postfix/master.cf
/etc/aliases

# Dovecot configuration
/etc/dovecot/

# OpenDKIM configuration
/etc/opendkim/
/etc/opendkim/keys/

# SSL certificates
/etc/letsencrypt/

# User mailboxes
/home/*/Maildir/

# System files
/etc/hostname
/etc/hosts
```

### Backup Command

```bash
# Create full backup
sudo tar -czf mail-server-backup-$(date +%Y%m%d).tar.gz \
  /etc/postfix/ \
  /etc/dovecot/ \
  /etc/opendkim/ \
  /etc/letsencrypt/ \
  /home/*/Maildir/ \
  /etc/hostname \
  /etc/hosts

# Save to safe location
```

## File Permissions

### Correct Permissions

| File/Directory | Owner | Permissions | Why |
|----------------|-------|-------------|-----|
| `/etc/postfix/main.cf` | root:root | 644 | Postfix config |
| `/etc/dovecot/` | root:root | 755 | Dovecot configs |
| `/etc/opendkim/` | opendkim:opendkim | 755 | OpenDKIM configs |
| `/etc/opendkim/keys/*/mail.private` | opendkim:opendkim | 600 | Private key |
| `/var/spool/postfix/private/auth` | postfix:postfix | 660 | Auth socket |
| `/home/*/Maildir/` | user:user | 700 | User mail |
| `/etc/letsencrypt/live/` | root:root | 755 | Certificates |

### Fix Permissions

```bash
# Postfix
sudo chown root:root /etc/postfix/main.cf
sudo chmod 644 /etc/postfix/main.cf

# Dovecot
sudo chown -R root:root /etc/dovecot
sudo chmod 755 /etc/dovecot

# OpenDKIM
sudo chown -R opendkim:opendkim /etc/opendkim
sudo chmod 700 /etc/opendkim/keys
sudo chmod 600 /etc/opendkim/keys/*/mail.private

# User Maildir
sudo chown -R username:username /home/username/Maildir
sudo chmod -R 700 /home/username/Maildir
```

## Configuration Examples

### View Current Configuration

```bash
# Postfix non-default settings
postconf -n

# Dovecot configuration
doveconf -n

# OpenDKIM test
sudo opendkim -n
```

## Quick File Access

```bash
# Edit Postfix main config
sudo nano /etc/postfix/main.cf

# Edit Dovecot SSL config
sudo nano /etc/dovecot/conf.d/10-ssl.conf

# Edit OpenDKIM config
sudo nano /etc/opendkim.conf

# View mail log
sudo tail -f /var/log/mail.log

# Check certificates
sudo certbot certificates

# List user Maildir
ls -la /home/mailuser/Maildir/
```

## Next Steps

- [Quick Reference](quick-reference.md) - Common commands
- [Troubleshooting](troubleshooting.md) - Fix issues
- [Ports Reference](ports.md) - Port information

!!! tip "Keep This Reference Handy"
    Bookmark this page for quick access to file locations and permissions.
