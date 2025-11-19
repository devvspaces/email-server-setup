# Testing SMTP

Comprehensive guide to testing your email server's SMTP functionality.

## Why Test?

Before using your email server in production, you should verify:

- ✓ SMTP server is accessible
- ✓ Authentication works
- ✓ TLS/SSL encryption is working
- ✓ Emails are actually delivered
- ✓ SPF, DKIM, and DMARC pass
- ✓ Emails reach inbox (not spam)

## Testing Tools

### 1. telnet

Basic connectivity testing:

```bash
# Install telnet if needed
sudo apt install telnet -y

# Test SMTP port 25
telnet mail.covenlabs.space 25

# Test submission port 587
telnet mail.covenlabs.space 587
```

**Expected output:**
```
Trying 35.179.234.59...
Connected to mail.covenlabs.space.
Escape character is '^]'.
220 mail.covenlabs.space ESMTP Postfix (Ubuntu)
```

Type `QUIT` to exit.

### 2. openssl

Test TLS connections:

```bash
# Test STARTTLS on port 587
openssl s_client -connect mail.covenlabs.space:587 -starttls smtp

# Test direct SSL on port 465 (if configured)
openssl s_client -connect mail.covenlabs.space:465

# Test IMAP SSL on port 993
openssl s_client -connect mail.covenlabs.space:993
```

**What to look for:**
- `Verify return code: 0 (ok)` - SSL certificate is valid
- Certificate details showing Let's Encrypt
- No errors about self-signed certificates

### 3. swaks

Swiss Army Knife for SMTP - the best testing tool:

```bash
# Install swaks
sudo apt install swaks -y

# Basic test (unauthenticated)
swaks --to recipient@example.com \
      --from sender@covenlabs.space \
      --server mail.covenlabs.space

# Authenticated test with TLS
swaks --to recipient@gmail.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword123!' \
      --tls
```

### 4. mailutils

Send email from command line:

```bash
# Install mailutils
sudo apt install mailutils -y

# Send test email
echo "This is a test email" | mail -s "Test Subject" recipient@gmail.com
```

## Step-by-Step Testing

### Test 1: Port Accessibility

Verify ports are accessible from the internet:

```bash
# From your LOCAL computer (not the server)
telnet mail.covenlabs.space 25
telnet mail.covenlabs.space 587
```

If connection fails:
- Check AWS Security Group rules
- Verify port 25 and 587 are open
- Confirm server is running

### Test 2: SMTP Banner

Check the SMTP greeting:

```bash
telnet mail.covenlabs.space 25
```

**Expected:**
```
220 mail.covenlabs.space ESMTP Postfix (Ubuntu)
```

Type `QUIT` to exit.

### Test 3: EHLO Command

Test extended SMTP features:

```bash
telnet mail.covenlabs.space 587
```

Type:
```
EHLO test.example.com
```

**Expected output:**
```
250-mail.covenlabs.space
250-PIPELINING
250-SIZE 52428800
250-VRFY
250-ETRN
250-STARTTLS
250-AUTH PLAIN LOGIN
250-AUTH=PLAIN LOGIN
250-ENHANCEDSTATUSCODES
250-8BITMIME
250-DSN
250 SMTPUTF8
```

Look for:
- `STARTTLS` - TLS is available
- `AUTH PLAIN LOGIN` - Authentication is enabled

Type `QUIT` to exit.

### Test 4: TLS Connection

Verify SSL/TLS is working:

```bash
openssl s_client -connect mail.covenlabs.space:587 -starttls smtp
```

**Look for:**
```
Verify return code: 0 (ok)
```

And certificate details:
```
subject=CN = mail.covenlabs.space
issuer=C = US, O = Let's Encrypt, CN = R3
```

Press Ctrl+C to exit.

### Test 5: Authentication

Test SMTP authentication:

```bash
# Generate base64 credentials
printf '\0mailuser\0YourPassword123!' | base64

# Output: AG1haWx1c2VyAFlvdXJQYXNzd29yZDEyMyE=
```

Connect and authenticate:

```bash
openssl s_client -connect mail.covenlabs.space:587 -starttls smtp
```

Type:
```
EHLO test
AUTH PLAIN AG1haWx1c2VyAFlvdXJQYXNzd29yZDEyMyE=
QUIT
```

**Expected:**
```
235 2.7.0 Authentication successful
```

If you see this, authentication works!

### Test 6: Send Email with swaks

Send a complete test email:

```bash
swaks --to your-email@gmail.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword123!' \
      --tls \
      --header "Subject: Test Email" \
      --body "This is a test email from my new mail server!"
```

**Expected output:**
```
*** CONNECTED to mail.covenlabs.space:587
<-  220 mail.covenlabs.space ESMTP Postfix (Ubuntu)
 -> EHLO ...
<-  250-mail.covenlabs.space
...
 -> AUTH LOGIN
<-  334 VXNlcm5hbWU6
 -> bWFpbHVzZXI=
<-  334 UGFzc3dvcmQ6
 -> WW91clBhc3N3b3JkMTIzIQ==
<-  235 2.7.0 Authentication successful
...
<-  250 2.0.0 Ok: queued as ABCD1234
 -> QUIT
<-  221 2.0.0 Bye
```

Key line: `250 2.0.0 Ok: queued` means email was accepted!

### Test 7: Check Email Delivery

Check if the email actually arrived:

1. Wait 1-2 minutes
2. Check recipient inbox
3. Check spam folder if not in inbox
4. View email headers (Show Original in Gmail)

## Checking Email Headers

### In Gmail

1. Open the email
2. Click three dots (⋮)
3. Select "Show original"
4. Look for authentication results

**What to check:**

```
Received-SPF: pass
Authentication-Results:
  spf=pass
  dkim=pass
  dmarc=pass
```

### Header Breakdown

**SPF:**
```
Received-SPF: pass (google.com: domain of mailuser@covenlabs.space
designates 35.179.234.59 as permitted sender)
```

**DKIM:**
```
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/simple; d=covenlabs.space;
  s=mail; ...
dkim=pass header.d=covenlabs.space
```

**DMARC:**
```
dmarc=pass (p=NONE sp=NONE dis=NONE) header.from=covenlabs.space
```

## Advanced Testing

### Test with Custom Headers

```bash
swaks --to test@gmail.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword123!' \
      --tls \
      --header "Subject: Test with Custom Headers" \
      --header "X-Custom-Header: Test Value" \
      --body "Testing custom headers"
```

### Test with HTML Email

```bash
swaks --to test@gmail.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword123!' \
      --tls \
      --header "Subject: HTML Test" \
      --header "Content-Type: text/html" \
      --body "<h1>Hello</h1><p>This is an HTML email</p>"
```

### Test with Attachments

```bash
# Create a test file
echo "Test attachment content" > /tmp/test.txt

# Send with attachment
swaks --to test@gmail.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword123!' \
      --tls \
      --header "Subject: Test with Attachment" \
      --body "Email with attachment" \
      --attach /tmp/test.txt
```

## Testing from Different Locations

### From the Server Itself

```bash
# SSH into your server
ssh ubuntu@mail.covenlabs.space

# Send from localhost
swaks --to test@gmail.com \
      --from mailuser@covenlabs.space \
      --server localhost \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword123!' \
      --tls
```

### From Your Local Computer

```bash
# From your laptop/desktop
swaks --to test@gmail.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword123!' \
      --tls
```

### From a Different Server

Test that it's accessible from anywhere:

```bash
# From another server or cloud shell
telnet mail.covenlabs.space 587
```

## Common Test Results

### Success Indicators

✓ **Connection accepted:**
```
220 mail.covenlabs.space ESMTP Postfix
```

✓ **Authentication successful:**
```
235 2.7.0 Authentication successful
```

✓ **Email accepted:**
```
250 2.0.0 Ok: queued as ABCD1234
```

✓ **Email delivered:**
- Email appears in inbox
- All headers show "pass"

### Error Messages

❌ **Connection refused:**
```
telnet: Unable to connect to remote host: Connection refused
```

**Solutions:**
- Check server is running
- Verify port is open in Security Group
- Confirm Postfix is running: `sudo systemctl status postfix`

❌ **Authentication failed:**
```
535 5.7.8 Error: authentication failed
```

**Solutions:**
- Check username/password
- Verify Dovecot is running
- Check `/var/log/mail.log` for details

❌ **Relay access denied:**
```
554 5.7.1 Relay access denied
```

**Solutions:**
- Must authenticate before sending
- Check `mynetworks` in Postfix config
- Ensure `permit_sasl_authenticated` is set

❌ **TLS error:**
```
STARTTLS failed: certificate verify failed
```

**Solutions:**
- Check SSL certificate is valid
- Ensure using `fullchain.pem` not `cert.pem`
- Verify Let's Encrypt renewal

## Monitoring Test Emails

Watch logs in real-time while testing:

```bash
# In one terminal, watch logs
sudo tail -f /var/log/mail.log

# In another terminal, send test email
swaks --to test@gmail.com ...
```

**Look for in logs:**

**Successful delivery:**
```
postfix/smtpd[1234]: connect from unknown[1.2.3.4]
postfix/smtpd[1234]: 12345: client=unknown[1.2.3.4], sasl_method=PLAIN, sasl_username=mailuser
opendkim[5678]: 12345: DKIM-Signature field added
postfix/qmgr[1234]: 12345: from=<mailuser@covenlabs.space>, size=512, nrcpt=1
postfix/smtp[1234]: 12345: to=<test@gmail.com>, relay=gmail-smtp-in.l.google.com[142.251.10.27]:25, delay=2.3, status=sent (250 2.0.0 OK)
```

**Authentication failure:**
```
postfix/smtpd[1234]: warning: unknown[1.2.3.4]: SASL PLAIN authentication failed
```

## Performance Testing

### Test Multiple Emails

```bash
# Send 10 test emails
for i in {1..10}; do
  swaks --to test@gmail.com \
        --from mailuser@covenlabs.space \
        --server mail.covenlabs.space \
        --port 587 \
        --auth LOGIN \
        --auth-user mailuser \
        --auth-password 'YourPassword123!' \
        --tls \
        --header "Subject: Test Email $i" \
        --body "This is test email number $i"
  sleep 1
done
```

### Check Queue

```bash
# View mail queue
mailq

# Or
postqueue -p

# Should show: "Mail queue is empty"
```

## Testing Checklist

Before moving to production:

- [ ] Port 25 accessible
- [ ] Port 587 accessible
- [ ] SMTP banner shows correct hostname
- [ ] TLS/STARTTLS working
- [ ] SSL certificate valid (not self-signed)
- [ ] Authentication working
- [ ] Can send email via swaks
- [ ] Email reaches inbox (not spam)
- [ ] SPF passes
- [ ] DKIM passes
- [ ] DMARC passes
- [ ] Logs show no errors
- [ ] Queue is empty after sending
- [ ] Works from external locations

## Troubleshooting Tests

### Test DNS Resolution

```bash
# Check A record
dig mail.covenlabs.space +short

# Check MX record
dig covenlabs.space MX +short

# Check SPF
dig covenlabs.space TXT +short | grep spf

# Check DKIM
dig mail._domainkey.covenlabs.space TXT +short

# Check DMARC
dig _dmarc.covenlabs.space TXT +short
```

### Test from External DNS

```bash
# Use Google DNS
dig @8.8.8.8 mail.covenlabs.space +short

# Use Cloudflare DNS
dig @1.1.1.1 mail.covenlabs.space +short
```

### Test Port Connectivity

```bash
# Test from external service
# https://www.yougetsignal.com/tools/open-ports/

# Or use nc (netcat)
nc -zv mail.covenlabs.space 587

# Expected: Connection succeeded
```

## Next Steps

After successful testing:

1. [Verification](verification.md) - Complete verification checklist
2. [Mail Tester](mail-tester.md) - Get your email score
3. [Connection Details](../usage/connection-details.md) - Use in your applications

## Quick Reference

```bash
# Test connectivity
telnet mail.covenlabs.space 587

# Test TLS
openssl s_client -connect mail.covenlabs.space:587 -starttls smtp

# Send test email
swaks --to test@gmail.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword123!' \
      --tls

# Watch logs
sudo tail -f /var/log/mail.log

# Check queue
mailq

# Check DNS
dig covenlabs.space MX +short
dig mail._domainkey.covenlabs.space TXT +short
dig _dmarc.covenlabs.space TXT +short
```

!!! success "Testing Complete"
    Once all tests pass, your email server is ready for production use!
