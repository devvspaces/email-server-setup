# Overview

## What is an Email Server?

An email server is a system that handles sending and receiving emails. It consists of several components working together:

### Components

#### 1. SMTP Server (Postfix)
- **Purpose**: Sends outgoing emails
- **Protocol**: SMTP (Simple Mail Transfer Protocol)
- **Ports**: 25, 587 (submission), 465 (SMTPS)
- **Function**: Routes your emails to recipient mail servers

#### 2. IMAP/POP3 Server (Dovecot)
- **Purpose**: Receives incoming emails and provides authentication
- **Protocols**: IMAP, POP3
- **Ports**: 143 (IMAP), 993 (IMAPS), 110 (POP3), 995 (POP3S)
- **Function**: Stores emails and allows clients to retrieve them

#### 3. Authentication System
- **Purpose**: Verifies users can send/receive email
- **Implementation**: Dovecot SASL authentication
- **Function**: Prevents unauthorized use of your mail server

### Email Authentication Standards

Modern email servers require these authentication mechanisms:

#### SPF (Sender Policy Framework)
- Specifies which servers can send email for your domain
- Added as a TXT record in DNS
- Example: `v=spf1 mx ip4:YOUR_IP ~all`

#### DKIM (DomainKeys Identified Mail)
- Digitally signs your emails
- Proves emails haven't been tampered with
- Requires key generation and DNS TXT record

#### DMARC (Domain-based Message Authentication)
- Tells receivers what to do with failed SPF/DKIM checks
- Provides reporting on email authentication
- Added as TXT record at `_dmarc.yourdomain.com`

## Architecture Overview

```
┌─────────────────────────────────────────┐
│          Your Application               │
│     (Python, Node.js, etc.)            │
└───────────────┬─────────────────────────┘
                │ SMTP Port 587
                │ (TLS encrypted)
                ▼
┌─────────────────────────────────────────┐
│         Postfix (SMTP Server)           │
│  - Receives email from your app         │
│  - Signs with DKIM                      │
│  - Sends to recipient server            │
└───────────────┬─────────────────────────┘
                │
                ├──► Dovecot (Authentication)
                │
                └──► OpenDKIM (Signing)
                         │
                         ▼
                ┌─────────────────────┐
                │  Recipient Server   │
                │    (Gmail, etc.)    │
                └─────────────────────┘
```

## Workflow

1. **Your application** connects to `mail.yourdomain.com:587`
2. **Dovecot** authenticates the user/password
3. **Postfix** accepts the email if authenticated
4. **OpenDKIM** signs the email with your DKIM key
5. **Postfix** delivers to the recipient's mail server
6. **Recipient server** checks SPF, DKIM, DMARC
7. **Email delivered** to recipient's inbox

## Why This Setup?

This guide uses:

- **Ubuntu**: Most common Linux distribution, well-documented
- **Postfix**: Industry-standard SMTP server, reliable and secure
- **Dovecot**: Modern, secure IMAP/authentication server
- **OpenDKIM**: Widely-used DKIM implementation
- **Let's Encrypt**: Free, automated SSL certificates

## Next Steps

Continue to [Prerequisites](prerequisites.md) to check if you have everything needed to begin.
