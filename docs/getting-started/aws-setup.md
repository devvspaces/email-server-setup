# AWS Setup

This page covers the initial AWS configuration needed before installing the mail server software.

## Step 1: Update Your System

First, connect to your EC2 instance via SSH and update the system:

```bash
# Update package list and upgrade installed packages
sudo apt update && sudo apt upgrade -y
```

This ensures you have the latest security patches and software versions.

## Step 2: Set the Hostname

Your mail server needs a proper hostname that matches your DNS records:

```bash
# Set hostname to your mail server domain
sudo hostnamectl set-hostname mail.covenlabs.space
```

Replace `covenlabs.space` with your actual domain.

**Verify the hostname:**

```bash
hostnamectl
```

You should see your new hostname displayed.

## Step 3: Configure /etc/hosts

Edit the hosts file to add your mail server:

```bash
sudo nano /etc/hosts
```

Add this line (replace with your actual Elastic IP):

```
YOUR_ELASTIC_IP mail.covenlabs.space mail
```

**Example:**

```
35.179.234.59 mail.covenlabs.space mail
127.0.0.1 localhost

# The following lines are desirable for IPv6 capable hosts
::1 ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
ff02::3 ip6-allhosts
```

Save and exit (`Ctrl+X`, then `Y`, then `Enter` in nano).

## Step 4: Configure Security Group

In your AWS Console:

1. Go to **EC2** → **Security Groups**
2. Select your instance's security group
3. Click **Edit inbound rules**
4. Add the following rules:

| Type | Protocol | Port Range | Source | Description |
|------|----------|------------|--------|-------------|
| SSH | TCP | 22 | Your IP | SSH access |
| SMTP | TCP | 25 | 0.0.0.0/0 | SMTP |
| Custom TCP | TCP | 587 | 0.0.0.0/0 | SMTP Submission |
| HTTP | TCP | 80 | 0.0.0.0/0 | Let's Encrypt |
| HTTPS | TCP | 443 | 0.0.0.0/0 | HTTPS (optional) |
| Custom TCP | TCP | 993 | 0.0.0.0/0 | IMAPS (optional) |

!!! warning "Port 25 Note"
    Even though you add port 25 to security group, AWS blocks it at a higher level. You still need to request removal of email sending limitations.

## Step 5: Verify Elastic IP

Make sure you have an Elastic IP attached:

1. Go to **EC2** → **Elastic IPs**
2. Check if you have an Elastic IP allocated
3. Verify it's associated with your mail server instance

**If you don't have an Elastic IP:**

1. Click **Allocate Elastic IP address**
2. Click **Allocate**
3. Select the new Elastic IP
4. Click **Actions** → **Associate Elastic IP address**
5. Select your instance
6. Click **Associate**

!!! info "Important"
    Note down your Elastic IP address - you'll need it for DNS configuration.

## Step 6: Request Port 25 Access

This is crucial for sending emails:

1. Go to [AWS Support Center](https://console.aws.amazon.com/support/home)
2. Click **Create case**
3. Select **Service limit increase**
4. Fill in the form:
    - **Limit type**: EC2 Instances
    - **Request 1**:
        - **Region**: Your instance region
        - **Primary Instance Type**: Your instance type
        - **Limit**: Email Sending Limitations
        - **New limit value**: Removal of Port 25 restrictions
    - **Use case description**:
    ```
    I am setting up a transactional email server for my domain covenlabs.space
    using the mail server at mail.covenlabs.space (IP: YOUR_ELASTIC_IP).
    I need to send transactional emails from my application. I have proper
    SPF, DKIM, and DMARC records configured and will follow email best practices.
    ```
    - **Elastic IP**: Your Elastic IP address
    - **Reverse DNS record**: mail.covenlabs.space

5. Click **Submit**

!!! note "Processing Time"
    AWS typically processes these requests within 24 hours. You can continue with the setup while waiting.

## Step 7: Configure Reverse DNS (PTR Record)

Once your Port 25 request is approved, set up reverse DNS:

1. Go to **EC2** → **Elastic IPs**
2. Select your Elastic IP
3. Click **Actions** → **Update reverse DNS**
4. Enter: `mail.covenlabs.space`
5. Click **Update**

!!! warning "Prerequisites for PTR Record"
    - The A record `mail.covenlabs.space` must already point to this IP
    - Your Port 25 restriction removal must be approved
    - If the option is grayed out, you may need to request it through AWS Support

**Verify PTR record:**

```bash
# From your local machine or the server
dig -x YOUR_ELASTIC_IP +short
```

Should return: `mail.covenlabs.space.`

## Step 8: Install Basic Tools

Install some helpful tools for testing and management:

```bash
# Install basic tools
sudo apt install -y \
    net-tools \
    dnsutils \
    curl \
    wget \
    telnet \
    mailutils \
    vim
```

## Verification Checklist

Before proceeding, verify:

- [ ] System is updated (`sudo apt update && sudo apt upgrade`)
- [ ] Hostname is set (`hostnamectl`)
- [ ] /etc/hosts is configured
- [ ] Security group allows necessary ports
- [ ] Elastic IP is attached and noted down
- [ ] Port 25 restriction removal requested
- [ ] Basic tools are installed

## Next Steps

Once your AWS instance is configured, proceed to [DNS Configuration](../dns/overview.md) to set up your domain's DNS records.

!!! tip "Continue While Waiting"
    You can configure DNS and even install the mail server software while waiting for AWS Port 25 approval. You just won't be able to send external emails until it's approved.
