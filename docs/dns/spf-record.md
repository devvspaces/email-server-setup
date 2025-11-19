# SPF Record

SPF (Sender Policy Framework) is a TXT record that specifies which mail servers are authorized to send email for your domain.

## What is SPF?

SPF helps prevent email spoofing by publishing a list of authorized sending servers. When a receiving server gets an email from your domain, it checks the SPF record to verify the sending server is authorized.

### How It Works

```
┌──────────────────────────────────────┐
│  Email from you@covenlabs.space      │
│  Sent from IP: 35.179.234.59         │
└────────────────┬─────────────────────┘
                 │
                 ▼
     ┌───────────────────────┐
     │ Receiving Server      │
     │ Checks SPF record for │
     │ covenlabs.space       │
     └───────────┬───────────┘
                 │
                 ▼
     ┌───────────────────────┐
     │ SPF Record Says:      │
     │ v=spf1 mx             │
     │ ip4:35.179.234.59 ~all│
     └───────────┬───────────┘
                 │
            Match? │
                 │
    ┌────────────┴──────────┐
    │                       │
   YES                     NO
    │                       │
    ▼                       ▼
┌────────┐            ┌──────────┐
│ PASS   │            │ FAIL     │
└────────┘            └──────────┘
```

## SPF Record Syntax

```
v=spf1 mx ip4:YOUR_IP ~all
```

### Breaking It Down

| Part | Meaning |
|------|---------|
| `v=spf1` | SPF version 1 (required) |
| `mx` | Allow servers in MX records to send |
| `ip4:35.179.234.59` | Allow this specific IPv4 address |
| `~all` | Soft fail for all other servers |

### Policy Options

The final part (`~all`, `-all`, `+all`, `?all`) defines what to do with non-matching servers:

| Qualifier | Meaning | Recommendation |
|-----------|---------|----------------|
| `~all` | Soft fail (accept but mark) | **Recommended for starting** |
| `-all` | Hard fail (reject) | Strict, use when confident |
| `+all` | Pass (allow all) | Never use (defeats SPF) |
| `?all` | Neutral (no policy) | Not recommended |

!!! tip "Start with ~all"
    Use `~all` (soft fail) initially. Once you've verified everything works, you can change to `-all` (hard fail) for stricter policy.

## Configuration

### For Namecheap

| Field | Value | Example |
|-------|-------|---------|
| Type | TXT Record | TXT |
| Host | @ | @ |
| Value | v=spf1 mx ip4:YOUR_IP ~all | v=spf1 mx ip4:35.179.234.59 ~all |
| TTL | Automatic or 3600 | 3600 |

### Step-by-Step

1. Log into Namecheap
2. Go to Domain List → Manage → Advanced DNS
3. Click **Add New Record**
4. Select **TXT Record**
5. Enter:
    - **Host**: `@`
    - **Value**: `v=spf1 mx ip4:35.179.234.59 ~all`
    - **TTL**: Automatic
6. Click **Save**

!!! warning "Replace IP Address"
    Make sure to replace `35.179.234.59` with your actual AWS Elastic IP!

## Verify SPF Record

Wait 5-10 minutes for DNS propagation, then verify:

```bash
# Check SPF record
dig covenlabs.space TXT +short
```

**Expected output:**
```
"v=spf1 mx ip4:35.179.234.59 ~all"
```

**Alternative verification:**

```bash
# More detailed output
dig covenlabs.space TXT

# Using nslookup
nslookup -type=TXT covenlabs.space
```

## Online Verification Tools

1. **MXToolbox SPF Checker**
    - URL: https://mxtoolbox.com/spf.aspx
    - Enter your domain
    - Should show: "SPF Record found"

2. **Kitterman SPF Validator**
    - URL: https://www.kitterman.com/spf/validate.html
    - Enter your domain and IP
    - Validates syntax and logic

3. **Google Admin Toolbox**
    - URL: https://toolbox.googleapps.com/apps/dig/
    - Query type: TXT
    - Enter your domain

## Advanced SPF Configurations

### Multiple IP Addresses

If you have multiple sending servers:

```
v=spf1 mx ip4:35.179.234.59 ip4:54.123.45.67 ~all
```

### Include Other Domains

If you send email through third-party services (like SendGrid, Mailchimp):

```
v=spf1 mx ip4:35.179.234.59 include:sendgrid.net ~all
```

### IPv6 Support

If you have an IPv6 address:

```
v=spf1 mx ip4:35.179.234.59 ip6:2001:db8::1 ~all
```

### Just MX Records

If you only want servers in your MX records to send:

```
v=spf1 mx ~all
```

## Common Issues

### Multiple SPF Records

**Problem**: More than one SPF TXT record for your domain

**Issue**: Only ONE SPF record is allowed per domain. Multiple records cause SPF to fail.

**Solution**: Combine them into one record:

```
# Wrong (multiple records):
v=spf1 mx ~all
v=spf1 ip4:35.179.234.59 ~all

# Correct (single record):
v=spf1 mx ip4:35.179.234.59 ~all
```

### Wrong Host Field

**Problem**: SPF record on wrong subdomain

**Issue**: Should be on root domain (`@`), not `mail`

**Check**:
```bash
# Should work:
dig covenlabs.space TXT

# Should NOT be here:
dig mail.covenlabs.space TXT
```

### Missing v=spf1

**Problem**: Record doesn't start with `v=spf1`

**Issue**: Not recognized as valid SPF record

**Solution**: Always start with `v=spf1`

### Too Many DNS Lookups

**Problem**: SPF checker shows "Too many DNS lookups"

**Issue**: SPF has a limit of 10 DNS lookups. Each `include:` and `mx` counts.

**Solution**:
- Minimize `include:` statements
- Use IP addresses instead of hostnames where possible
- Use SPF flattening tools if needed

## Testing SPF

### Test with swaks

```bash
# Install swaks if not installed
sudo apt install swaks -y

# Send test email
swaks --to test@gmail.com \
      --from you@covenlabs.space \
      --server mail.covenlabs.space \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'yourpassword'
```

Then check the received email headers in Gmail (Show Original) to see SPF result.

### Test with mail-tester.com

1. Go to https://www.mail-tester.com/
2. Note the email address they provide
3. Send an email to that address
4. Check your SPF score (should show PASS)

## Complete Example

For domain `covenlabs.space` with server IP `35.179.234.59`:

**TXT Record:**
```
Host: @
Type: TXT
Value: v=spf1 mx ip4:35.179.234.59 ~all
```

**What it means:**
- Emails from `covenlabs.space` can be sent by:
    1. Servers listed in MX records (`mx`)
    2. The server at IP `35.179.234.59` (`ip4:...`)
- All other servers will soft fail (`~all`)

## Next Steps

After configuring SPF, proceed to set up the [PTR Record](ptr-record.md) in AWS.
