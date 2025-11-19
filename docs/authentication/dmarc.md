# DMARC Configuration

DMARC (Domain-based Message Authentication, Reporting and Conformance) tells receiving servers what to do with emails that fail SPF or DKIM checks, and provides reporting on email authentication.

## What is DMARC?

DMARC builds on SPF and DKIM to provide:

- **Policy enforcement** - What to do with failed authentication
- **Alignment checks** - Ensures From domain matches SPF/DKIM
- **Reporting** - Receive reports about email authentication
- **Visibility** - See who's sending email from your domain

```
┌──────────────────────────────────────────┐
│  Email from you@covenlabs.space          │
└──────────────┬───────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────┐
│  Receiving Server                        │
│  1. Check SPF                            │
│  2. Check DKIM                           │
│  3. Check DMARC alignment                │
└──────────────┬───────────────────────────┘
               │
               ▼
    ┌──────────────────────┐
    │  DMARC Policy:       │
    │  What to do?         │
    └──────────────────────┘
               │
    ┌──────────┴──────────┐
    │                     │
   PASS                 FAIL
    │                     │
    ▼                     ▼
┌─────────┐      ┌───────────────┐
│ Deliver │      │ Follow policy:│
│ to inbox│      │ - none        │
└─────────┘      │ - quarantine  │
                 │ - reject      │
                 └───────────────┘
```

## Why DMARC?

DMARC is essential for:

- **Preventing spoofing** - Stops attackers from impersonating your domain
- **Improving deliverability** - Major providers require or prefer DMARC
- **Visibility** - See all email sent from your domain
- **Protection** - Know if someone is trying to spoof your domain
- **Trust** - Build reputation with receiving servers

!!! info "Required by Gmail (2024)"
    As of February 2024, Gmail requires DMARC for bulk senders. Even small senders benefit from DMARC.

## How DMARC Works

DMARC checks if the From address aligns with SPF and/or DKIM:

### Alignment

**SPF Alignment:**
- Email From: `user@covenlabs.space`
- SPF Return-Path: `user@covenlabs.space`
- **Result**: Aligned ✓

**DKIM Alignment:**
- Email From: `user@covenlabs.space`
- DKIM d= : `covenlabs.space`
- **Result**: Aligned ✓

**DMARC Pass Requirements:**
- SPF must pass AND align, OR
- DKIM must pass AND align

## DMARC Policies

Three policy levels:

| Policy | Action | When to Use |
|--------|--------|-------------|
| `none` | Monitor only, no action | **Starting out** - Collect data |
| `quarantine` | Send to spam/junk | After monitoring shows clean |
| `reject` | Reject the email | Maximum protection |

!!! tip "Start with 'none'"
    Always start with `p=none` to monitor without affecting delivery. After confirming everything works, gradually move to `quarantine` then `reject`.

## DMARC Record Format

```
v=DMARC1; p=none; rua=mailto:dmarc@covenlabs.space; pct=100; adkim=r; aspf=r
```

### Components

| Tag | Meaning | Example | Required |
|-----|---------|---------|----------|
| `v` | Version | DMARC1 | Yes |
| `p` | Policy | none, quarantine, reject | Yes |
| `rua` | Aggregate reports email | mailto:dmarc@domain.com | No |
| `ruf` | Forensic reports email | mailto:forensic@domain.com | No |
| `pct` | Percentage of email to filter | 100 (means 100%) | No |
| `adkim` | DKIM alignment mode | r (relaxed) or s (strict) | No |
| `aspf` | SPF alignment mode | r (relaxed) or s (strict) | No |
| `sp` | Subdomain policy | none, quarantine, reject | No |

## Create DMARC Record

### Basic DMARC Record (Recommended for Starting)

```
v=DMARC1; p=none; rua=mailto:dmarc@covenlabs.space
```

This record:
- Sets monitoring mode (no enforcement)
- Sends aggregate reports to `dmarc@covenlabs.space`
- Uses default settings for everything else

### Complete DMARC Record

```
v=DMARC1; p=quarantine; pct=100; rua=mailto:dmarc@covenlabs.space; ruf=mailto:forensic@covenlabs.space; adkim=r; aspf=r; sp=none
```

This record:
- Quarantine failed emails (send to spam)
- Apply to 100% of emails
- Send aggregate reports
- Send forensic (failure) reports
- Relaxed DKIM alignment
- Relaxed SPF alignment
- Subdomain policy: none (monitor only)

## Add DMARC to DNS

### For Namecheap

1. Log into Namecheap
2. Go to Domain List → Manage → Advanced DNS
3. Click **Add New Record**
4. Select **TXT Record**
5. Enter:
   - **Type**: TXT
   - **Host**: `_dmarc`
   - **Value**: Your DMARC record
   - **TTL**: Automatic

### Configuration Example

| Field | Value |
|-------|-------|
| Type | TXT |
| Host | _dmarc |
| Value | v=DMARC1; p=none; rua=mailto:dmarc@covenlabs.space |
| TTL | Automatic |

!!! warning "Host Field"
    The host must be `_dmarc` (not `_dmarc.covenlabs.space`)

## Verify DMARC Record

Wait 5-10 minutes for DNS propagation, then verify:

```bash
# Check DMARC record
dig _dmarc.covenlabs.space TXT +short

# Expected output:
# "v=DMARC1; p=none; rua=mailto:dmarc@covenlabs.space"
```

### Alternative Verification

```bash
# Using nslookup
nslookup -type=TXT _dmarc.covenlabs.space

# Using host
host -t TXT _dmarc.covenlabs.space
```

## Online DMARC Validators

### 1. MXToolbox DMARC Checker

```
https://mxtoolbox.com/DMARC.aspx
Enter: covenlabs.space
```

### 2. DMARC Analyzer

```
https://www.dmarcanalyzer.com/dmarc/dmarc-record-check/
Enter your domain
```

### 3. EasyDMARC

```
https://easydmarc.com/tools/dmarc-lookup
Enter your domain
```

## DMARC Reporting

### Aggregate Reports (rua)

Daily XML reports showing:

- Total emails sent
- SPF pass/fail counts
- DKIM pass/fail counts
- DMARC pass/fail counts
- Source IPs sending email

**Format**: XML files sent daily

### Forensic Reports (ruf)

Real-time reports of individual failures:

- Sent when authentication fails
- Contains sample of failed email
- Helps identify problems

!!! note "Privacy Concerns"
    Many receivers don't send forensic reports due to privacy concerns. Aggregate reports are more reliable.

### Receiving Reports

Create a mailbox for reports:

```bash
# Option 1: Forward to existing email
# Set up email forwarding for dmarc@covenlabs.space

# Option 2: Use DMARC report service
# Services like dmarcian.com, postmarkapp.com can parse reports
```

### Report Analysis Tools

Free tools to analyze DMARC reports:

1. **Postmark DMARC Digests**
   - https://dmarc.postmarkapp.com/
   - Free, easy to use

2. **dmarcian**
   - https://dmarcian.com/
   - Comprehensive analysis

3. **Parsedmarc**
   - Open-source Python tool
   - Self-hosted option

## DMARC Implementation Phases

### Phase 1: Monitoring (p=none)

**Record:**
```
v=DMARC1; p=none; rua=mailto:dmarc@covenlabs.space
```

**Duration**: 1-2 weeks

**Actions**:
- Monitor reports
- Verify all legitimate email passes
- Identify any issues

### Phase 2: Quarantine (p=quarantine)

**Record:**
```
v=DMARC1; p=quarantine; pct=100; rua=mailto:dmarc@covenlabs.space
```

**Duration**: 2-4 weeks

**Actions**:
- Failed emails go to spam
- Continue monitoring
- Ensure no false positives

### Phase 3: Reject (p=reject)

**Record:**
```
v=DMARC1; p=reject; pct=100; rua=mailto:dmarc@covenlabs.space
```

**Duration**: Ongoing

**Actions**:
- Failed emails rejected
- Maximum protection
- Continue monitoring

!!! warning "Move Slowly"
    Don't rush to `p=reject`. Ensure everything works correctly at each phase.

## Testing DMARC

### 1. Check DNS Record

```bash
dig _dmarc.covenlabs.space TXT +short
```

### 2. Send Test Email

```bash
# Send test email
swaks --to test@gmail.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword' \
      --tls
```

### 3. Check Email Headers

In Gmail, click "Show Original" and look for:

```
dmarc=pass action=none header.from=covenlabs.space
```

### 4. Use Mail Tester

```
1. Go to https://www.mail-tester.com/
2. Send email to provided address
3. Check DMARC score
```

## Common Issues

### DMARC Record Not Found

**Problem**: `dig _dmarc.yourdomain.com` returns nothing

**Solutions**:

1. Wait for DNS propagation (up to 30 minutes)
2. Check host field is `_dmarc` not `_dmarc.covenlabs.space`
3. Verify record was saved

### Multiple DMARC Records

**Problem**: Multiple `_dmarc` TXT records

**Issue**: Only ONE DMARC record allowed

**Solution**: Combine into one record or delete duplicates

### Invalid Email Address

**Problem**: `rua` or `ruf` email doesn't exist

**Solution**: Create the mailbox or use a valid email address

### DMARC Fail Despite SPF/DKIM Pass

**Problem**: SPF and DKIM pass but DMARC fails

**Issue**: Alignment problem

**Check**:
- Email "From" domain must match SPF or DKIM domain
- For SPF: From domain must match Return-Path domain
- For DKIM: From domain must match DKIM d= domain

**Example**:
```
From: user@covenlabs.space      ← This domain
DKIM d=covenlabs.space          ← Must match this
Result: Aligned ✓
```

## DMARC for Subdomains

### Subdomain Policy

Control how subdomains are handled:

```
v=DMARC1; p=quarantine; sp=reject
```

- `p=quarantine` - Policy for main domain
- `sp=reject` - Policy for subdomains

### Subdomain DMARC Record

Create specific records for subdomains:

```
Host: _dmarc.mail
Value: v=DMARC1; p=reject
```

## Advanced DMARC Configuration

### Percentage Rollout

Gradually apply policy:

```
v=DMARC1; p=quarantine; pct=10
```

This applies quarantine to only 10% of emails. Increase over time:
- Week 1: `pct=10`
- Week 2: `pct=25`
- Week 3: `pct=50`
- Week 4: `pct=100`

### Strict Alignment

Require exact domain match:

```
v=DMARC1; p=reject; adkim=s; aspf=s
```

- `adkim=s` - Strict DKIM alignment
- `aspf=s` - Strict SPF alignment

**Relaxed vs Strict:**

Relaxed (`r`):
- `mail.covenlabs.space` aligns with `covenlabs.space` ✓

Strict (`s`):
- `mail.covenlabs.space` does NOT align with `covenlabs.space` ✗
- Must be exact match

### Multiple Report Addresses

Send reports to multiple addresses:

```
v=DMARC1; p=none; rua=mailto:dmarc1@covenlabs.space,mailto:dmarc2@covenlabs.space
```

## DMARC and Third-Party Senders

### Problem

If you send email through third-party services (SendGrid, Mailchimp):

- They send from their infrastructure
- SPF might not align
- DKIM might not align
- DMARC could fail

### Solution

Ensure third-party services:

1. **Use your DKIM domain**
   - Configure service to sign with `d=yourdomain.com`

2. **Update SPF**
   - Include their servers: `v=spf1 mx ip4:your.ip include:sendgrid.net ~all`

3. **Use subdomain**
   - Send from `news@mail.covenlabs.space`
   - Separate DMARC policy for subdomain

## Monitoring DMARC

### Regular Checks

```bash
# Check DMARC record
dig _dmarc.covenlabs.space TXT +short

# Check from external DNS
dig @8.8.8.8 _dmarc.covenlabs.space TXT +short
```

### Review Reports

Weekly review of DMARC reports:

1. Check pass/fail rates
2. Identify unknown senders
3. Look for spoofing attempts
4. Verify legitimate email passes

## DMARC Best Practices

1. **Start with p=none** - Always monitor first
2. **Set up reporting** - Use `rua` to receive reports
3. **Monitor regularly** - Review reports weekly
4. **Move gradually** - none → quarantine → reject over weeks
5. **Document changes** - Keep notes on policy changes
6. **Test thoroughly** - Send test emails at each phase
7. **Consider subdomains** - Set `sp` policy if you use subdomains

## Complete Example

For domain `covenlabs.space`:

**Phase 1 (Week 1-2): Monitoring**
```
Host: _dmarc
Type: TXT
Value: v=DMARC1; p=none; rua=mailto:dmarc@covenlabs.space; pct=100; adkim=r; aspf=r
```

**Phase 2 (Week 3-6): Quarantine**
```
Host: _dmarc
Type: TXT
Value: v=DMARC1; p=quarantine; rua=mailto:dmarc@covenlabs.space; pct=100; adkim=r; aspf=r
```

**Phase 3 (Week 7+): Reject**
```
Host: _dmarc
Type: TXT
Value: v=DMARC1; p=reject; rua=mailto:dmarc@covenlabs.space; pct=100; adkim=r; aspf=r; sp=quarantine
```

## DMARC Resources

- **DMARC.org**: https://dmarc.org/ - Official specification
- **MXToolbox**: https://mxtoolbox.com/DMARC.aspx - Checker
- **Postmark**: https://dmarc.postmarkapp.com/ - Free reports
- **dmarcian**: https://dmarcian.com/ - Analysis and guidance

## Next Steps

After configuring DMARC:

1. [Test SMTP](../testing/smtp-testing.md) - Send test emails
2. [Verification](../testing/verification.md) - Verify all authentication
3. [Mail Tester](../testing/mail-tester.md) - Check your score

!!! success "DMARC Configured"
    Your email authentication is now complete with SPF, DKIM, and DMARC! Your emails are protected and authenticated.
