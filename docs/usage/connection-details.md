# SMTP Connection Details

Complete connection details for using your email server with applications, email clients, and code.

## Quick Reference

| Setting | Value |
|---------|-------|
| **SMTP Server** | mail.covenlabs.space |
| **SMTP Port** | 587 (recommended) or 465 |
| **Encryption** | STARTTLS (587) or SSL/TLS (465) |
| **Authentication** | Required (LOGIN or PLAIN) |
| **Username** | mailuser@covenlabs.space or mailuser |
| **Password** | Your mail user password |

## SMTP Settings Explained

### Server Address

```
mail.covenlabs.space
```

- Use the **hostname**, not the IP address
- Must match your SSL certificate
- Must resolve to your server's IP

### Port Options

| Port | Protocol | Encryption | When to Use |
|------|----------|------------|-------------|
| **587** | Submission | STARTTLS | **Recommended** - Modern standard |
| 465 | SMTPS | SSL/TLS | Legacy, but still supported |
| 25 | SMTP | None/STARTTLS | Server-to-server only (not for clients) |

!!! tip "Use Port 587"
    Port 587 with STARTTLS is the modern standard and widely supported. Use this unless you have a specific reason not to.

### Encryption Methods

**STARTTLS (Port 587):**
- Starts as plain connection
- Upgrades to encrypted (TLS)
- Most compatible
- **Recommended**

**SSL/TLS (Port 465):**
- Encrypted from start
- Legacy but still supported
- Some older clients require this

**None (Not Recommended):**
- No encryption
- Passwords sent in plain text
- Should not be used

### Authentication

**Required:** Yes, always

**Methods Supported:**
- `PLAIN` - Username/password in base64
- `LOGIN` - Similar to PLAIN
- Both work over TLS

**Username Format:**

Either of these work:
```
mailuser
mailuser@covenlabs.space
```

Most applications accept just the username part.

## Configuration Examples

### Email Clients

#### Gmail (Web) - Send Mail As

1. **Settings** → **Accounts and Import**
2. **Add another email address**
3. Enter:
   - Name: Your Name
   - Email: mailuser@covenlabs.space
4. **Next Step** → **SMTP Settings**:
   - SMTP Server: `mail.covenlabs.space`
   - Port: `587`
   - Username: `mailuser`
   - Password: Your password
   - Secured connection: TLS

#### Gmail (Mobile App)

Gmail mobile app doesn't support custom SMTP directly. Use the web interface or a different email client.

#### Apple Mail (macOS/iOS)

**Settings:**
- **Outgoing Mail Server:** mail.covenlabs.space
- **Port:** 587
- **Use SSL:** Yes (STARTTLS)
- **Authentication:** Password
- **Username:** mailuser
- **Password:** Your password

#### Outlook (Desktop)

**File** → **Add Account** → **Manual Setup**:

- **Account Type:** POP or IMAP
- **Incoming:** (if needed) mail.covenlabs.space
- **Outgoing (SMTP):** mail.covenlabs.space
- **Port:** 587
- **Encryption:** STARTTLS
- **Authentication:** Yes
- **Username:** mailuser@covenlabs.space
- **Password:** Your password

#### Thunderbird

**Tools** → **Account Settings** → **Outgoing Server (SMTP)**:

- **Server Name:** mail.covenlabs.space
- **Port:** 587
- **Connection Security:** STARTTLS
- **Authentication Method:** Normal password
- **Username:** mailuser

### Programming Languages

#### Python (smtplib)

```python
import smtplib
from email.mime.text import MIMEText

# Create message
msg = MIMEText("Email body content")
msg['Subject'] = "Test Subject"
msg['From'] = "mailuser@covenlabs.space"
msg['To'] = "recipient@example.com"

# Send via SMTP
with smtplib.SMTP('mail.covenlabs.space', 587) as server:
    server.starttls()
    server.login('mailuser', 'your_password')
    server.send_message(msg)
```

See [Python Example](python-example.md) for more details.

#### Node.js (Nodemailer)

```javascript
const nodemailer = require('nodemailer');

const transporter = nodemailer.createTransport({
  host: 'mail.covenlabs.space',
  port: 587,
  secure: false, // true for 465, false for 587
  auth: {
    user: 'mailuser',
    pass: 'your_password'
  }
});

transporter.sendMail({
  from: 'mailuser@covenlabs.space',
  to: 'recipient@example.com',
  subject: 'Test Subject',
  text: 'Email body content'
});
```

#### PHP (PHPMailer)

```php
<?php
use PHPMailer\PHPMailer\PHPMailer;

$mail = new PHPMailer(true);

$mail->isSMTP();
$mail->Host = 'mail.covenlabs.space';
$mail->SMTPAuth = true;
$mail->Username = 'mailuser';
$mail->Password = 'your_password';
$mail->SMTPSecure = PHPMailer::ENCRYPTION_STARTTLS;
$mail->Port = 587;

$mail->setFrom('mailuser@covenlabs.space', 'Your Name');
$mail->addAddress('recipient@example.com');
$mail->Subject = 'Test Subject';
$mail->Body = 'Email body content';

$mail->send();
?>
```

#### Ruby (Mail gem)

```ruby
require 'mail'

Mail.defaults do
  delivery_method :smtp, {
    address: 'mail.covenlabs.space',
    port: 587,
    user_name: 'mailuser',
    password: 'your_password',
    authentication: 'plain',
    enable_starttls_auto: true
  }
end

Mail.deliver do
  from    'mailuser@covenlabs.space'
  to      'recipient@example.com'
  subject 'Test Subject'
  body    'Email body content'
end
```

#### Java (JavaMail)

```java
import java.util.Properties;
import javax.mail.*;
import javax.mail.internet.*;

Properties props = new Properties();
props.put("mail.smtp.host", "mail.covenlabs.space");
props.put("mail.smtp.port", "587");
props.put("mail.smtp.auth", "true");
props.put("mail.smtp.starttls.enable", "true");

Session session = Session.getInstance(props, new Authenticator() {
    protected PasswordAuthentication getPasswordAuthentication() {
        return new PasswordAuthentication("mailuser", "your_password");
    }
});

Message message = new MimeMessage(session);
message.setFrom(new InternetAddress("mailuser@covenlabs.space"));
message.setRecipients(Message.RecipientType.TO,
    InternetAddress.parse("recipient@example.com"));
message.setSubject("Test Subject");
message.setText("Email body content");

Transport.send(message);
```

#### Go (net/smtp)

```go
package main

import (
    "net/smtp"
)

func main() {
    auth := smtp.PlainAuth("", "mailuser", "your_password", "mail.covenlabs.space")

    to := []string{"recipient@example.com"}
    msg := []byte("To: recipient@example.com\r\n" +
        "Subject: Test Subject\r\n" +
        "\r\n" +
        "Email body content\r\n")

    smtp.SendMail("mail.covenlabs.space:587", auth,
        "mailuser@covenlabs.space", to, msg)
}
```

### Web Applications

#### WordPress (WP Mail SMTP Plugin)

1. Install WP Mail SMTP plugin
2. Settings:
   - **Mailer:** Other SMTP
   - **SMTP Host:** mail.covenlabs.space
   - **SMTP Port:** 587
   - **Encryption:** TLS
   - **Authentication:** On
   - **Username:** mailuser@covenlabs.space
   - **Password:** Your password
   - **From Email:** mailuser@covenlabs.space
   - **From Name:** Your Name

#### Laravel (.env)

```bash
MAIL_MAILER=smtp
MAIL_HOST=mail.covenlabs.space
MAIL_PORT=587
MAIL_USERNAME=mailuser
MAIL_PASSWORD=your_password
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=mailuser@covenlabs.space
MAIL_FROM_NAME="${APP_NAME}"
```

#### Django (settings.py)

```python
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'mail.covenlabs.space'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = 'mailuser'
EMAIL_HOST_PASSWORD = 'your_password'
DEFAULT_FROM_EMAIL = 'mailuser@covenlabs.space'
```

#### Rails (config/environments/production.rb)

```ruby
config.action_mailer.delivery_method = :smtp
config.action_mailer.smtp_settings = {
  address: 'mail.covenlabs.space',
  port: 587,
  domain: 'covenlabs.space',
  user_name: 'mailuser',
  password: 'your_password',
  authentication: 'plain',
  enable_starttls_auto: true
}
```

### Command Line Tools

#### sendmail

```bash
echo "Subject: Test Email

This is the email body." | sendmail -v recipient@example.com
```

#### mail

```bash
echo "Email body" | mail -s "Test Subject" recipient@example.com
```

#### swaks

```bash
swaks --to recipient@example.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'your_password' \
      --tls \
      --header "Subject: Test Email" \
      --body "Email body content"
```

## Advanced Configuration

### Custom From Address

Some applications let you set a custom From address:

```
From: "Your Name" <mailuser@covenlabs.space>
```

Or send from different addresses (if user exists):

```
From: support@covenlabs.space
From: noreply@covenlabs.space
```

Make sure to create these users first. See [Creating Users](creating-users.md).

### Reply-To Address

Set a different reply address:

```
From: noreply@covenlabs.space
Reply-To: support@covenlabs.space
```

### Multiple Recipients

Most libraries support multiple recipients:

```python
# Python
msg['To'] = "user1@example.com, user2@example.com"

# Or
server.sendmail(from_addr, ['user1@example.com', 'user2@example.com'], msg)
```

### CC and BCC

```python
# Python
msg['Cc'] = "cc@example.com"

# BCC is sent in envelope, not headers
server.sendmail(
    from_addr,
    ['to@example.com', 'bcc@example.com'],
    msg.as_string()
)
```

## Security Considerations

### Never Hardcode Passwords

**Bad:**
```python
password = "MyPassword123!"  # DON'T DO THIS
```

**Good:**
```python
import os
password = os.environ.get('SMTP_PASSWORD')
```

### Use Environment Variables

```bash
# .env file
SMTP_HOST=mail.covenlabs.space
SMTP_PORT=587
SMTP_USER=mailuser
SMTP_PASS=your_password
```

Load in your application:
```python
from dotenv import load_dotenv
import os

load_dotenv()

smtp_host = os.getenv('SMTP_HOST')
smtp_user = os.getenv('SMTP_USER')
smtp_pass = os.getenv('SMTP_PASS')
```

### Use App-Specific Passwords

For production, consider creating separate users:

```bash
# Production app
mailuser_prod

# Development app
mailuser_dev

# Different service
mailuser_notifications
```

## Troubleshooting Connection Issues

### Connection Refused

**Error:** `Connection refused`

**Causes:**
- Port not open in firewall
- Postfix not running
- Wrong hostname/port

**Check:**
```bash
# Test connectivity
telnet mail.covenlabs.space 587

# Check Postfix
sudo systemctl status postfix
```

### Authentication Failed

**Error:** `Authentication failed` or `535 5.7.8`

**Causes:**
- Wrong username/password
- Dovecot not running
- Auth not configured

**Check:**
```bash
# Test authentication
doveadm auth test mailuser

# Check Dovecot
sudo systemctl status dovecot
```

### SSL/TLS Errors

**Error:** `SSL certificate verify failed`

**Causes:**
- Self-signed certificate
- Certificate expired
- Wrong certificate

**Check:**
```bash
# Test SSL
openssl s_client -connect mail.covenlabs.space:587 -starttls smtp

# Check certificate
sudo certbot certificates
```

### Relay Access Denied

**Error:** `Relay access denied`

**Cause:** Not authenticated

**Solution:** Ensure authentication is enabled in your client.

## Testing Connections

### Quick Test

```bash
# From command line
swaks --to test@gmail.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'your_password' \
      --tls
```

### From Your Application

Create a test script:

```python
# test_smtp.py
import smtplib

try:
    with smtplib.SMTP('mail.covenlabs.space', 587) as server:
        server.starttls()
        server.login('mailuser', 'your_password')
        print("✓ Connection successful!")
except Exception as e:
    print(f"✗ Error: {e}")
```

Run:
```bash
python test_smtp.py
```

## Rate Limits

Default Postfix settings allow:

- **Connection rate:** 30 connections per minute from same IP
- **Message size:** 50 MB
- **Recipients:** Unlimited (but be reasonable)

To modify, edit `/etc/postfix/main.cf`:

```bash
# Connection limits
smtpd_client_connection_count_limit = 10
smtpd_client_connection_rate_limit = 30

# Message size (in bytes)
message_size_limit = 52428800  # 50 MB
```

## Best Practices

1. **Always use encryption** - Use port 587 with STARTTLS
2. **Secure credentials** - Use environment variables
3. **Test thoroughly** - Test before deploying to production
4. **Monitor logs** - Watch for authentication failures
5. **Rate limiting** - Don't send too many emails too quickly
6. **Valid From address** - Use actual mailboxes that exist
7. **Handle errors** - Implement retry logic for failures

## Next Steps

- [Python Example](python-example.md) - Detailed Python code examples
- [Creating Users](creating-users.md) - Add more mail users
- [Troubleshooting](../reference/troubleshooting.md) - Fix connection issues

!!! tip "Save These Details"
    Bookmark this page or save the connection details in your password manager for easy access.
