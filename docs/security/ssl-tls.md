# SSL/TLS with Let's Encrypt

Secure your email server with free SSL/TLS certificates from Let's Encrypt.

## Why SSL/TLS?

SSL/TLS encryption is essential for:

- **Protecting passwords** during authentication
- **Encrypting email content** in transit
- **Preventing man-in-the-middle attacks**
- **Meeting modern security standards**
- **Improving email deliverability**

Without SSL/TLS, passwords and email content are sent in plaintext and can be intercepted.

## What is Let's Encrypt?

Let's Encrypt is a free, automated Certificate Authority (CA) that provides SSL/TLS certificates.

**Benefits:**

- ✓ Free certificates
- ✓ Automated renewal
- ✓ Trusted by all major browsers and email clients
- ✓ Easy to set up
- ✓ Industry standard

## Prerequisites

Before proceeding, ensure:

- [ ] DNS A record points to your server: `mail.covenlabs.space → Your IP`
- [ ] Port 80 is open in AWS Security Group (for Let's Encrypt validation)
- [ ] Port 443 is open (optional, for HTTPS)
- [ ] Your hostname resolves correctly: `dig mail.covenlabs.space`

## Install Certbot

Certbot is the Let's Encrypt client that obtains and manages certificates.

```bash
# Install Certbot
sudo apt install -y certbot

# Verify installation
certbot --version
```

## Obtain SSL Certificate

### Using Standalone Mode

If port 80 is available (no web server running):

```bash
# Stop services temporarily (if they're using port 80)
# Not needed for our setup

# Request certificate
sudo certbot certonly --standalone -d mail.covenlabs.space
```

You'll be prompted for:

1. **Email address** - For renewal notifications
2. **Terms of Service** - Type 'A' to agree
3. **Share email** - Type 'Y' or 'N'

### Expected Output

```
Requesting a certificate for mail.covenlabs.space

Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/mail.covenlabs.space/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/mail.covenlabs.space/privkey.pem
This certificate expires on 2024-XX-XX
```

!!! success "Certificate Obtained"
    Your SSL certificate is now ready to use!

## Certificate Files

Let's Encrypt creates these files:

| File | Purpose |
|------|---------|
| `cert.pem` | Server certificate only |
| `chain.pem` | Intermediate certificates |
| `fullchain.pem` | cert.pem + chain.pem (use this) |
| `privkey.pem` | Private key (keep secure!) |

**Location:**
```
/etc/letsencrypt/live/mail.covenlabs.space/
```

## Configure Postfix for SSL/TLS

Update Postfix to use the Let's Encrypt certificates:

```bash
sudo nano /etc/postfix/main.cf
```

Update or add these lines:

```bash
# TLS parameters
smtpd_tls_cert_file=/etc/letsencrypt/live/mail.covenlabs.space/fullchain.pem
smtpd_tls_key_file=/etc/letsencrypt/live/mail.covenlabs.space/privkey.pem
smtpd_use_tls=yes
smtpd_tls_auth_only=yes
smtp_tls_security_level=may
smtpd_tls_security_level=may
smtpd_sasl_security_options=noanonymous,noplaintext
smtpd_sasl_tls_security_options=noanonymous

# TLS protocols and ciphers
smtpd_tls_mandatory_protocols=!SSLv2,!SSLv3,!TLSv1,!TLSv1.1
smtpd_tls_protocols=!SSLv2,!SSLv3,!TLSv1,!TLSv1.1
smtpd_tls_mandatory_ciphers=high
smtp_tls_mandatory_ciphers=high

# Cache settings
smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache

# Logging (optional, for debugging)
smtpd_tls_loglevel = 1
smtpd_tls_received_header = yes
```

### Configuration Explained

| Setting | Purpose |
|---------|---------|
| `smtpd_tls_auth_only=yes` | Require TLS for authentication |
| `smtpd_tls_security_level=may` | Offer TLS but don't require it |
| `smtpd_tls_mandatory_protocols` | Disable old, insecure protocols |
| `smtpd_tls_mandatory_ciphers=high` | Use strong encryption only |

## Configure Dovecot for SSL/TLS

Update Dovecot to use the Let's Encrypt certificates:

```bash
sudo nano /etc/dovecot/conf.d/10-ssl.conf
```

Update these settings:

```bash
# SSL/TLS support
ssl = required

# SSL certificate paths
ssl_cert = </etc/letsencrypt/live/mail.covenlabs.space/fullchain.pem
ssl_key = </etc/letsencrypt/live/mail.covenlabs.space/privkey.pem

# SSL protocols (disable old versions)
ssl_min_protocol = TLSv1.2

# Prefer server ciphers
ssl_prefer_server_ciphers = yes

# DH parameters (optional, for stronger security)
ssl_dh = </etc/dovecot/dh.pem

# SSL ciphers
ssl_cipher_list = ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!3DES:!MD5:!PSK
```

!!! note "Note the < Symbol"
    The `<` before the file path is required in Dovecot SSL configuration!

## Generate DH Parameters (Optional)

For enhanced security, generate Diffie-Hellman parameters:

```bash
# Generate 2048-bit DH parameters (takes a few minutes)
sudo openssl dhparam -out /etc/dovecot/dh.pem 2048

# For maximum security, use 4096-bit (takes much longer)
sudo openssl dhparam -out /etc/dovecot/dh.pem 4096
```

!!! tip "Background Generation"
    DH parameter generation can take 5-10 minutes. You can skip this step initially and add it later.

## Set Certificate Permissions

Ensure Postfix and Dovecot can read the certificates:

```bash
# Let's Encrypt sets restrictive permissions
# Add postfix and dovecot users to ssl-cert group
sudo usermod -a -G ssl-cert postfix
sudo usermod -a -G ssl-cert dovecot

# Or, make certificates readable
sudo chmod 755 /etc/letsencrypt/live/
sudo chmod 755 /etc/letsencrypt/archive/
```

## Restart Services

Apply the new SSL configuration:

```bash
# Restart Postfix
sudo systemctl restart postfix

# Restart Dovecot
sudo systemctl restart dovecot

# Check status
sudo systemctl status postfix
sudo systemctl status dovecot
```

## Verify SSL/TLS

### 1. Check Postfix SSL

```bash
# Test SMTP STARTTLS
openssl s_client -connect mail.covenlabs.space:587 -starttls smtp

# Look for:
# - Certificate chain
# - Verify return code: 0 (ok)
```

Expected output:
```
Certificate chain
 0 s:/CN=mail.covenlabs.space
   i:/C=US/O=Let's Encrypt/CN=R3
...
Verify return code: 0 (ok)
```

### 2. Check Dovecot SSL

```bash
# Test IMAP SSL
openssl s_client -connect mail.covenlabs.space:993

# Look for:
# - Certificate chain
# - Verify return code: 0 (ok)
```

### 3. Test SMTP Authentication Over TLS

```bash
# Connect to submission port
openssl s_client -connect mail.covenlabs.space:587 -starttls smtp
```

Then type:
```
EHLO test
AUTH PLAIN <your_base64_credentials>
QUIT
```

Should respond:
```
235 2.7.0 Authentication successful
```

## Online SSL Testing

### SSL Labs

For SMTP:
```
https://www.checktls.com/TestReceiver
Enter: mail.covenlabs.space:587
```

For IMAP:
```
https://www.ssllabs.com/ssltest/
```

### MXToolbox

```
https://mxtoolbox.com/SuperTool.aspx
Enter: mail.covenlabs.space
Select: SMTP Test
```

## Configure Certificate Auto-Renewal

Let's Encrypt certificates expire after 90 days. Certbot automatically renews them.

### Test Renewal

```bash
# Test renewal process (doesn't actually renew)
sudo certbot renew --dry-run
```

Expected output:
```
Congratulations, all simulated renewals succeeded
```

### Renewal Cron Job

Certbot installs a cron job automatically:

```bash
# Check renewal timer
sudo systemctl status certbot.timer

# Or check cron
sudo cat /etc/cron.d/certbot
```

### Manual Renewal

To renew manually:

```bash
# Renew all certificates
sudo certbot renew

# Renew specific certificate
sudo certbot renew --cert-name mail.covenlabs.space
```

## Post-Renewal Hook

Restart services after renewal to use new certificates:

```bash
# Create renewal hook directory
sudo mkdir -p /etc/letsencrypt/renewal-hooks/post

# Create restart script
sudo nano /etc/letsencrypt/renewal-hooks/post/restart-mail.sh
```

Add this content:

```bash
#!/bin/bash
systemctl restart postfix
systemctl restart dovecot
```

Make it executable:

```bash
sudo chmod +x /etc/letsencrypt/renewal-hooks/post/restart-mail.sh
```

Now services will automatically restart after renewal.

## Certificate Information

View certificate details:

```bash
# List all certificates
sudo certbot certificates

# View specific certificate
sudo openssl x509 -in /etc/letsencrypt/live/mail.covenlabs.space/cert.pem -text -noout
```

## Common Issues

### Certificate Validation Failed

**Problem**: "Failed to obtain certificate"

**Causes:**
- Port 80 not accessible
- DNS not resolving correctly
- Firewall blocking

**Solutions:**
```bash
# Check DNS
dig mail.covenlabs.space +short

# Check port 80
sudo netstat -tlnp | grep :80

# Test from external
curl -I http://mail.covenlabs.space
```

### Permission Denied

**Problem**: "Permission denied" when reading certificates

**Solution:**
```bash
# Check file permissions
ls -la /etc/letsencrypt/live/mail.covenlabs.space/

# Fix permissions
sudo chmod 755 /etc/letsencrypt/live/
sudo chmod 755 /etc/letsencrypt/archive/
```

### Services Won't Start

**Problem**: Postfix/Dovecot fails after adding SSL

**Solutions:**
```bash
# Check configuration
sudo postfix check
sudo doveconf -n

# Check logs
sudo journalctl -u postfix -n 50
sudo journalctl -u dovecot -n 50

# Verify certificate paths
ls -la /etc/letsencrypt/live/mail.covenlabs.space/
```

### Certificate Not Trusted

**Problem**: "Certificate not trusted" errors

**Causes:**
- Using `cert.pem` instead of `fullchain.pem`
- Missing intermediate certificates

**Solution:**
Use `fullchain.pem` not `cert.pem`:
```bash
# Correct
smtpd_tls_cert_file=/etc/letsencrypt/live/mail.covenlabs.space/fullchain.pem

# Wrong
smtpd_tls_cert_file=/etc/letsencrypt/live/mail.covenlabs.space/cert.pem
```

## SSL/TLS Best Practices

### 1. Disable Old Protocols

Only use TLS 1.2 and 1.3:
```bash
smtpd_tls_mandatory_protocols=!SSLv2,!SSLv3,!TLSv1,!TLSv1.1
```

### 2. Use Strong Ciphers

```bash
smtpd_tls_mandatory_ciphers=high
```

### 3. Monitor Expiration

Set up monitoring for certificate expiration:
```bash
# Check expiration date
sudo certbot certificates
```

### 4. Test Regularly

Test SSL configuration regularly:
```bash
openssl s_client -connect mail.covenlabs.space:587 -starttls smtp
```

### 5. Keep Certbot Updated

```bash
sudo apt update
sudo apt upgrade certbot
```

## Troubleshooting Commands

```bash
# Test SMTP SSL
openssl s_client -connect mail.covenlabs.space:587 -starttls smtp

# Test IMAP SSL
openssl s_client -connect mail.covenlabs.space:993

# Check certificate expiration
sudo certbot certificates

# Test renewal
sudo certbot renew --dry-run

# View certificate details
openssl x509 -in /etc/letsencrypt/live/mail.covenlabs.space/cert.pem -text -noout

# Check Postfix SSL settings
postconf | grep tls

# Check Dovecot SSL settings
doveconf | grep ssl

# View SSL logs
sudo tail -f /var/log/mail.log | grep TLS
```

## Security Checklist

After configuring SSL/TLS:

- [ ] Certificates obtained from Let's Encrypt
- [ ] Postfix configured with fullchain.pem
- [ ] Dovecot configured with fullchain.pem
- [ ] TLS 1.2+ only (old protocols disabled)
- [ ] Strong ciphers configured
- [ ] Auto-renewal tested
- [ ] Post-renewal hooks in place
- [ ] SSL connections verified
- [ ] Services restart successfully

## Next Steps

With SSL/TLS configured, continue to:

1. [Set up DKIM](../authentication/dkim.md) - Sign your emails
2. [Configure DMARC](../authentication/dmarc.md) - Complete email authentication
3. [Test SMTP](../testing/smtp-testing.md) - Send test emails

!!! success "Secure Connection Established"
    Your email server now has industry-standard encryption. All connections are secure and passwords are protected!
