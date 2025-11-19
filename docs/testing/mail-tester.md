# Using Mail-Tester.com

Mail-Tester.com is a free service that analyzes your email and provides a deliverability score out of 10.

## What is Mail-Tester?

Mail-Tester checks your email for:

- **Authentication** - SPF, DKIM, DMARC
- **Content** - Spam trigger words
- **Technical** - Email formatting, headers
- **Blacklists** - RBL/DNSBL listings
- **Server** - IP reputation

It provides a score (0-10) and detailed feedback on what needs improvement.

## How to Use Mail-Tester

### Step 1: Get Test Address

1. Go to https://www.mail-tester.com/
2. You'll see a unique email address like:
   ```
   test-xxxxxx@mail-tester.com
   ```
3. Copy this address (it's valid for a few minutes)

### Step 2: Send Test Email

Send an email to the provided address:

```bash
swaks --to test-xxxxxx@mail-tester.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword123!' \
      --tls \
      --header "Subject: Email Server Test" \
      --body "Testing my email server configuration. This is a test message to verify deliverability."
```

Or from your application:

```python
import smtplib
from email.mime.text import MIMEText

msg = MIMEText("Testing my email server configuration.")
msg['Subject'] = "Email Server Test"
msg['From'] = "mailuser@covenlabs.space"
msg['To'] = "test-xxxxxx@mail-tester.com"

with smtplib.SMTP('mail.covenlabs.space', 587) as server:
    server.starttls()
    server.login('mailuser', 'YourPassword123!')
    server.send_message(msg)
```

### Step 3: Check Results

1. Go back to mail-tester.com
2. Click "Then check your score"
3. Review the results

## Understanding Your Score

### Score Ranges

| Score | Status | Meaning |
|-------|--------|---------|
| 10/10 | Perfect | Excellent deliverability |
| 8-9/10 | Good | Minor improvements possible |
| 6-7/10 | Fair | Some issues to fix |
| 4-5/10 | Poor | Likely to go to spam |
| 0-3/10 | Failed | Will be rejected/spam |

### What Score to Aim For

- **8+/10** - Good enough for production
- **9+/10** - Excellent
- **10/10** - Perfect (ideal but not always achievable)

!!! tip "First Test"
    Don't worry if your first score isn't perfect. Work through the recommendations to improve it.

## Common Test Categories

### 1. Authentication (SPF/DKIM/DMARC)

**Good Result:**
```
✓ You're not on any blacklist
✓ Your message has a valid SPF record
✓ Your message is correctly signed with DKIM
✓ Your message has a valid DMARC record
```

**If Failed:**
- Check SPF record: `dig covenlabs.space TXT +short`
- Check DKIM: `dig mail._domainkey.covenlabs.space TXT +short`
- Check DMARC: `dig _dmarc.covenlabs.space TXT +short`
- See [Verification](verification.md) guide

### 2. Blacklist Check

**Good Result:**
```
✓ Your IP is not blacklisted
```

**If Blacklisted:**
- Identify which blacklist
- Request delisting (usually requires form submission)
- Common blacklists:
  - Spamhaus
  - SpamCop
  - Barracuda
  - SORBS

**Check blacklists manually:**
```
https://mxtoolbox.com/blacklists.aspx
Enter: 35.179.234.59
```

### 3. Reverse DNS (PTR)

**Good Result:**
```
✓ Your server has a reverse DNS entry
```

**If Failed:**
- Check PTR: `dig -x 35.179.234.59 +short`
- Set in AWS Elastic IP settings
- See [PTR Record](../dns/ptr-record.md) guide

### 4. Message Content

**Good Result:**
```
✓ You do not use any spam words
✓ Your message is not identified as spam
```

**If Failed:**
- Avoid spam trigger words:
  - "Free", "Click here", "Buy now"
  - Excessive caps: "FREE MONEY"
  - Multiple exclamation marks!!!
- Use balanced text-to-link ratio
- Include plain text version

### 5. Message Headers

**Good Result:**
```
✓ Your message contains Message-ID header
✓ Your message contains Date header
✓ Your message is correctly formatted
```

**If Failed:**
- Most email libraries add these automatically
- Ensure using proper MIME formatting

### 6. Broken Links

**Good Result:**
```
✓ You do not use any broken link
```

**If Failed:**
- Check all URLs in email work
- Test links before sending

### 7. Server Settings

**Good Result:**
```
✓ Your server is not using a dynamic IP
✓ Your server is not listed as bad MX
```

**If Failed:**
- Use static IP (Elastic IP in AWS)
- Ensure MX record points to correct server

## Example Perfect Score

Here's what a 10/10 result looks like:

```
Your score: 10/10

✓ You're not on any blacklist
✓ Your message has a valid SPF record
✓ Your message is correctly signed with DKIM
✓ Your message has a valid DMARC record
✓ Your server has a reverse DNS entry
✓ Your message contains a Message-ID
✓ Your message is correctly formatted
✓ Your message is not identified as spam
✓ You do not use any spam words
✓ You do not use any broken link
✓ Your server is not using a dynamic IP
```

## Improving Your Score

### Common Issues and Fixes

#### Issue: "No SPF Record"

**Fix:**
```bash
# Add SPF record to DNS
Host: @
Type: TXT
Value: v=spf1 mx ip4:35.179.234.59 ~all
```

Verify:
```bash
dig covenlabs.space TXT +short | grep spf
```

#### Issue: "DKIM Not Signed"

**Fix:**
```bash
# Check OpenDKIM is running
sudo systemctl status opendkim

# Test DKIM key
sudo opendkim-testkey -d covenlabs.space -s mail -vvv

# Check Postfix milter config
postconf | grep milter
```

#### Issue: "No DMARC Record"

**Fix:**
```bash
# Add DMARC record to DNS
Host: _dmarc
Type: TXT
Value: v=DMARC1; p=none; rua=mailto:dmarc@covenlabs.space
```

Verify:
```bash
dig _dmarc.covenlabs.space TXT +short
```

#### Issue: "No Reverse DNS"

**Fix:**
1. Go to AWS EC2 Console
2. Select Elastic IPs
3. Select your IP
4. Actions → Update reverse DNS
5. Enter: `mail.covenlabs.space`

Verify:
```bash
dig -x 35.179.234.59 +short
```

#### Issue: "Blacklisted IP"

**Fix:**
1. Identify blacklist: Click details in Mail-Tester
2. Visit blacklist removal page
3. Submit delisting request
4. May take 24-48 hours

**Prevent future listings:**
- Never send unsolicited email
- Monitor for compromised accounts
- Implement rate limiting

## Testing Different Scenarios

### Test with HTML Email

```bash
swaks --to test-xxxxxx@mail-tester.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword123!' \
      --tls \
      --header "Subject: HTML Email Test" \
      --header "Content-Type: text/html" \
      --body "<html><body><h1>Test</h1><p>This is an HTML email.</p></body></html>"
```

### Test with Links

```bash
swaks --to test-xxxxxx@mail-tester.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword123!' \
      --tls \
      --header "Subject: Email with Links" \
      --body "Visit our website: https://www.example.com"
```

### Test with Attachment

```bash
# Create test file
echo "Test attachment" > /tmp/test.txt

swaks --to test-xxxxxx@mail-tester.com \
      --from mailuser@covenlabs.space \
      --server mail.covenlabs.space \
      --port 587 \
      --auth LOGIN \
      --auth-user mailuser \
      --auth-password 'YourPassword123!' \
      --tls \
      --header "Subject: Email with Attachment" \
      --body "Please see attached file." \
      --attach /tmp/test.txt
```

## Reading Detailed Results

### SPF Details

Mail-Tester shows:
```
SPF Record: v=spf1 mx ip4:35.179.234.59 ~all
Result: pass
```

This means:
- SPF record found
- Sending IP matches authorized IP
- SPF check passed

### DKIM Details

Mail-Tester shows:
```
DKIM Signature: d=covenlabs.space s=mail
Result: pass
```

This means:
- Email is signed with DKIM
- Signature is valid
- Domain matches

### DMARC Details

Mail-Tester shows:
```
DMARC Record: v=DMARC1; p=none
Result: pass
```

This means:
- DMARC record exists
- SPF or DKIM aligned
- DMARC check passed

## Alternative Testing Services

### 1. DKIMValidator

```
https://dkimvalidator.com/
```

**Features:**
- Detailed DKIM analysis
- Shows signature details
- Email source view

### 2. GlockApps

```
https://glockapps.com/
```

**Features:**
- Inbox placement testing
- Multiple email providers
- Paid service (free trial)

### 3. Mail-Tester Alternative

```
https://www.appmaildev.com/en/dkim
```

**Features:**
- DKIM validation
- Free
- Simple interface

### 4. MXToolbox Email Header Analyzer

```
https://mxtoolbox.com/EmailHeaders.aspx
```

**Features:**
- Analyze email headers
- Check authentication
- Trace email path

## Frequency of Testing

### During Setup

- Test after each major configuration change
- Test after adding SPF, DKIM, DMARC
- Test after SSL/TLS setup
- Test before going to production

### After Going Live

- Weekly during first month
- Monthly thereafter
- After any server changes
- If deliverability issues occur

## Limitations of Mail-Tester

**What it doesn't test:**
- Actual inbox placement at Gmail, Outlook, etc.
- IP reputation over time
- Domain reputation
- User engagement metrics

**What it does test well:**
- Technical configuration
- Authentication setup
- Basic content issues
- Blacklist status

!!! note "Use Multiple Tests"
    Mail-Tester is great for technical validation, but also send test emails to real Gmail, Outlook, and Yahoo accounts to verify actual delivery.

## Troubleshooting Low Scores

### Score Below 8

**Common causes:**
1. Missing authentication (SPF, DKIM, DMARC)
2. No reverse DNS
3. Blacklisted IP
4. Poor content

**Action:**
- Review each failed check
- Fix issues one by one
- Re-test after each fix

### Score Below 5

**Common causes:**
1. Multiple authentication failures
2. Blacklisted on multiple lists
3. Severely bad content
4. Open relay

**Action:**
- Complete full [Verification](verification.md) checklist
- Consider requesting new IP from AWS
- Review [Troubleshooting](../reference/troubleshooting.md)

## Success Criteria

Your email server is ready when:

- [ ] Mail-Tester score is 8/10 or higher
- [ ] SPF passes
- [ ] DKIM passes
- [ ] DMARC passes
- [ ] Not on any blacklists
- [ ] Has reverse DNS
- [ ] Score consistent across multiple tests

## Next Steps

After achieving a good Mail-Tester score:

1. [Connection Details](../usage/connection-details.md) - Connect your applications
2. [Python Example](../usage/python-example.md) - Send emails from code
3. [Troubleshooting](../reference/troubleshooting.md) - If issues arise

!!! success "Good Score Achieved"
    A Mail-Tester score of 8+ means your email server is properly configured and ready for production use!
