# A and MX Records

These are the foundational DNS records for your email server.

## A Record

The A (Address) record maps your mail server hostname to your server's IP address.

### Configuration

**In Namecheap (or your DNS provider):**

| Field | Value | Example |
|-------|-------|---------|
| Type | A Record | A |
| Host | mail | mail |
| Value | Your Elastic IP | 35.179.234.59 |
| TTL | Automatic or 3600 | 3600 |

This creates: `mail.covenlabs.space` → `35.179.234.59`

### Add the Record

1. Log into your DNS provider (Namecheap)
2. Go to your domain's DNS management
3. Click **Add New Record**
4. Select **A Record**
5. Enter:
    - **Host**: `mail`
    - **Value**: Your AWS Elastic IP
    - **TTL**: `3600` (or Automatic)
6. Click **Save**

### Verify A Record

Wait 5-10 minutes, then test:

```bash
# From any computer
dig mail.covenlabs.space +short
```

**Expected output:**
```
35.179.234.59
```

If you see your IP address, the A record is working!

## MX Record

The MX (Mail Exchange) record tells other email servers where to deliver emails for your domain.

### Configuration

**In Namecheap:**

| Field | Value | Example |
|-------|-------|---------|
| Type | MX Record | MX |
| Host | @ | @ |
| Value | mail.covenlabs.space | mail.covenlabs.space |
| Priority | 10 | 10 |
| TTL | Automatic or 3600 | 3600 |

!!! info "Host Field"
    - `@` represents your root domain (covenlabs.space)
    - Some providers use blank field or the domain name itself
    - This means emails to `user@covenlabs.space` will be routed here

### Priority Explained

The priority number determines which server to try first:

- **Lower number** = Higher priority
- **Common values**: 10, 20, 30
- **Single server**: Use 10

If you have multiple mail servers:

```
Priority 10: mail1.covenlabs.space (try first)
Priority 20: mail2.covenlabs.space (try second)
Priority 30: mail3.covenlabs.space (try third)
```

### Add the Record

1. In your DNS management panel
2. Click **Add New Record**
3. Select **MX Record**
4. Enter:
    - **Host**: `@` (or blank, or your domain)
    - **Value**: `mail.covenlabs.space`
    - **Priority**: `10`
    - **TTL**: `3600` (or Automatic)
5. Click **Save**

!!! warning "Important"
    The MX record should point to a hostname (mail.covenlabs.space), NOT an IP address!

### Verify MX Record

Wait 5-10 minutes, then test:

```bash
# From any computer
dig covenlabs.space MX +short
```

**Expected output:**
```
10 mail.covenlabs.space.
```

You can also use online tools:

- [MXToolbox](https://mxtoolbox.com/)
- [DNSChecker](https://dnschecker.org/)

### Test Both Records Together

```bash
# Check MX record
dig covenlabs.space MX +short

# Then check the A record it points to
dig mail.covenlabs.space +short

# Or do it in one command
dig covenlabs.space MX +short | awk '{print $2}' | xargs dig +short
```

This should show your IP address at the end.

## Common Issues

### A Record Not Resolving

**Problem**: `dig mail.covenlabs.space` returns nothing

**Solutions**:
- Wait longer (up to 30 minutes)
- Check you saved the record
- Verify the host field is `mail` not `mail.covenlabs.space`
- Try flushing your DNS cache:
  ```bash
  # Linux
  sudo systemd-resolve --flush-caches

  # Mac
  sudo dscacheutil -flushcache
  ```

### MX Record Points to IP

**Problem**: MX record value is `35.179.234.59` instead of `mail.covenlabs.space`

**Solution**:
- MX records must point to a hostname, not an IP
- Change the value to `mail.covenlabs.space`
- Some providers require trailing dot: `mail.covenlabs.space.`

### Wrong Host Field

**Problem**: MX record points to wrong domain

**Common mistakes**:
- Host field is `mail` (wrong) - should be `@`
- Creates: `mail.covenlabs.space` MX record instead of `covenlabs.space`

**Solution**:
- Host field for MX should be `@` or blank
- This makes MX work for the root domain

## Visual Verification

You can use visual tools to verify:

1. **MXToolbox**: https://mxtoolbox.com/SuperTool.aspx
    - Enter your domain: `covenlabs.space`
    - Should show your MX record and IP

2. **DNSChecker**: https://dnschecker.org/
    - Check propagation worldwide
    - Verify A and MX records

3. **Google Admin Toolbox**: https://toolbox.googleapps.com/apps/dig/
    - Test DNS records
    - Shows detailed information

## Complete Example

For domain `covenlabs.space` with IP `35.179.234.59`:

**A Record:**
```
Host: mail
Type: A
Value: 35.179.234.59
TTL: 3600
```

**MX Record:**
```
Host: @
Type: MX
Value: mail.covenlabs.space
Priority: 10
TTL: 3600
```

**Result:**
- Email to `user@covenlabs.space` goes to `mail.covenlabs.space`
- `mail.covenlabs.space` resolves to `35.179.234.59`
- Email delivered to your AWS server

## Next Steps

Once your A and MX records are working, continue to [SPF Record](spf-record.md) configuration.
