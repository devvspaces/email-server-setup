# Email Server Setup Guide

A comprehensive, step-by-step guide for setting up a production-ready email server on AWS using Postfix, Dovecot, and OpenDKIM.

## Overview

This documentation provides complete instructions for:

- Setting up an SMTP server with Postfix
- Configuring authentication with Dovecot
- Implementing SSL/TLS encryption with Let's Encrypt
- Setting up email authentication (SPF, DKIM, DMARC)
- Testing and verifying your email server
- Using your mail server from applications

## Features

- **Complete Setup Guide**: From AWS instance to sending emails
- **Well-Documented Steps**: Each step explained in detail
- **DNS Configuration**: Comprehensive DNS record setup
- **Security Best Practices**: SSL/TLS, authentication, and hardening
- **Email Authentication**: SPF, DKIM, and DMARC implementation
- **Testing & Verification**: Multiple ways to test your setup
- **Troubleshooting**: Common issues and solutions
- **Code Examples**: Python and other language examples

## Documentation Structure

```
docs/
├── getting-started/      # Prerequisites and initial setup
│   ├── overview.md
│   ├── prerequisites.md
│   └── aws-setup.md
├── dns/                  # DNS configuration
│   ├── overview.md
│   ├── a-mx-records.md
│   ├── spf-record.md
│   └── ptr-record.md
├── installation/         # Mail server installation
│   ├── initial-setup.md
│   ├── postfix.md
│   ├── dovecot.md
│   └── dovecot-explained.md
├── security/            # SSL/TLS setup
│   └── ssl-tls.md
├── authentication/      # Email authentication
│   ├── dkim.md
│   ├── dmarc.md
│   └── spf-explained.md
├── testing/             # Testing and verification
│   ├── smtp-testing.md
│   ├── verification.md
│   └── mail-tester.md
├── usage/               # Using your mail server
│   ├── connection-details.md
│   ├── python-example.md
│   └── creating-users.md
└── reference/           # Quick reference and troubleshooting
    ├── quick-reference.md
    ├── troubleshooting.md
    ├── important-files.md
    └── ports.md
```

## Quick Start

### View Documentation Locally

1. **Clone this repository**:
   ```bash
   git clone https://github.com/yourusername/email-server-setup.git
   cd email-server-setup
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Serve documentation locally**:
   ```bash
   mkdocs serve
   ```

4. **Open your browser**:
   Navigate to `http://127.0.0.1:8000`

### Build Static Site

To build a static HTML version:

```bash
mkdocs build
```

The site will be generated in the `site/` directory.

### Deploy to GitHub Pages

To deploy to GitHub Pages:

```bash
mkdocs gh-deploy
```

## What You'll Build

By following this guide, you'll create a complete email server with:

- ✅ **Postfix** - SMTP server for sending emails
- ✅ **Dovecot** - Authentication and IMAP server
- ✅ **OpenDKIM** - DKIM email signing
- ✅ **Let's Encrypt** - Free SSL/TLS certificates
- ✅ **SPF** - Sender Policy Framework
- ✅ **DMARC** - Email authentication and reporting
- ✅ **Secure Configuration** - Following best practices

## Prerequisites

Before you begin, you'll need:

- AWS EC2 instance (Ubuntu 20.04/22.04)
- A domain name
- DNS management access
- Basic Linux command-line knowledge

See the [Prerequisites](docs/getting-started/prerequisites.md) page for complete details.

## Usage Examples

### SMTP Connection

```python
import smtplib
from email.mime.text import MIMEText

smtp_server = "mail.yourdomain.com"
smtp_port = 587
username = "mailuser"
password = "your_password"

msg = MIMEText("Email body")
msg['Subject'] = 'Test Email'
msg['From'] = 'mailuser@yourdomain.com'
msg['To'] = 'recipient@example.com'

server = smtplib.SMTP(smtp_server, smtp_port)
server.starttls()
server.login(username, password)
server.send_message(msg)
server.quit()
```

More examples in [Python Examples](docs/usage/python-example.md).

## Technologies Used

- **MkDocs** - Documentation framework
- **Material for MkDocs** - Beautiful theme
- **Postfix** - SMTP server
- **Dovecot** - IMAP/Authentication server
- **OpenDKIM** - DKIM signing
- **Let's Encrypt** - SSL certificates

## Contributing

Contributions are welcome! If you find errors or want to improve the documentation:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## Resources

- [Postfix Documentation](http://www.postfix.org/documentation.html)
- [Dovecot Documentation](https://doc.dovecot.org/)
- [Let's Encrypt](https://letsencrypt.org/)
- [MkDocs](https://www.mkdocs.org/)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)

## License

This documentation is provided as-is for educational purposes.

## Support

For issues or questions:

- Check the [Troubleshooting](docs/reference/troubleshooting.md) guide
- Review [Common Issues](docs/reference/troubleshooting.md)
- Open an issue on GitHub

---

**Note**: This guide focuses on setting up a mail server for sending transactional emails. For a full email hosting solution with mailboxes, additional configuration may be needed.
