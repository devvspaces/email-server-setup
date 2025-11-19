# PTR Record (Reverse DNS)

A PTR (Pointer) record is a reverse DNS lookup that maps an IP address back to a hostname. It's crucial for email server reputation and deliverability.

## What is a PTR Record?

While an A record maps a hostname to an IP (`mail.covenlabs.space` → `35.179.234.59`), a PTR record does the reverse: IP to hostname (`35.179.234.59` → `mail.covenlabs.space`).

### Why It's Important

Many email servers **require** PTR records and will:

- Reject emails without proper PTR records
- Mark emails as spam if PTR doesn't match
- Lower sender reputation score

!!! danger "Critical for Email"
    Without a proper PTR record, major email providers (Gmail, Outlook, etc.) may reject your emails or send them to spam!

### How It Works

```
┌───────────────────────────────────────┐
│  Email from you@covenlabs.space       │
│  From IP: 35.179.234.59               │
└────────────────┬──────────────────────┘
                 │
                 ▼
     ┌───────────────────────────┐
     │  Receiving Server         │
     │  Performs Reverse DNS:    │
     │  35.179.234.59 → ?        │
     └───────────────┬───────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │  PTR Record Returns:  │
         │  mail.covenlabs.space │
         └───────────┬───────────┘
                     │
              Match? │
                     │
        ┌────────────┴──────────┐
        │                       │
       YES                     NO
        │                       │
  (A=PTR match)         (No match/missing)
        │                       │
        ▼                       ▼
    ┌────────┐            ┌───────────┐
    │ Good   │            │ Spam/     │
    │ Score  │            │ Rejected  │
    └────────┘            └───────────┘
```

## Important: PTR Records Are Set in AWS, NOT DNS Provider

Unlike other DNS records, you **cannot** set PTR records in Namecheap or your DNS provider. PTR records must be configured by whoever controls the IP address - in this case, **AWS**.

## Prerequisites

Before you can set a PTR record in AWS:

1. **A Record Must Exist**
    - `mail.covenlabs.space` must already point to your Elastic IP
    - Verify: `dig mail.covenlabs.space +short`

2. **Elastic IP Required**
    - Must be an Elastic IP (not regular public IP)
    - Go to EC2 → Elastic IPs to verify

3. **Port 25 Approval**
    - Your AWS request to remove email sending limitations should be approved
    - Check your AWS Support case

## Setting PTR Record in AWS

### Step 1: Navigate to Elastic IPs

1. Log into AWS Console
2. Go to **EC2 Dashboard**
3. Click **Elastic IPs** (under Network & Security in the left sidebar)

### Step 2: Update Reverse DNS

1. Select your Elastic IP address
2. Click **Actions** dropdown
3. Select **Update reverse DNS**

!!! info "If Option is Grayed Out"
    If "Update reverse DNS" is grayed out or missing, you may need to request this capability through AWS Support (see troubleshooting below).

### Step 3: Enter Hostname

1. In the dialog box, enter: `mail.covenlabs.space`
2. Make sure it matches exactly:
    - Use the full hostname (not domain)
    - No `http://` or `https://`
    - No trailing slash
3. Click **Update**

### Step 4: Verify in AWS Console

After updating, you should see:

```
Elastic IP: 35.179.234.59
Reverse DNS: mail.covenlabs.space
```

## Verify PTR Record

Wait 5-30 minutes for propagation, then verify:

### Using dig

```bash
# Replace with your IP
dig -x 35.179.234.59 +short
```

**Expected output:**
```
mail.covenlabs.space.
```

### Using host

```bash
host 35.179.234.59
```

**Expected output:**
```
59.234.179.35.in-addr.arpa domain name pointer mail.covenlabs.space.
```

### Using nslookup

```bash
nslookup 35.179.234.59
```

**Expected output:**
```
Server:    8.8.8.8
Address:   8.8.8.8#53

Non-authoritative answer:
59.234.179.35.in-addr.arpa    name = mail.covenlabs.space.
```

## Verify Forward and Reverse Match

This script checks if your forward DNS (A) and reverse DNS (PTR) match:

```bash
#!/bin/bash

HOSTNAME="mail.covenlabs.space"
IP="35.179.234.59"

# Forward lookup
FORWARD=$(dig +short $HOSTNAME)
echo "Forward (A): $HOSTNAME → $FORWARD"

# Reverse lookup
REVERSE=$(dig +short -x $IP)
echo "Reverse (PTR): $IP → $REVERSE"

# Check match
if [ "$FORWARD" == "$IP" ] && [ "$REVERSE" == "$HOSTNAME." ]; then
    echo "✓ Forward and reverse DNS match!"
else
    echo "✗ Mismatch detected"
fi
```

## Online Verification Tools

### MXToolbox Reverse DNS Checker

1. Go to: https://mxtoolbox.com/ReverseLookup.aspx
2. Enter your IP address
3. Should show your mail hostname

### WhatIsMyIPAddress

1. Go to: https://whatismyipaddress.com/reverse-dns-lookup
2. Enter your IP
3. Verify it returns your mail hostname

### DNSChecker

1. Go to: https://dnschecker.org/reverse-dns.php
2. Enter your IP
3. Check propagation worldwide

## Common Issues

### Option Grayed Out in AWS

**Problem**: "Update reverse DNS" option is not available

**Solutions**:

1. **Request through AWS Support:**
    ```
    Subject: Request to Set Reverse DNS for Elastic IP

    I would like to set up reverse DNS for my Elastic IP.

    Elastic IP: 35.179.234.59
    Desired PTR Record: mail.covenlabs.space
    Instance ID: i-1234567890abcdef0
    Region: us-east-1

    The forward DNS record (A record) is already configured and
    pointing correctly to this IP address.
    ```

2. **Verify Prerequisites:**
    - A record exists and points to this IP
    - Elastic IP is allocated and associated
    - Port 25 restriction removal is approved

### PTR Record Not Resolving

**Problem**: `dig -x YOUR_IP` returns nothing

**Solutions**:

1. **Wait for Propagation**: Can take up to 24 hours (usually 5-30 minutes)

2. **Verify A Record**: Make sure forward DNS exists:
   ```bash
   dig mail.covenlabs.space +short
   ```

3. **Check AWS Console**: Verify the PTR record is set in EC2 → Elastic IPs

4. **Contact AWS Support**: If it's been over 24 hours

### PTR Doesn't Match Hostname

**Problem**: PTR returns wrong hostname or default AWS hostname

**Possible Causes**:

1. **PTR Not Set**: You haven't configured it in AWS yet
2. **Recently Changed**: Wait for propagation (up to 24 hours)
3. **Wrong Hostname**: You entered the wrong value in AWS

**Solution**: Update the reverse DNS in AWS Console to the correct hostname

### Forward and Reverse Don't Match

**Problem**: A record and PTR record point to different values

**Example**:
```
Forward: mail.covenlabs.space → 35.179.234.59 ✓
Reverse: 35.179.234.59 → ec2-35-179-234-59.compute-1.amazonaws.com ✗
```

**Solution**: Update PTR record in AWS to match your A record hostname

## Best Practices

1. **Use Consistent Hostname**
    - A record: `mail.covenlabs.space` → `35.179.234.59`
    - PTR record: `35.179.234.59` → `mail.covenlabs.space`
    - They should match exactly!

2. **Use Dedicated Mail Hostname**
    - Don't use root domain for PTR
    - Use `mail.domain.com`, not `domain.com`

3. **Test Before Going Live**
    - Verify PTR works before sending production emails
    - Use online tools to confirm

4. **Keep It Updated**
    - If you change IP, update PTR immediately
    - If you change hostname, update both A and PTR

## Complete Example

For domain `covenlabs.space` with Elastic IP `35.179.234.59`:

**In DNS Provider (Namecheap):**
```
A Record:
  Host: mail
  Value: 35.179.234.59
```

**In AWS Console (EC2 → Elastic IPs):**
```
Elastic IP: 35.179.234.59
Reverse DNS: mail.covenlabs.space
```

**Verification:**
```bash
# Forward lookup
$ dig mail.covenlabs.space +short
35.179.234.59

# Reverse lookup
$ dig -x 35.179.234.59 +short
mail.covenlabs.space.

# Perfect match! ✓
```

## When to Set PTR

You can set the PTR record at any time, but ideally:

1. **After A Record is Set**: Make sure forward DNS exists first
2. **Before Sending Email**: PTR should be working before production use
3. **After Port 25 Approval**: Usually approved at the same time

## Next Steps

Once your PTR record is configured and verified, you're ready to proceed to [Installing Postfix](../installation/postfix.md) to set up the actual mail server software.
