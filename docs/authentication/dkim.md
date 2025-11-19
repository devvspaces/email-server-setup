# DKIM Setup with OpenDKIM

DKIM (DomainKeys Identified Mail) digitally signs your emails to prove they haven't been tampered with and confirm they came from your domain.

## What is DKIM?

DKIM adds a digital signature to your emails that receiving servers can verify:

```
┌──────────────────────────────────────┐
│  Your Email Server                   │
│  Composes email                      │
└────────────┬─────────────────────────┘
             │
             ▼
┌──────────────────────────────────────┐
│  OpenDKIM                            │
│  Signs email with private key        │
│  Adds DKIM-Signature header          │
└────────────┬─────────────────────────┘
             │
             ▼
┌──────────────────────────────────────┐
│  Receiving Server (Gmail, etc.)      │
│  Retrieves public key from DNS       │
│  Verifies signature                  │
│  PASS or FAIL                        │
└──────────────────────────────────────┘
```

### How It Works

1. Your server signs outgoing emails with a **private key**
2. The signature is added to the email header
3. Your domain publishes a **public key** in DNS
4. Receiving servers verify the signature using the public key
5. If the signature is valid, DKIM passes

## Why DKIM?

DKIM is essential for:

- **Email authentication** - Proves the email is from your domain
- **Preventing tampering** - Detects if email was modified in transit
- **Improving deliverability** - Required by Gmail, Outlook, etc.
- **Building reputation** - Good DKIM history = better inbox placement
- **Passing DMARC** - DKIM is part of DMARC authentication

!!! warning "Required for Gmail"
    Gmail and other major providers increasingly require DKIM. Without it, your emails may be rejected or marked as spam.

## Install OpenDKIM

OpenDKIM is the most popular DKIM implementation:

```bash
# Install OpenDKIM
sudo apt install -y opendkim opendkim-tools

# Verify installation
opendkim -V
```

## Configure OpenDKIM

### 1. Main Configuration

Edit the main configuration file:

```bash
sudo nano /etc/opendkim.conf
```

Update or add these settings:

```bash
# Log to syslog
Syslog                  yes
SyslogSuccess           yes
LogWhy                  yes

# Required to use local socket
PidFile                 /var/run/opendkim/opendkim.pid

# Modes: s for sign, v for verify
Mode                    sv

# Subdomains: no = only sign exact domain
SubDomains              no

# Canonicalization
Canonicalization        relaxed/simple

# External ignore list
ExternalIgnoreList      refile:/etc/opendkim/TrustedHosts
InternalHosts           refile:/etc/opendkim/TrustedHosts

# Key table and signing table
KeyTable                refile:/etc/opendkim/KeyTable
SigningTable            refile:/etc/opendkim/SigningTable

# Socket
Socket                  inet:8891@localhost

# User and group
UserID                  opendkim:opendkim

# Temporary directory
TemporaryDirectory      /var/tmp
```

### 2. Configure Default Settings

Edit the OpenDKIM defaults:

```bash
sudo nano /etc/default/opendkim
```

Add or ensure this line exists:

```bash
# Socket for Postfix
SOCKET="inet:8891@localhost"
```

### 3. Create Configuration Directory

```bash
# Create OpenDKIM directory
sudo mkdir -p /etc/opendkim/keys

# Set ownership
sudo chown -R opendkim:opendkim /etc/opendkim

# Set permissions
sudo chmod 700 /etc/opendkim/keys
```

## Configure DKIM Tables

### 1. Trusted Hosts

Create the TrustedHosts file:

```bash
sudo nano /etc/opendkim/TrustedHosts
```

Add these lines:

```
127.0.0.1
localhost
mail.covenlabs.space
covenlabs.space
```

This tells OpenDKIM which hosts to trust for signing.

### 2. Key Table

Create the KeyTable:

```bash
sudo nano /etc/opendkim/KeyTable
```

Add this line (all one line):

```
mail._domainkey.covenlabs.space covenlabs.space:mail:/etc/opendkim/keys/covenlabs.space/mail.private
```

Format: `selector._domainkey.domain domain:selector:/path/to/private/key`

### 3. Signing Table

Create the SigningTable:

```bash
sudo nano /etc/opendkim/SigningTable
```

Add this line:

```
*@covenlabs.space mail._domainkey.covenlabs.space
```

This means: "Sign all emails from @covenlabs.space with the 'mail' selector"

## Generate DKIM Keys

Create a key pair for your domain:

```bash
# Create keys directory for your domain
sudo mkdir -p /etc/opendkim/keys/covenlabs.space

# Navigate to the directory
cd /etc/opendkim/keys/covenlabs.space

# Generate keys (2048-bit)
sudo opendkim-genkey -b 2048 -d covenlabs.space -s mail

# This creates:
# - mail.private (private key - keep secret!)
# - mail.txt (public key - publish in DNS)
```

### Set Key Permissions

```bash
# Set ownership
sudo chown -R opendkim:opendkim /etc/opendkim/keys

# Restrict private key permissions
sudo chmod 600 /etc/opendkim/keys/covenlabs.space/mail.private

# Make directory secure
sudo chmod 700 /etc/opendkim/keys/covenlabs.space
```

!!! danger "Protect Private Key"
    The `mail.private` file is your secret key. Never share it or expose it publicly. If compromised, generate a new key pair.

## View Public Key

View the public key to add to DNS:

```bash
cat /etc/opendkim/keys/covenlabs.space/mail.txt
```

**Example output:**

```
mail._domainkey IN      TXT     ( "v=DKIM1; h=sha256; k=rsa; "
          "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA..." )
```

## Add DKIM Record to DNS

### For Namecheap

1. Log into Namecheap
2. Go to Domain List → Manage → Advanced DNS
3. Click **Add New Record**
4. Select **TXT Record**
5. Enter:
   - **Type**: TXT Record
   - **Host**: `mail._domainkey`
   - **Value**: The content from mail.txt (remove quotes and parentheses, make it one line)
   - **TTL**: Automatic

### Format the Value

From the `mail.txt` file, extract the content between quotes and combine into one line:

**Raw output:**
```
"v=DKIM1; h=sha256; k=rsa; "
"p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA..."
```

**DNS Value (combine into one line):**
```
v=DKIM1; h=sha256; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA...
```

!!! tip "One Line Only"
    The DNS TXT record must be on a single line. Remove all quotes, parentheses, and line breaks.

### Example

| Field | Value |
|-------|-------|
| Type | TXT |
| Host | mail._domainkey |
| Value | v=DKIM1; h=sha256; k=rsa; p=MIIBIjANBg... |
| TTL | Automatic |

## Configure Postfix for DKIM

Connect Postfix to OpenDKIM:

```bash
sudo nano /etc/postfix/main.cf
```

Ensure these lines are present (should be from Postfix installation):

```bash
# Milter configuration
milter_protocol = 2
milter_default_action = accept
smtpd_milters = inet:localhost:8891
non_smtpd_milters = inet:localhost:8891
```

### What This Does

- `milter_protocol = 2` - Use Milter protocol version 2
- `smtpd_milters` - Filter incoming SMTP mail through OpenDKIM
- `non_smtpd_milters` - Filter locally-sent mail through OpenDKIM
- `milter_default_action = accept` - Accept mail if milter fails

## Restart Services

Apply all changes:

```bash
# Restart OpenDKIM
sudo systemctl restart opendkim

# Restart Postfix
sudo systemctl restart postfix

# Check status
sudo systemctl status opendkim
sudo systemctl status postfix
```

## Verify DKIM Configuration

### 1. Check OpenDKIM is Running

```bash
# Check service status
sudo systemctl status opendkim

# Should show: active (running)
```

```bash
# Check OpenDKIM is listening
sudo netstat -tlnp | grep 8891

# Should show:
# tcp        0      0 127.0.0.1:8891          0.0.0.0:*               LISTEN      1234/opendkim
```

### 2. Test OpenDKIM Configuration

```bash
# Test configuration
sudo opendkim-testkey -d covenlabs.space -s mail -vvv

# Expected output:
# opendkim-testkey: using default configfile /etc/opendkim.conf
# opendkim-testkey: key OK
```

If you see errors, wait a few minutes for DNS propagation and try again.

### 3. Verify DNS Record

```bash
# Check DKIM record
dig mail._domainkey.covenlabs.space TXT +short

# Should show your public key
# "v=DKIM1; h=sha256; k=rsa; p=MIIBIjAN..."
```

### 4. Send Test Email

Send a test email and check headers:

```bash
# Install swaks if not already installed
sudo apt install -y swaks

# Send test email to yourself
swaks --to your-gmail@gmail.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword123!' \
      --tls
```

Check the email headers in Gmail (Show Original) for:

```
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/simple; d=covenlabs.space;
```

And verify:

```
dkim=pass
```

## Monitor DKIM

### Check Logs

```bash
# Watch OpenDKIM logs
sudo tail -f /var/log/syslog | grep opendkim

# View recent DKIM activity
sudo grep opendkim /var/log/syslog | tail -20

# Check for signing activity
sudo grep "DKIM-Signature" /var/log/mail.log
```

### Common Log Messages

**Success:**
```
opendkim[1234]: DKIM-Signature field added
```

**Failure:**
```
opendkim[1234]: key retrieval failed
opendkim[1234]: dkim_eom(): resource unavailable
```

## Common Issues

### Key Not Found in DNS

**Problem**: `opendkim-testkey` fails

**Solutions:**

1. Wait for DNS propagation (up to 30 minutes)
2. Check DNS record:
```bash
dig mail._domainkey.covenlabs.space TXT +short
```

3. Verify host field is `mail._domainkey` not `mail._domainkey.covenlabs.space`

### Permission Denied

**Problem**: "Permission denied" errors in logs

**Solution:**
```bash
# Fix permissions
sudo chown -R opendkim:opendkim /etc/opendkim
sudo chmod 700 /etc/opendkim/keys
sudo chmod 600 /etc/opendkim/keys/*/mail.private

# Restart OpenDKIM
sudo systemctl restart opendkim
```

### Signature Not Added

**Problem**: Emails don't have DKIM-Signature header

**Solutions:**

1. Check Postfix milter configuration:
```bash
postconf | grep milter
```

2. Ensure OpenDKIM is running:
```bash
sudo systemctl status opendkim
```

3. Check SigningTable:
```bash
cat /etc/opendkim/SigningTable
# Should have: *@yourdomain.com mail._domainkey.yourdomain.com
```

### OpenDKIM Won't Start

**Problem**: Service fails to start

**Solutions:**
```bash
# Check configuration
sudo opendkim -n

# Check logs for errors
sudo journalctl -u opendkim -n 50

# Verify config files exist
ls -la /etc/opendkim/TrustedHosts
ls -la /etc/opendkim/KeyTable
ls -la /etc/opendkim/SigningTable
```

## Testing DKIM with Online Tools

### 1. Mail Tester

1. Go to https://www.mail-tester.com/
2. Send email to the provided address
3. Check DKIM score (should be 10/10 for DKIM)

### 2. DKIM Validator

1. Go to https://dkimvalidator.com/
2. Note the email address
3. Send a test email to that address
4. View the results

### 3. MXToolbox DKIM Lookup

1. Go to https://mxtoolbox.com/dkim.aspx
2. Enter: `mail:covenlabs.space`
3. View DKIM record

## DKIM Configuration Files

Summary of important files:

| File | Purpose |
|------|---------|
| `/etc/opendkim.conf` | Main OpenDKIM configuration |
| `/etc/opendkim/TrustedHosts` | Hosts allowed to sign |
| `/etc/opendkim/KeyTable` | Maps selectors to keys |
| `/etc/opendkim/SigningTable` | Maps addresses to selectors |
| `/etc/opendkim/keys/domain/mail.private` | Private signing key |
| `/etc/opendkim/keys/domain/mail.txt` | Public key for DNS |

## Useful Commands

```bash
# Test DKIM key in DNS
opendkim-testkey -d covenlabs.space -s mail -vvv

# Check OpenDKIM status
sudo systemctl status opendkim

# Restart OpenDKIM
sudo systemctl restart opendkim

# View OpenDKIM logs
sudo journalctl -u opendkim -f

# Check DNS record
dig mail._domainkey.covenlabs.space TXT +short

# Test configuration
sudo opendkim -n

# Generate new keys
sudo opendkim-genkey -b 2048 -d yourdomain.com -s mail
```

## Security Best Practices

### 1. Protect Private Keys

```bash
# Ensure correct permissions
sudo chmod 600 /etc/opendkim/keys/*/mail.private
sudo chown opendkim:opendkim /etc/opendkim/keys/*/mail.private
```

### 2. Use 2048-bit Keys

Don't use 1024-bit (too weak) or 4096-bit (some DNS issues):
```bash
sudo opendkim-genkey -b 2048 -d yourdomain.com -s mail
```

### 3. Rotate Keys Periodically

Generate new keys every 6-12 months:
```bash
# Generate new keys with different selector
sudo opendkim-genkey -b 2048 -d yourdomain.com -s mail2024

# Update KeyTable and SigningTable
# Add new DNS record
# After propagation, remove old key
```

### 4. Monitor Failures

Watch for DKIM failures:
```bash
sudo grep -i dkim /var/log/mail.log | grep -i fail
```

## Advanced Configuration

### Multiple Domains

To sign emails for multiple domains:

1. Generate keys for each domain:
```bash
sudo mkdir /etc/opendkim/keys/domain1.com
sudo mkdir /etc/opendkim/keys/domain2.com
cd /etc/opendkim/keys/domain1.com
sudo opendkim-genkey -b 2048 -d domain1.com -s mail
cd /etc/opendkim/keys/domain2.com
sudo opendkim-genkey -b 2048 -d domain2.com -s mail
```

2. Add to KeyTable:
```
mail._domainkey.domain1.com domain1.com:mail:/etc/opendkim/keys/domain1.com/mail.private
mail._domainkey.domain2.com domain2.com:mail:/etc/opendkim/keys/domain2.com/mail.private
```

3. Add to SigningTable:
```
*@domain1.com mail._domainkey.domain1.com
*@domain2.com mail._domainkey.domain2.com
```

## Next Steps

After configuring DKIM:

1. [Set up DMARC](dmarc.md) - Complete email authentication
2. [Test SMTP](../testing/smtp-testing.md) - Send test emails
3. [Use Mail Tester](../testing/mail-tester.md) - Verify DKIM is working

!!! success "DKIM Configured"
    Your emails are now digitally signed! Receiving servers can verify they came from your domain and haven't been tampered with.
