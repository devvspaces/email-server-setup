# Understanding Dovecot

This page explains what Dovecot is, why we need it, and how it fits into our email server setup.

## What is Dovecot?

Dovecot is an open-source IMAP and POP3 email server. However, in our setup, we're primarily using it for **SMTP authentication**, not email retrieval.

### Two Key Roles

#### 1. Authentication Server (What We Need)

Dovecot provides SASL (Simple Authentication and Security Layer) authentication for Postfix:

```
┌─────────────────────────────────────┐
│  Your Application                   │
│  Connects to SMTP port 587          │
└─────────────┬───────────────────────┘
              │ Username + Password
              ▼
┌─────────────────────────────────────┐
│  Postfix (SMTP Server)              │
│  Needs to verify credentials        │
└─────────────┬───────────────────────┘
              │ Auth Request
              ▼
┌─────────────────────────────────────┐
│  Dovecot (Auth Server)              │
│  Checks username/password           │
│  Returns: Success or Failure        │
└─────────────┬───────────────────────┘
              │ Result
              ▼
┌─────────────────────────────────────┐
│  Postfix                            │
│  If success: Accept email           │
│  If failure: Reject connection      │
└─────────────────────────────────────┘
```

#### 2. IMAP/POP3 Server (Optional)

Dovecot can also provide email retrieval services:

- **IMAP** (Port 143/993) - Access mailboxes, keep emails on server
- **POP3** (Port 110/995) - Download emails to client

!!! info "SMTP-Only Setup"
    If you only need to **send** emails (not receive them in mailboxes), you still need Dovecot for authentication, but you won't use the IMAP/POP3 features.

## Why Do We Need Dovecot?

### Authentication for SMTP

Modern email servers require authentication before accepting email. This prevents:

- **Spam relay** - Unauthorized users sending spam through your server
- **Email spoofing** - People impersonating your domain
- **Resource abuse** - Attackers using your server bandwidth

Without authentication, anyone could use your server to send unlimited spam, and your server would quickly be blacklisted.

### How It Works

When your application connects to Postfix (SMTP), this happens:

1. **Connection**: App connects to `mail.yourdomain.com:587`
2. **EHLO**: App announces itself
3. **AUTH**: App sends username and password
4. **Verification**: Postfix asks Dovecot "Is this valid?"
5. **Response**: Dovecot checks and responds
6. **Decision**: If valid, Postfix accepts the email

### The Communication Path

```
Application ──SMTP──> Postfix ──Unix Socket──> Dovecot
                         │                         │
                         │                         │
                         │    ┌────────────────────┘
                         │    │ Username: mailuser
                         │    │ Password: ********
                         │    │
                         │    ▼
                         │  Check /etc/passwd
                         │  or /etc/shadow
                         │    │
                         │    ▼
                         │  Valid? Yes/No
                         │    │
                         ◄────┘
```

## Dovecot vs Postfix SASL

You might wonder: "Can't Postfix handle authentication itself?"

Postfix can use different SASL implementations:

| Method | Description | Recommendation |
|--------|-------------|----------------|
| **Cyrus SASL** | Older, more complex | Not recommended |
| **Dovecot SASL** | Modern, simpler | **Recommended** |
| **Built-in** | Limited functionality | Not sufficient |

**Why Dovecot SASL?**

- Simpler configuration
- Better integration with modern systems
- Active development and security updates
- Unified authentication for SMTP and IMAP
- Well-documented

## What Dovecot Provides

### 1. User Authentication

Dovecot can authenticate against:

- **System users** (`/etc/passwd`) - What we use
- **Virtual users** (Database, files)
- **LDAP/Active Directory**
- **SQL databases** (MySQL, PostgreSQL)

### 2. Password Security

Dovecot handles:

- Password hashing
- Secure password storage
- Brute-force protection
- Rate limiting

### 3. Protocol Support

- **PLAIN** - Base64 encoded username/password
- **LOGIN** - Similar to PLAIN
- **CRAM-MD5** - Challenge-response (more secure)
- **DIGEST-MD5** - Another challenge-response method

In our setup, we use PLAIN and LOGIN with TLS encryption.

## Dovecot Components

Dovecot consists of several components:

### Core Daemon

```bash
# Main Dovecot process
/usr/sbin/dovecot
```

Manages all other processes and handles configuration.

### Authentication Process

```bash
# Authentication daemon
dovecot/auth
```

Handles all authentication requests from Postfix and email clients.

### IMAP Process

```bash
# IMAP daemon (optional)
dovecot/imap-login
dovecot/imap
```

Provides IMAP service on ports 143 (plain) and 993 (SSL).

### POP3 Process

```bash
# POP3 daemon (optional)
dovecot/pop3-login
dovecot/pop3
```

Provides POP3 service on ports 110 (plain) and 995 (SSL).

## The Authentication Socket

Dovecot creates a Unix socket for Postfix to communicate:

```bash
# Socket location
/var/spool/postfix/private/auth
```

This socket:

- Lives in Postfix's directory
- Has specific permissions (0660)
- Owned by `postfix:postfix`
- Used for all auth requests

### Configuration in Dovecot

```bash
# In /etc/dovecot/conf.d/10-master.conf
service auth {
  unix_listener /var/spool/postfix/private/auth {
    mode = 0660
    user = postfix
    group = postfix
  }
}
```

### Configuration in Postfix

```bash
# In /etc/postfix/main.cf
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
```

## Mail Storage (Maildir)

Dovecot uses Maildir format for storing emails:

```
/home/mailuser/Maildir/
├── cur/        # Current messages
├── new/        # New messages
└── tmp/        # Temporary messages
```

### Maildir vs mbox

| Format | Structure | Advantages |
|--------|-----------|------------|
| **Maildir** | Directory with individual files | Better for concurrent access, safer |
| **mbox** | Single file for all messages | Older format, prone to corruption |

We use Maildir because:

- Each email is a separate file
- No locking issues
- No corruption if process crashes
- Better for IMAP access

## Security Features

### 1. Plaintext Auth Protection

```bash
# Disable plaintext auth over non-SSL
disable_plaintext_auth = yes
```

This prevents passwords from being sent unencrypted.

### 2. SSL/TLS Support

```bash
# Require TLS for auth
ssl = required
ssl_min_protocol = TLSv1.2
```

### 3. Authentication Delay

```bash
# Slow down brute force attacks
auth_failure_delay = 2 secs
```

### 4. Rate Limiting

```bash
# Limit authentication attempts
auth_max_attempts = 3
```

## Dovecot vs Other Solutions

### Courier

- Older alternative to Dovecot
- Less actively maintained
- More complex configuration

### Cyrus IMAP

- Enterprise-focused
- Very complex setup
- Overkill for simple SMTP auth

### Dovecot Advantages

- ✓ Modern and actively developed
- ✓ Simple configuration
- ✓ Excellent documentation
- ✓ Wide community support
- ✓ Good performance
- ✓ Flexible authentication options

## Do I Really Need Dovecot?

**Short answer: Yes.**

Even if you're only sending emails, you need authentication. Options are:

1. **Dovecot SASL** ← Recommended
2. Cyrus SASL - More complex
3. No authentication - Dangerous, will be exploited

### Without Dovecot

If you tried to run Postfix without authentication:

- Anyone could send email through your server
- Spammers would find and abuse it within hours
- Your server would be blacklisted
- Your IP would get a terrible reputation
- Eventually AWS might suspend your account

### With Dovecot

- Only authenticated users can send
- Your server is protected
- You maintain good sender reputation
- Your emails actually get delivered

## Real-World Flow Example

Let's walk through what happens when you send an email:

### 1. Application Initiates

```python
import smtplib

smtp = smtplib.SMTP('mail.covenlabs.space', 587)
smtp.starttls()
smtp.login('mailuser', 'password123')
```

### 2. Postfix Receives Connection

```
220 mail.covenlabs.space ESMTP Postfix
```

### 3. Application Authenticates

```
EHLO client.example.com
AUTH PLAIN <base64_credentials>
```

### 4. Postfix Asks Dovecot

Postfix sends to `/var/spool/postfix/private/auth`:
- Username: mailuser
- Password: password123
- Service: smtp

### 5. Dovecot Checks

Dovecot checks `/etc/shadow` for the user's password hash.

### 6. Dovecot Responds

- ✓ Authentication successful
- ✗ Authentication failed

### 7. Postfix Acts

If successful:
```
235 2.7.0 Authentication successful
```

If failed:
```
535 5.7.8 Error: authentication failed
```

### 8. Email Proceeds

With successful authentication, the application can now send the email.

## Monitoring Dovecot

### Check Service Status

```bash
sudo systemctl status dovecot
```

### View Live Logs

```bash
# All Dovecot activity
sudo journalctl -u dovecot -f

# Authentication attempts only
sudo grep -i auth /var/log/mail.log | tail -f
```

### Test Authentication

```bash
# Test a user
doveadm auth test mailuser

# Detailed test
doveadm auth test -x service=smtp mailuser password123
```

## Common Misconceptions

### "I don't need IMAP, so I don't need Dovecot"

**False.** You need Dovecot for SMTP authentication, even without IMAP.

### "Postfix can handle authentication by itself"

**Partially true.** Postfix needs a SASL implementation. Dovecot provides the best one.

### "Virtual users are better than system users"

**Depends.** For simple setups, system users are easier. Virtual users are better for large deployments.

### "I can disable authentication if I restrict to my IP"

**Bad idea.** What if your IP changes? What if someone spoofs it? Always use authentication.

## Summary

- **Dovecot** provides authentication for Postfix
- Even SMTP-only servers need Dovecot
- Dovecot SASL is the modern, recommended approach
- Authentication prevents spam relay and abuse
- Dovecot also provides IMAP/POP3 if needed
- Simple configuration, powerful features

## Next Steps

Now that you understand Dovecot:

1. [Configure SSL/TLS](../security/ssl-tls.md) - Secure your connections
2. [Set up DKIM](../authentication/dkim.md) - Sign your emails
3. [Test SMTP](../testing/smtp-testing.md) - Verify everything works
