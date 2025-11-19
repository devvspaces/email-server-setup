# SPF Explained

A comprehensive explanation of SPF (Sender Policy Framework), how it works, and why it's critical for email authentication.

## What is SPF?

SPF (Sender Policy Framework) is a DNS-based email authentication method that specifies which mail servers are authorized to send email on behalf of your domain.

```
┌───────────────────────────────────────┐
│  Sender: you@covenlabs.space          │
│  Sent from: 35.179.234.59             │
└──────────────┬────────────────────────┘
               │
               ▼
┌───────────────────────────────────────┐
│  Receiving Mail Server                │
│  (Gmail, Outlook, etc.)               │
└──────────────┬────────────────────────┘
               │
               ▼ Query DNS
┌───────────────────────────────────────┐
│  DNS SPF Record for covenlabs.space   │
│  "v=spf1 ip4:35.179.234.59 ~all"     │
└──────────────┬────────────────────────┘
               │
               ▼ Compare
        ┌──────────────┐
        │  IP matches? │
        └──────┬───────┘
               │
        ┌──────┴──────┐
       YES            NO
        │              │
        ▼              ▼
     ┌────┐        ┌──────┐
     │PASS│        │FAIL  │
     └────┘        └──────┘
```

## The Problem SPF Solves

### Email Spoofing

Without SPF, anyone can send email claiming to be from your domain:

**Without SPF:**
```
Attacker's Server (1.2.3.4)
  ↓ Claims to be: you@covenlabs.space
  ↓ Recipient can't verify
  ✗ Email delivered (might be spam/phishing)
```

**With SPF:**
```
Attacker's Server (1.2.3.4)
  ↓ Claims to be: you@covenlabs.space
  ↓ Recipient checks SPF
  ↓ 1.2.3.4 not in SPF record
  ✗ Email fails SPF check (marked as spam/rejected)
```

### Real-World Example

**Scenario**: Attacker wants to phish your users

1. **Without SPF**:
   - Attacker sends: `From: ceo@yourcompany.com`
   - Using their own server at `1.2.3.4`
   - Email looks legitimate
   - Users fall for phishing

2. **With SPF**:
   - Attacker sends: `From: ceo@yourcompany.com`
   - Using their server at `1.2.3.4`
   - Recipient checks SPF record
   - `1.2.3.4` not authorized
   - Email fails SPF check
   - Marked as spam or rejected

## How SPF Works

### The SPF Check Process

1. **Email Sent**: Your server sends email
2. **Recipient Receives**: Receiving server gets the email
3. **Extract Information**:
   - Sending IP address: `35.179.234.59`
   - From domain: `covenlabs.space`
4. **DNS Lookup**: Check `covenlabs.space` for SPF record
5. **Compare**: Is `35.179.234.59` in the authorized list?
6. **Result**: Pass or Fail

### Example Flow

```
Your Application
  ↓ Send email from: mailuser@covenlabs.space
Your Mail Server (35.179.234.59)
  ↓ Sends to Gmail
Gmail Receives
  ↓ From: mailuser@covenlabs.space
  ↓ IP: 35.179.234.59
Gmail Checks DNS
  ↓ dig covenlabs.space TXT
  ↓ "v=spf1 ip4:35.179.234.59 ~all"
Gmail Compares
  ↓ 35.179.234.59 == 35.179.234.59 ✓
Result: SPF PASS
  ↓ Email delivered to inbox
```

## SPF Record Anatomy

### Basic Record

```
v=spf1 mx ip4:35.179.234.59 ~all
```

Let's break this down:

| Component | Meaning |
|-----------|---------|
| `v=spf1` | SPF version 1 (required, always first) |
| `mx` | Mechanism: Allow servers in MX records |
| `ip4:35.179.234.59` | Mechanism: Allow this IPv4 address |
| `~all` | Qualifier: Soft fail for everything else |

### The "v=spf1" Tag

- **Required** - Must be first in the record
- **Version indicator** - Currently only version 1 exists
- **Format**: Always `v=spf1`

Without it, the record won't be recognized as SPF.

## SPF Mechanisms

Mechanisms specify which servers are authorized. They're evaluated left to right.

### Common Mechanisms

| Mechanism | What It Does | Example |
|-----------|--------------|---------|
| `ip4` | Allow IPv4 address or range | `ip4:35.179.234.59` |
| `ip6` | Allow IPv6 address or range | `ip6:2001:db8::1` |
| `mx` | Allow servers in MX records | `mx` |
| `a` | Allow A record for domain | `a` |
| `include` | Include another domain's SPF | `include:_spf.google.com` |
| `all` | Match everything (catch-all) | `all` |

### Less Common Mechanisms

| Mechanism | What It Does | Example |
|-----------|--------------|---------|
| `ptr` | Reverse DNS check (deprecated) | `ptr` |
| `exists` | Check if domain exists | `exists:%{i}.spf.example.com` |

### IPv4 Examples

```bash
# Single IP
ip4:35.179.234.59

# IP range (CIDR notation)
ip4:35.179.234.0/24         # 35.179.234.0 - 35.179.234.255
ip4:35.179.0.0/16           # 35.179.0.0 - 35.179.255.255
```

### IPv6 Examples

```bash
# Single IPv6
ip6:2001:db8::1

# IPv6 range
ip6:2001:db8::/32
```

### MX Mechanism

```bash
# Allow servers in MX records
mx

# Allow MX records of different domain
mx:example.com
```

**How it works:**
1. Look up MX records for domain
2. Get A records for each MX hostname
3. Allow those IP addresses

### A Mechanism

```bash
# Allow A record of domain
a

# Allow A record of different domain
a:mail.example.com
```

**How it works:**
1. Look up A record for domain
2. Allow that IP address

### Include Mechanism

```bash
# Include third-party SPF
include:_spf.google.com
include:sendgrid.net
```

**How it works:**
1. Look up SPF record for included domain
2. Evaluate that record's mechanisms
3. Use their authorized IPs

**Use case**: When you send email through third-party services (Google Workspace, SendGrid, etc.)

## SPF Qualifiers

Qualifiers tell receivers what to do with matching mechanism.

| Qualifier | Name | Action | When to Use |
|-----------|------|--------|-------------|
| `+` | Pass | Accept the email | Default (can be omitted) |
| `~` | Soft Fail | Accept but mark | **Recommended for starting** |
| `-` | Fail | Reject the email | Strict protection |
| `?` | Neutral | No policy | Not recommended |

### Examples with Qualifiers

```bash
# Explicit pass (+ is default)
+ip4:35.179.234.59

# Soft fail
~ip4:35.179.234.59

# Hard fail
-ip4:35.179.234.59

# Neutral
?ip4:35.179.234.59
```

### The "all" Mechanism

The `all` mechanism is the catch-all at the end:

```bash
# Soft fail everything else (recommended)
~all

# Hard fail everything else (strict)
-all

# Pass everything (NEVER use this!)
+all

# Neutral
?all
```

**Comparison:**

| Ending | Result for Unknown IPs | Recommendation |
|--------|------------------------|----------------|
| `~all` | Soft fail (accept but mark) | ✓ Start here |
| `-all` | Hard fail (reject) | Use when confident |
| `+all` | Pass (allow) | ✗ Never use |
| `?all` | Neutral (no policy) | ✗ Not recommended |

## SPF Record Examples

### Minimal Setup

Single server setup:

```
v=spf1 mx ~all
```

**Meaning:**
- Only servers in MX records can send
- Soft fail everything else

### Single Server with Explicit IP

```
v=spf1 ip4:35.179.234.59 ~all
```

**Meaning:**
- Only `35.179.234.59` can send
- Soft fail everything else

### Recommended Setup

```
v=spf1 mx ip4:35.179.234.59 ~all
```

**Meaning:**
- Allow MX servers
- Allow specific IP
- Soft fail everything else

### With Third-Party Services

```
v=spf1 mx ip4:35.179.234.59 include:_spf.google.com include:sendgrid.net ~all
```

**Meaning:**
- Allow MX servers
- Allow specific IP
- Allow Google Workspace servers
- Allow SendGrid servers
- Soft fail everything else

### Multiple IPs

```
v=spf1 ip4:35.179.234.59 ip4:54.123.45.67 ip4:12.34.56.78 ~all
```

### IP Ranges

```
v=spf1 ip4:35.179.234.0/24 ~all
```

**Meaning:**
- Allow entire subnet: `35.179.234.0` to `35.179.234.255`

### Strict Policy

After testing with `~all`, use strict policy:

```
v=spf1 mx ip4:35.179.234.59 -all
```

**Meaning:**
- Hard fail (reject) unauthorized senders

## SPF Alignment (for DMARC)

For DMARC to pass, SPF must "align":

### Relaxed Alignment (Default)

**Email From**: `user@mail.covenlabs.space`
**SPF Domain**: `covenlabs.space`

**Result**: Aligned ✓

Subdomains align with parent domain.

### Strict Alignment

**Email From**: `user@mail.covenlabs.space`
**SPF Domain**: `mail.covenlabs.space`

**Result**: Only aligned if exact match

Set in DMARC record: `aspf=s`

## SPF Limitations

### 1. DNS Lookup Limit

**Problem**: SPF has a maximum of 10 DNS lookups

**What counts as a lookup:**
- `include:` (1 lookup)
- `mx` (1 lookup)
- `a` (1 lookup)
- `exists:` (1 lookup)

**What doesn't count:**
- `ip4:` (0 lookups)
- `ip6:` (0 lookups)
- `all` (0 lookups)

**Example exceeding limit:**

```bash
v=spf1 mx include:google.com include:sendgrid.net include:mailchimp.com include:hubspot.com include:salesforce.com include:zendesk.com include:freshdesk.com include:intercom.com include:mailgun.org include:amazonses.com include:outlook.com ~all
```

This has 12 lookups (1 for mx + 11 includes) = **TOO MANY** ✗

**Solution**: Use IP addresses instead of includes where possible:

```bash
v=spf1 ip4:1.2.3.4 ip4:5.6.7.8 include:important-service.com ~all
```

### 2. 255 Character Limit

SPF records can't exceed 255 characters in a single string.

**Problem record:**

```bash
v=spf1 ip4:1.2.3.4 ip4:5.6.7.8 ip4:9.10.11.12 ... (very long)
```

**Solution**: Combine IP ranges or use CIDR notation:

```bash
# Instead of:
ip4:35.179.234.1 ip4:35.179.234.2 ip4:35.179.234.3

# Use:
ip4:35.179.234.0/24
```

### 3. Email Forwarding

**Problem**: SPF breaks with email forwarding

**Scenario:**
```
1. You send: user@covenlabs.space → friend@domain1.com
2. friend@domain1.com forwards to → friend@gmail.com
3. Gmail sees:
   - From: user@covenlabs.space
   - Sent by: domain1.com's server
4. SPF check:
   - Checks covenlabs.space SPF
   - domain1.com's IP not authorized
   - SPF FAIL
```

**Solution**: This is why DMARC uses SPF OR DKIM (DKIM doesn't break with forwarding)

## SPF Testing

### Check Your SPF Record

```bash
# Check SPF record
dig covenlabs.space TXT +short

# Filter to SPF only
dig covenlabs.space TXT +short | grep spf
```

### Validate SPF Syntax

```bash
# Use online validator
https://www.kitterman.com/spf/validate.html

# Enter your domain
```

### Test SPF from Specific IP

```bash
# Kitterman SPF Validator
https://www.kitterman.com/spf/validate.html

# Enter:
# - Domain: covenlabs.space
# - IP: 35.179.234.59
# - Sender: mailuser@covenlabs.space
```

**Expected**: SPF Pass

### Send Test Email

```bash
# Send email
swaks --to test@gmail.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'password' \
      --tls
```

Check headers in Gmail (Show Original):
```
spf=pass (google.com: domain of mailuser@covenlabs.space designates 35.179.234.59 as permitted sender)
```

## Common SPF Mistakes

### 1. Multiple SPF Records

**Wrong:**
```
covenlabs.space TXT "v=spf1 mx ~all"
covenlabs.space TXT "v=spf1 ip4:35.179.234.59 ~all"
```

**Problem**: RFC says only ONE SPF record allowed

**Correct:**
```
covenlabs.space TXT "v=spf1 mx ip4:35.179.234.59 ~all"
```

### 2. SPF on Wrong Domain

**Wrong:**
```
Host: mail._domainkey
Type: TXT
Value: v=spf1 mx ~all
```

**Problem**: SPF should be on root domain, not subdomain

**Correct:**
```
Host: @
Type: TXT
Value: v=spf1 mx ~all
```

### 3. Using +all

**Wrong:**
```
v=spf1 ip4:35.179.234.59 +all
```

**Problem**: `+all` allows ANYONE to send as your domain

**Correct:**
```
v=spf1 ip4:35.179.234.59 ~all
```

### 4. Missing v=spf1

**Wrong:**
```
ip4:35.179.234.59 ~all
```

**Problem**: Not recognized as SPF without version tag

**Correct:**
```
v=spf1 ip4:35.179.234.59 ~all
```

### 5. Too Many Lookups

**Wrong:**
```
v=spf1 mx a include:google.com include:sendgrid.net include:mailchimp.com include:service1.com include:service2.com include:service3.com include:service4.com include:service5.com include:service6.com include:service7.com ~all
```

**Problem**: 13 lookups (over 10 limit)

**Correct:**
```
v=spf1 mx ip4:1.2.3.4 ip4:5.6.7.8 include:essential-service.com ~all
```

## SPF Best Practices

1. **Start with ~all** - Use soft fail initially
2. **Keep it simple** - Only authorize necessary servers
3. **Monitor lookups** - Stay under 10 DNS lookups
4. **Use IP addresses** - They don't count as lookups
5. **Test thoroughly** - Verify before using -all
6. **Document changes** - Keep notes on what each mechanism does
7. **Regular audits** - Remove unused includes
8. **One record only** - Never have multiple SPF records

## SPF Macros (Advanced)

SPF supports macros for dynamic records:

| Macro | Expands To | Example |
|-------|------------|---------|
| `%{i}` | Sender IP | 35.179.234.59 |
| `%{d}` | Domain | covenlabs.space |
| `%{s}` | Sender | user@covenlabs.space |

**Example:**
```
v=spf1 exists:%{i}.spf.example.com ~all
```

!!! note "Advanced Feature"
    Macros are rarely needed. Stick with standard mechanisms unless you have a specific use case.

## SPF for Multiple Domains

If you manage multiple domains:

### Same Server

```bash
# domain1.com
v=spf1 mx ip4:35.179.234.59 ~all

# domain2.com
v=spf1 mx ip4:35.179.234.59 ~all
```

### Including Other Domains

```bash
# Primary domain
domain1.com: v=spf1 mx ip4:35.179.234.59 ~all

# Secondary domain (includes primary)
domain2.com: v=spf1 include:domain1.com ~all
```

## SPF and DMARC

SPF is one component of DMARC authentication:

### DMARC Requirements

For DMARC to pass via SPF:

1. SPF must **pass**
2. SPF must **align** (match From domain)

### Example

**Email:**
- From: `user@covenlabs.space`
- Return-Path: `user@covenlabs.space`

**SPF Check:**
- Check `covenlabs.space` SPF record
- Verify sending IP is authorized
- Result: SPF Pass

**DMARC Alignment:**
- From domain: `covenlabs.space`
- SPF domain: `covenlabs.space`
- Result: Aligned ✓

**DMARC Result**: PASS

## Next Steps

Now that you understand SPF:

1. [Configure DKIM](dkim.md) - Add digital signatures
2. [Set up DMARC](dmarc.md) - Complete email authentication
3. [Test SMTP](../testing/smtp-testing.md) - Verify everything works

## Resources

- **SPF RFC**: https://tools.ietf.org/html/rfc7208
- **Kitterman Validator**: https://www.kitterman.com/spf/validate.html
- **MXToolbox**: https://mxtoolbox.com/spf.aspx
- **Open-SPF**: http://www.open-spf.org/

!!! tip "SPF Summary"
    SPF authorizes IP addresses to send email for your domain. It's the first line of defense against email spoofing and a critical component of email authentication.
