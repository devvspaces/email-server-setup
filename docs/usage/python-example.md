# Python Email Examples

Complete Python examples for sending emails through your SMTP server.

## Prerequisites

Python 3.x with built-in modules:
- `smtplib` - SMTP protocol client
- `email` - Email message creation

No additional packages required for basic functionality!

## Basic Examples

### Simple Text Email

```python
import smtplib
from email.mime.text import MIMEText

# Email content
msg = MIMEText("This is the email body content.")
msg['Subject'] = "Test Email"
msg['From'] = "mailuser@covenlabs.space"
msg['To'] = "recipient@example.com"

# SMTP configuration
smtp_server = "mail.covenlabs.space"
smtp_port = 587
smtp_user = "mailuser"
smtp_password = "YourPassword123!"

# Send email
with smtplib.SMTP(smtp_server, smtp_port) as server:
    server.starttls()  # Enable encryption
    server.login(smtp_user, smtp_password)
    server.send_message(msg)

print("Email sent successfully!")
```

### HTML Email

```python
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart

# Create message
msg = MIMEMultipart('alternative')
msg['Subject'] = "HTML Email Test"
msg['From'] = "mailuser@covenlabs.space"
msg['To'] = "recipient@example.com"

# Plain text version (fallback)
text = "This is a plain text version of the email."
part1 = MIMEText(text, 'plain')

# HTML version
html = """
<html>
  <head></head>
  <body>
    <h1>Hello!</h1>
    <p>This is an <strong>HTML</strong> email.</p>
    <p>Here's a <a href="https://example.com">link</a>.</p>
  </body>
</html>
"""
part2 = MIMEText(html, 'html')

# Attach parts (order matters - plain text first)
msg.attach(part1)
msg.attach(part2)

# Send
with smtplib.SMTP('mail.covenlabs.space', 587) as server:
    server.starttls()
    server.login('mailuser', 'YourPassword123!')
    server.send_message(msg)

print("HTML email sent!")
```

### Email with Attachment

```python
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
from email.mime.base import MIMEBase
from email import encoders

# Create message
msg = MIMEMultipart()
msg['Subject'] = "Email with Attachment"
msg['From'] = "mailuser@covenlabs.space"
msg['To'] = "recipient@example.com"

# Email body
body = "Please find the attached file."
msg.attach(MIMEText(body, 'plain'))

# Attach file
filename = "document.pdf"
filepath = "/path/to/document.pdf"

with open(filepath, "rb") as attachment:
    part = MIMEBase('application', 'octet-stream')
    part.set_payload(attachment.read())

# Encode file in ASCII characters
encoders.encode_base64(part)

# Add header
part.add_header(
    'Content-Disposition',
    f'attachment; filename= {filename}',
)

# Attach to message
msg.attach(part)

# Send
with smtplib.SMTP('mail.covenlabs.space', 587) as server:
    server.starttls()
    server.login('mailuser', 'YourPassword123!')
    server.send_message(msg)

print("Email with attachment sent!")
```

## Advanced Examples

### Multiple Recipients

```python
import smtplib
from email.mime.text import MIMEText

msg = MIMEText("Email for multiple recipients")
msg['Subject'] = "Group Email"
msg['From'] = "mailuser@covenlabs.space"

# Multiple recipients
recipients = [
    "user1@example.com",
    "user2@example.com",
    "user3@example.com"
]

msg['To'] = ", ".join(recipients)  # Display all in To field

# Send
with smtplib.SMTP('mail.covenlabs.space', 587) as server:
    server.starttls()
    server.login('mailuser', 'YourPassword123!')
    server.sendmail(
        'mailuser@covenlabs.space',
        recipients,  # List of recipients
        msg.as_string()
    )

print(f"Email sent to {len(recipients)} recipients")
```

### CC and BCC

```python
import smtplib
from email.mime.text import MIMEText

msg = MIMEText("Email with CC and BCC")
msg['Subject'] = "Test CC/BCC"
msg['From'] = "mailuser@covenlabs.space"
msg['To'] = "primary@example.com"
msg['Cc'] = "cc-user@example.com"  # CC shows in headers

# BCC recipients (hidden from headers)
to_addrs = [
    "primary@example.com",
    "cc-user@example.com",
    "bcc1@example.com",  # BCC - won't show in email
    "bcc2@example.com"   # BCC - won't show in email
]

with smtplib.SMTP('mail.covenlabs.space', 587) as server:
    server.starttls()
    server.login('mailuser', 'YourPassword123!')
    server.sendmail(
        'mailuser@covenlabs.space',
        to_addrs,
        msg.as_string()
    )

print("Email sent with CC and BCC")
```

### Custom Headers

```python
import smtplib
from email.mime.text import MIMEText

msg = MIMEText("Email with custom headers")
msg['Subject'] = "Custom Headers Test"
msg['From'] = "mailuser@covenlabs.space"
msg['To'] = "recipient@example.com"

# Add custom headers
msg['Reply-To'] = "support@covenlabs.space"
msg['X-Priority'] = "1"  # High priority
msg['X-Custom-Header'] = "Custom Value"

with smtplib.SMTP('mail.covenlabs.space', 587) as server:
    server.starttls()
    server.login('mailuser', 'YourPassword123!')
    server.send_message(msg)

print("Email with custom headers sent!")
```

### Email with Inline Images

```python
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
from email.mime.image import MIMEImage

# Create message
msg = MIMEMultipart('related')
msg['Subject'] = "Email with Inline Image"
msg['From'] = "mailuser@covenlabs.space"
msg['To'] = "recipient@example.com"

# HTML body with image reference
html = """
<html>
  <body>
    <h1>Email with Image</h1>
    <p>Here's an inline image:</p>
    <img src="cid:image1">
  </body>
</html>
"""

msg_html = MIMEText(html, 'html')
msg.attach(msg_html)

# Attach image
with open('logo.png', 'rb') as img:
    msg_image = MIMEImage(img.read())
    msg_image.add_header('Content-ID', '<image1>')
    msg.attach(msg_image)

# Send
with smtplib.SMTP('mail.covenlabs.space', 587) as server:
    server.starttls()
    server.login('mailuser', 'YourPassword123!')
    server.send_message(msg)

print("Email with inline image sent!")
```

## Production-Ready Examples

### Using Environment Variables

```python
import smtplib
import os
from email.mime.text import MIMEText
from dotenv import load_dotenv

# Load environment variables from .env file
load_dotenv()

# Configuration from environment
SMTP_HOST = os.getenv('SMTP_HOST', 'mail.covenlabs.space')
SMTP_PORT = int(os.getenv('SMTP_PORT', '587'))
SMTP_USER = os.getenv('SMTP_USER')
SMTP_PASSWORD = os.getenv('SMTP_PASSWORD')
FROM_EMAIL = os.getenv('FROM_EMAIL', f"{SMTP_USER}@covenlabs.space")

def send_email(to, subject, body):
    """Send a simple email."""
    msg = MIMEText(body)
    msg['Subject'] = subject
    msg['From'] = FROM_EMAIL
    msg['To'] = to

    try:
        with smtplib.SMTP(SMTP_HOST, SMTP_PORT) as server:
            server.starttls()
            server.login(SMTP_USER, SMTP_PASSWORD)
            server.send_message(msg)
        return True
    except Exception as e:
        print(f"Error sending email: {e}")
        return False

# Usage
if send_email('user@example.com', 'Test', 'Hello!'):
    print("Email sent successfully")
```

### Email Helper Class

```python
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
from email.mime.base import MIMEBase
from email import encoders
from typing import List, Optional

class EmailSender:
    """Helper class for sending emails."""

    def __init__(self, smtp_host: str, smtp_port: int, username: str, password: str):
        self.smtp_host = smtp_host
        self.smtp_port = smtp_port
        self.username = username
        self.password = password
        self.from_email = f"{username}@covenlabs.space"

    def send(
        self,
        to: List[str],
        subject: str,
        body: str,
        html: Optional[str] = None,
        attachments: Optional[List[str]] = None,
        cc: Optional[List[str]] = None,
        bcc: Optional[List[str]] = None
    ) -> bool:
        """
        Send an email.

        Args:
            to: List of recipient email addresses
            subject: Email subject
            body: Plain text body
            html: Optional HTML body
            attachments: Optional list of file paths to attach
            cc: Optional list of CC recipients
            bcc: Optional list of BCC recipients

        Returns:
            True if successful, False otherwise
        """
        try:
            # Create message
            if html:
                msg = MIMEMultipart('alternative')
                msg.attach(MIMEText(body, 'plain'))
                msg.attach(MIMEText(html, 'html'))
            else:
                msg = MIMEText(body)

            msg['Subject'] = subject
            msg['From'] = self.from_email
            msg['To'] = ', '.join(to)

            if cc:
                msg['Cc'] = ', '.join(cc)

            # Collect all recipients
            all_recipients = to[:]
            if cc:
                all_recipients.extend(cc)
            if bcc:
                all_recipients.extend(bcc)

            # Add attachments
            if attachments:
                msg = MIMEMultipart('mixed')
                msg.attach(MIMEText(body, 'plain'))
                for filepath in attachments:
                    self._add_attachment(msg, filepath)

            # Send email
            with smtplib.SMTP(self.smtp_host, self.smtp_port) as server:
                server.starttls()
                server.login(self.username, self.password)
                server.sendmail(self.from_email, all_recipients, msg.as_string())

            return True

        except Exception as e:
            print(f"Error sending email: {e}")
            return False

    def _add_attachment(self, msg: MIMEMultipart, filepath: str):
        """Add a file attachment to the message."""
        import os

        filename = os.path.basename(filepath)

        with open(filepath, 'rb') as f:
            part = MIMEBase('application', 'octet-stream')
            part.set_payload(f.read())

        encoders.encode_base64(part)
        part.add_header('Content-Disposition', f'attachment; filename= {filename}')
        msg.attach(part)

# Usage
sender = EmailSender(
    smtp_host='mail.covenlabs.space',
    smtp_port=587,
    username='mailuser',
    password='YourPassword123!'
)

# Simple email
sender.send(
    to=['user@example.com'],
    subject='Hello',
    body='This is a test email'
)

# HTML email with attachment
sender.send(
    to=['user@example.com'],
    subject='Report',
    body='Please see the attached report.',
    html='<h1>Report</h1><p>Please see the attached report.</p>',
    attachments=['/path/to/report.pdf'],
    cc=['manager@example.com']
)
```

### Template-Based Emails

```python
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart
from string import Template

class EmailTemplate:
    """Email template with variable substitution."""

    def __init__(self, template_file: str):
        with open(template_file, 'r') as f:
            self.template = Template(f.read())

    def render(self, **kwargs) -> str:
        """Render template with variables."""
        return self.template.substitute(**kwargs)

# Create template file: welcome_email.html
"""
<html>
  <body>
    <h1>Welcome, $name!</h1>
    <p>Thank you for signing up for $product.</p>
    <p>Your account email is: $email</p>
    <p>
      <a href="$activation_link">Click here to activate your account</a>
    </p>
  </body>
</html>
"""

# Usage
def send_welcome_email(user_email: str, user_name: str):
    template = EmailTemplate('welcome_email.html')

    html_body = template.render(
        name=user_name,
        product="Our Awesome Service",
        email=user_email,
        activation_link=f"https://example.com/activate?email={user_email}"
    )

    msg = MIMEMultipart('alternative')
    msg['Subject'] = "Welcome!"
    msg['From'] = "mailuser@covenlabs.space"
    msg['To'] = user_email

    msg.attach(MIMEText("Welcome! Please activate your account.", 'plain'))
    msg.attach(MIMEText(html_body, 'html'))

    with smtplib.SMTP('mail.covenlabs.space', 587) as server:
        server.starttls()
        server.login('mailuser', 'YourPassword123!')
        server.send_message(msg)

# Send welcome email
send_welcome_email('newuser@example.com', 'John Doe')
```

## Error Handling

### Robust Error Handling

```python
import smtplib
from email.mime.text import MIMEText
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

def send_email_safe(to: str, subject: str, body: str) -> bool:
    """Send email with comprehensive error handling."""

    msg = MIMEText(body)
    msg['Subject'] = subject
    msg['From'] = "mailuser@covenlabs.space"
    msg['To'] = to

    try:
        with smtplib.SMTP('mail.covenlabs.space', 587, timeout=10) as server:
            server.set_debuglevel(0)  # Set to 1 for verbose output
            server.starttls()
            server.login('mailuser', 'YourPassword123!')
            server.send_message(msg)

        logger.info(f"Email sent successfully to {to}")
        return True

    except smtplib.SMTPAuthenticationError:
        logger.error("Authentication failed. Check username/password.")
        return False

    except smtplib.SMTPRecipientsRefused:
        logger.error(f"Recipient {to} was refused.")
        return False

    except smtplib.SMTPException as e:
        logger.error(f"SMTP error occurred: {e}")
        return False

    except ConnectionError:
        logger.error("Could not connect to SMTP server.")
        return False

    except TimeoutError:
        logger.error("Connection to SMTP server timed out.")
        return False

    except Exception as e:
        logger.error(f"Unexpected error: {e}")
        return False

# Usage
if send_email_safe('user@example.com', 'Test', 'Hello'):
    print("Success!")
else:
    print("Failed to send email")
```

### Retry Logic

```python
import smtplib
from email.mime.text import MIMEText
import time

def send_email_with_retry(to: str, subject: str, body: str, max_retries: int = 3) -> bool:
    """Send email with automatic retry on failure."""

    msg = MIMEText(body)
    msg['Subject'] = subject
    msg['From'] = "mailuser@covenlabs.space"
    msg['To'] = to

    for attempt in range(max_retries):
        try:
            with smtplib.SMTP('mail.covenlabs.space', 587, timeout=10) as server:
                server.starttls()
                server.login('mailuser', 'YourPassword123!')
                server.send_message(msg)

            print(f"Email sent successfully on attempt {attempt + 1}")
            return True

        except Exception as e:
            print(f"Attempt {attempt + 1} failed: {e}")

            if attempt < max_retries - 1:
                wait_time = 2 ** attempt  # Exponential backoff
                print(f"Waiting {wait_time} seconds before retry...")
                time.sleep(wait_time)
            else:
                print("Max retries reached. Email not sent.")
                return False

# Usage
send_email_with_retry('user@example.com', 'Test', 'Hello', max_retries=3)
```

## Testing

### Mock SMTP for Testing

```python
import smtplib
from email.mime.text import MIMEText
from unittest.mock import MagicMock, patch

def send_email(to: str, subject: str, body: str) -> bool:
    """Send an email."""
    msg = MIMEText(body)
    msg['Subject'] = subject
    msg['From'] = "mailuser@covenlabs.space"
    msg['To'] = to

    try:
        with smtplib.SMTP('mail.covenlabs.space', 587) as server:
            server.starttls()
            server.login('mailuser', 'password')
            server.send_message(msg)
        return True
    except:
        return False

# Test with mock
def test_send_email():
    with patch('smtplib.SMTP') as mock_smtp:
        # Create mock instance
        mock_server = MagicMock()
        mock_smtp.return_value.__enter__.return_value = mock_server

        # Send email
        result = send_email('test@example.com', 'Test', 'Body')

        # Verify
        assert result == True
        mock_server.starttls.assert_called_once()
        mock_server.login.assert_called_once_with('mailuser', 'password')
        mock_server.send_message.assert_called_once()

test_send_email()
print("Test passed!")
```

## Configuration File

### config.py

```python
import os
from dataclasses import dataclass

@dataclass
class EmailConfig:
    """Email configuration."""
    smtp_host: str = os.getenv('SMTP_HOST', 'mail.covenlabs.space')
    smtp_port: int = int(os.getenv('SMTP_PORT', '587'))
    smtp_user: str = os.getenv('SMTP_USER', 'mailuser')
    smtp_password: str = os.getenv('SMTP_PASSWORD', '')
    from_email: str = os.getenv('FROM_EMAIL', 'mailuser@covenlabs.space')
    from_name: str = os.getenv('FROM_NAME', 'My Application')

    @property
    def from_address(self) -> str:
        return f'"{self.from_name}" <{self.from_email}>'
```

## Best Practices

1. **Use environment variables** for credentials
2. **Implement error handling** for all SMTP operations
3. **Use connection context managers** (`with` statement)
4. **Validate email addresses** before sending
5. **Include both plain text and HTML** versions
6. **Test thoroughly** before production use
7. **Implement logging** for debugging
8. **Use retry logic** for transient failures
9. **Set reasonable timeouts** to avoid hanging
10. **Never hardcode passwords** in source code

## Next Steps

- [Connection Details](connection-details.md) - SMTP settings reference
- [Creating Users](creating-users.md) - Add more email users
- [Troubleshooting](../reference/troubleshooting.md) - Fix common issues

!!! tip "Ready to Use"
    Copy any of these examples and adapt them to your needs. Replace credentials with your actual values!
