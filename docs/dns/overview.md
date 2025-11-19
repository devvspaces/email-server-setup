# DNS Configuration Overview

DNS (Domain Name System) records are essential for your email server to work properly. This section explains what records you need and why.

## Required DNS Records

Your email server requires several DNS records to function correctly and to ensure good email deliverability:

| Record Type | Purpose | Priority |
|-------------|---------|----------|
| A Record | Points your mail subdomain to your server IP | Critical |
| MX Record | Tells other servers where to deliver email for your domain | Critical |
| TXT (SPF) | Authorizes which servers can send email for your domain | High |
| TXT (DKIM) | Provides digital signature for email authentication | High |
| TXT (DMARC) | Defines policy for failed authentication | Medium |
| PTR Record | Reverse DNS lookup (configured in AWS, not DNS provider) | High |

## DNS Record Flow

```
┌─────────────────────────────────────────────────┐
│  Someone sends email to you@covenlabs.space     │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │  MX Record Lookup     │
         │  covenlabs.space      │
         │  → mail.covenlabs.space│
         └───────────┬───────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │  A Record Lookup      │
         │  mail.covenlabs.space │
         │  → 35.179.234.59      │
         └───────────┬───────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │  Email delivered to   │
         │  35.179.234.59:25     │
         └───────────────────────┘
```

## Outgoing Email Authentication

```
┌─────────────────────────────────────────────────┐
│  You send email from mailuser@covenlabs.space   │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │  Recipient checks:    │
         │  1. SPF Record        │
         │  2. DKIM Signature    │
         │  3. DMARC Policy      │
         │  4. PTR Record        │
         └───────────┬───────────┘
                     │
            All Pass? │
                     │
        ┌────────────┴────────────┐
        │                         │
       YES                       NO
        │                         │
        ▼                         ▼
   ┌────────┐              ┌──────────┐
   │ Inbox  │              │ Spam/    │
   │        │              │ Rejected │
   └────────┘              └──────────┘
```

## Setup Order

Follow this order when configuring DNS:

1. **A Record** - Must be set first, needed for PTR record
2. **MX Record** - Points to the A record you just created
3. **SPF Record (TXT)** - Authorizes your server IP
4. **PTR Record** - Set in AWS after A record exists
5. **DKIM Record (TXT)** - Added after generating DKIM keys
6. **DMARC Record (TXT)** - Added last, after SPF and DKIM work

## DNS Providers

This guide uses **Namecheap** as the example DNS provider, but the concepts apply to all providers:

- **Namecheap**: Host field uses `@` for root domain
- **Cloudflare**: Uses `@` for root domain
- **GoDaddy**: Uses `@` for root domain
- **AWS Route 53**: Uses domain name for root
- **Google Domains**: Uses `@` for root domain

!!! tip "Provider Differences"
    The main difference between providers is the syntax for the root domain (@ vs domain name vs blank). The record values themselves are the same.

## DNS Propagation

After adding or changing DNS records:

- **Minimum wait**: 5 minutes
- **Typical wait**: 15-30 minutes
- **Maximum wait**: 24-48 hours (rare)
- **TTL impact**: Lower TTL = faster updates

**Check DNS propagation:**

```bash
# Check A record
dig mail.covenlabs.space +short

# Check MX record
dig covenlabs.space MX +short

# Check TXT records
dig covenlabs.space TXT +short

# Check DKIM record
dig mail._domainkey.covenlabs.space TXT +short

# Check from multiple locations
# Use: https://www.whatsmydns.net/
```

## Common DNS Issues

### A Record Not Resolving

```bash
# Test A record
dig mail.covenlabs.space

# Should return your IP address
# If not, check:
# - Record was saved in DNS provider
# - Correct IP address
# - Wait for propagation
```

### MX Record Not Working

```bash
# Test MX record
dig covenlabs.space MX

# Should show: 10 mail.covenlabs.space
# Common issues:
# - Wrong priority number
# - Missing trailing dot (some providers)
# - Points to IP instead of hostname
```

### TXT Record Too Long

Some DNS providers have character limits for TXT records. DKIM records are often long.

**Solution**: Most providers support multi-line TXT records or automatic concatenation.

## Next Steps

Now that you understand the DNS requirements, proceed to configure each record:

1. [A and MX Records](a-mx-records.md) - Basic mail routing
2. [SPF Record](spf-record.md) - Sender authorization
3. [PTR Record](ptr-record.md) - Reverse DNS

DKIM and DMARC records will be configured later, after installing the mail server software.
