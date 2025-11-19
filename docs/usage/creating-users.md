# Creating Mail Users

Guide to creating additional mail users on your email server.

## Overview

Each mail user on your server has:

- **Username** - Used for SMTP authentication
- **Password** - Secure password for authentication
- **Maildir** - Directory for storing emails (if using IMAP)
- **System account** - Linux user account

## Quick Create User

### Basic Command

```bash
# Create user
sudo useradd -m -s /bin/bash username

# Set password
sudo passwd username

# Create Maildir
sudo mkdir -p /home/username/Maildir/{cur,new,tmp}

# Set ownership
sudo chown -R username:username /home/username/Maildir

# Set permissions
sudo chmod -R 700 /home/username/Maildir
```

### Example

```bash
# Create user 'support'
sudo useradd -m -s /bin/bash support
sudo passwd support
# Enter password when prompted

# Create Maildir
sudo mkdir -p /home/support/Maildir/{cur,new,tmp}
sudo chown -R support:support /home/support/Maildir
sudo chmod -R 700 /home/support/Maildir
```

## Step-by-Step Guide

### 1. Create System User

```bash
# Create user with home directory
sudo useradd -m -s /bin/bash support
```

**Options explained:**
- `-m` - Create home directory
- `-s /bin/bash` - Set shell (required for some features)
- `support` - Username

**Verify user created:**
```bash
id support

# Output:
# uid=1001(support) gid=1001(support) groups=1001(support)
```

### 2. Set Password

```bash
# Set password interactively
sudo passwd support
```

**Enter a strong password when prompted.**

**Password requirements:**
- Minimum 8 characters (recommended 12+)
- Mix of uppercase, lowercase, numbers
- Special characters recommended
- Don't reuse passwords

**Example strong password:**
```
Support_Password_2024!
```

### 3. Create Maildir Structure

```bash
# Create Maildir folders
sudo mkdir -p /home/support/Maildir/{cur,new,tmp}
```

**What these folders mean:**
- `new/` - Newly delivered messages
- `cur/` - Messages that have been seen
- `tmp/` - Temporary storage during delivery

### 4. Set Ownership

```bash
# Set correct owner
sudo chown -R support:support /home/support/Maildir
```

This ensures the user can read/write their own mail.

### 5. Set Permissions

```bash
# Restrict access to owner only
sudo chmod -R 700 /home/support/Maildir
```

**Permissions:**
- `700` means owner can read/write/execute
- Group and others have no access
- Protects email privacy

### 6. Test Authentication

```bash
# Test user can authenticate
doveadm auth test support

# Or with password
doveadm auth test -x service=smtp support Support_Password_2024!
```

**Expected output:**
```
passdb: support auth succeeded
extra fields:
  user=support
```

## Common Use Cases

### Support Email

```bash
# Create support user
sudo useradd -m -s /bin/bash support
sudo passwd support
# Password: Support_Email_2024!

# Create Maildir
sudo mkdir -p /home/support/Maildir/{cur,new,tmp}
sudo chown -R support:support /home/support/Maildir
sudo chmod -R 700 /home/support/Maildir

# Test
doveadm auth test support
```

**Usage:**
```
From: support@covenlabs.space
SMTP User: support
SMTP Password: Support_Email_2024!
```

### No-Reply Email

```bash
# Create noreply user
sudo useradd -m -s /bin/bash noreply
sudo passwd noreply
# Password: NoReply_Strong_Pass_2024!

# Create Maildir
sudo mkdir -p /home/noreply/Maildir/{cur,new,tmp}
sudo chown -R noreply:noreply /home/noreply/Maildir
sudo chmod -R 700 /home/noreply/Maildir
```

**Usage:**
```
From: noreply@covenlabs.space
Reply-To: support@covenlabs.space
```

### Department Emails

```bash
# Sales email
sudo useradd -m -s /bin/bash sales
sudo passwd sales
sudo mkdir -p /home/sales/Maildir/{cur,new,tmp}
sudo chown -R sales:sales /home/sales/Maildir
sudo chmod -R 700 /home/sales/Maildir

# Marketing email
sudo useradd -m -s /bin/bash marketing
sudo passwd marketing
sudo mkdir -p /home/marketing/Maildir/{cur,new,tmp}
sudo chown -R marketing:marketing /home/marketing/Maildir
sudo chmod -R 700 /home/marketing/Maildir
```

## Automated User Creation Script

### create-mail-user.sh

```bash
#!/bin/bash
# Create a mail user with Maildir

if [ -z "$1" ]; then
    echo "Usage: $0 <username>"
    exit 1
fi

USERNAME=$1

# Check if user exists
if id "$USERNAME" &>/dev/null; then
    echo "User $USERNAME already exists!"
    exit 1
fi

echo "Creating mail user: $USERNAME"

# Create user
sudo useradd -m -s /bin/bash "$USERNAME"

# Set password
sudo passwd "$USERNAME"

# Create Maildir
sudo mkdir -p "/home/$USERNAME/Maildir/{cur,new,tmp}"

# Set ownership
sudo chown -R "$USERNAME:$USERNAME" "/home/$USERNAME/Maildir"

# Set permissions
sudo chmod -R 700 "/home/$USERNAME/Maildir"

echo ""
echo "✓ User $USERNAME created successfully!"
echo ""
echo "SMTP Settings:"
echo "  From: $USERNAME@covenlabs.space"
echo "  SMTP User: $USERNAME"
echo "  SMTP Password: (password you just set)"
echo ""

# Test authentication
echo "Testing authentication:"
doveadm auth test "$USERNAME"
```

**Save and use:**

```bash
# Save script
sudo nano /usr/local/bin/create-mail-user.sh

# Make executable
sudo chmod +x /usr/local/bin/create-mail-user.sh

# Use it
sudo /usr/local/bin/create-mail-user.sh support
```

## Managing Users

### List All Mail Users

```bash
# List all users with home directories
ls -la /home/
```

### Check User Details

```bash
# View user information
id username

# Check user's home directory
ls -la /home/username/

# Check Maildir
ls -la /home/username/Maildir/
```

### Change User Password

```bash
# Change password
sudo passwd username
```

### Delete User

```bash
# Delete user but keep home directory
sudo userdel username

# Delete user and home directory
sudo userdel -r username
```

!!! warning "Delete Carefully"
    Deleting a user removes their email access. Consider backing up first.

## Email Aliases

To have multiple email addresses point to one user:

### Using Postfix Aliases

```bash
# Edit aliases file
sudo nano /etc/aliases
```

Add:
```
# Redirect emails
info:     support
contact:  support
hello:    support
```

**Rebuild aliases:**
```bash
sudo newaliases
sudo systemctl reload postfix
```

Now emails to `info@covenlabs.space`, `contact@covenlabs.space`, and `hello@covenlabs.space` will go to the `support` user.

## User Authentication Details

### For Applications

Once user is created, use these details:

```python
# Python example
smtp_user = "support"  # or "support@covenlabs.space"
smtp_password = "Support_Email_2024!"
smtp_from = "support@covenlabs.space"
```

### For Email Clients

```
SMTP Server: mail.covenlabs.space
SMTP Port: 587
Encryption: STARTTLS
Username: support
Password: Support_Email_2024!
From Address: support@covenlabs.space
```

## Security Best Practices

### Strong Passwords

Use password generator:

```bash
# Generate random password
openssl rand -base64 16

# Output: 6J8K9L2mN5pQ7rS9t
```

### Password Storage

Store passwords securely:

```bash
# Create password file (readable only by root)
sudo nano /root/.mail-passwords

# Add:
# support: Support_Email_2024!
# noreply: NoReply_Strong_Pass_2024!

# Protect file
sudo chmod 600 /root/.mail-passwords
```

### Limit User Capabilities

Mail users don't need shell access in some cases:

```bash
# Create user without shell (for send-only accounts)
sudo useradd -m -s /usr/sbin/nologin username

# They can still authenticate for SMTP
```

## Troubleshooting

### User Can't Authenticate

**Problem:** Authentication fails

**Check:**

```bash
# 1. User exists
id username

# 2. Password is set
sudo passwd username

# 3. Test authentication
doveadm auth test username

# 4. Check Dovecot logs
sudo journalctl -u dovecot | grep username
```

### Maildir Permissions Wrong

**Problem:** Permission denied errors

**Fix:**

```bash
# Reset ownership
sudo chown -R username:username /home/username/Maildir

# Reset permissions
sudo chmod -R 700 /home/username/Maildir
```

### User Deleted But Still Authenticates

**Problem:** Deleted user can still login

**Cause:** User deleted but home directory remains

**Fix:**

```bash
# Delete user AND home directory
sudo userdel -r username

# Verify deleted
id username  # Should show "no such user"
```

## Quota Management (Optional)

To limit mailbox size per user:

```bash
# Edit Dovecot quota config
sudo nano /etc/dovecot/conf.d/90-quota.conf
```

Add:
```bash
plugin {
  quota = maildir:User quota
  quota_rule = *:storage=1GB
  quota_rule2 = Trash:storage=+100MB
}
```

**Restart Dovecot:**
```bash
sudo systemctl restart dovecot
```

## Multiple Domains

If you want users from different domains (advanced):

```bash
# Create users like:
user1@domain1.com → user1_domain1
user2@domain2.com → user2_domain2

# Or use virtual users (see Dovecot virtual users documentation)
```

## Checking User's Emails

### List Emails

```bash
# List emails in user's maildir
sudo ls -la /home/username/Maildir/new/
sudo ls -la /home/username/Maildir/cur/
```

### Read Email

```bash
# Read a specific email
sudo cat /home/username/Maildir/new/1234567890.12345.mail
```

### Count Emails

```bash
# Count new emails
sudo find /home/username/Maildir/new/ -type f | wc -l

# Count all emails
sudo find /home/username/Maildir/ -type f | wc -l
```

## Backup User

### Backup Maildir

```bash
# Backup user's emails
sudo tar -czf support-backup-$(date +%Y%m%d).tar.gz /home/support/Maildir

# Restore
sudo tar -xzf support-backup-20240101.tar.gz -C /
```

## Example Complete Setup

Creating 3 common mail users:

```bash
# 1. Support email
sudo useradd -m -s /bin/bash support
sudo passwd support
sudo mkdir -p /home/support/Maildir/{cur,new,tmp}
sudo chown -R support:support /home/support/Maildir
sudo chmod -R 700 /home/support/Maildir

# 2. No-reply email
sudo useradd -m -s /usr/sbin/nologin noreply
sudo passwd noreply
sudo mkdir -p /home/noreply/Maildir/{cur,new,tmp}
sudo chown -R noreply:noreply /home/noreply/Maildir
sudo chmod -R 700 /home/noreply/Maildir

# 3. Info email
sudo useradd -m -s /bin/bash info
sudo passwd info
sudo mkdir -p /home/info/Maildir/{cur,new,tmp}
sudo chown -R info:info /home/info/Maildir
sudo chmod -R 700 /home/info/Maildir

# Test all
doveadm auth test support
doveadm auth test noreply
doveadm auth test info
```

## Best Practices

1. **Use strong passwords** - At least 12 characters
2. **Document users** - Keep a list of created users
3. **Limit creation** - Only create users you need
4. **Regular audits** - Review users periodically
5. **Delete unused** - Remove users no longer needed
6. **Backup regularly** - Backup Maildir directories
7. **Test authentication** - Verify users work after creation
8. **Secure passwords** - Store passwords in password manager

## Next Steps

- [Connection Details](connection-details.md) - Use the new user for SMTP
- [Python Example](python-example.md) - Send emails as the new user
- [Troubleshooting](../reference/troubleshooting.md) - Fix any issues

!!! tip "Remember"
    Each user you create can send emails from `username@covenlabs.space` using their credentials for SMTP authentication.
