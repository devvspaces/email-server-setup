# Prerequisites

Before you begin setting up your email server, make sure you have the following:

## Required Items

### 1. AWS EC2 Instance

- **OS**: Ubuntu 20.04 LTS or 22.04 LTS
- **Instance Type**: t2.micro or larger (t2.small recommended)
- **Storage**: At least 8GB (20GB+ recommended for production)
- **Elastic IP**: You must have an Elastic IP attached (not just a public IP)

!!! warning "Elastic IP is Required"
    A regular public IP will change when you stop/start your instance. You need an Elastic IP for stable email service and PTR record configuration.

### 2. Domain Name

- A registered domain name (e.g., `covenlabs.space`)
- Access to DNS management for the domain
- Common providers: Namecheap, GoDaddy, Cloudflare, Route 53

### 3. AWS Account Access

You'll need permissions to:

- Configure Security Groups
- Attach Elastic IPs
- Request Port 25 restriction removal
- Configure reverse DNS (PTR records)

### 4. DNS Provider Access

- Ability to add/edit DNS records:
    - A records
    - MX records
    - TXT records (for SPF, DKIM, DMARC)

### 5. SSH Access

- SSH client (Terminal on Mac/Linux, PuTTY on Windows)
- Your EC2 instance's private key (.pem file)
- Basic command-line knowledge

## Important AWS Limitations

### Port 25 Restriction

!!! danger "AWS Port 25 Blocked by Default"
    AWS blocks outbound port 25 on all new EC2 instances to prevent spam. You MUST request removal of this restriction for full email functionality.

**How to request removal:**

1. Go to [AWS Support Center](https://console.aws.amazon.com/support/home)
2. Create a new case
3. Select "Service Limit Increase"
4. Choose "EC2 Instances" → "Email Sending Limitations"
5. Fill in:
    - Elastic IP address
    - Reverse DNS record (mail.yourdomain.com)
    - Brief explanation of use case
6. Submit and wait for approval (usually within 24 hours)

## Security Group Configuration

Your EC2 security group must allow these ports:

| Port | Protocol | Purpose | Required |
|------|----------|---------|----------|
| 22   | TCP      | SSH access | Yes |
| 25   | TCP      | SMTP (after AWS approval) | Yes |
| 587  | TCP      | SMTP Submission (TLS) | Yes |
| 465  | TCP      | SMTPS (optional) | No |
| 143  | TCP      | IMAP | Optional |
| 993  | TCP      | IMAPS (recommended) | Optional |
| 80   | TCP      | HTTP (for Let's Encrypt) | Yes |
| 443  | TCP      | HTTPS (optional) | No |

**Example Security Group Rules:**

```
Inbound Rules:
- SSH (22) from Your IP
- SMTP (25) from 0.0.0.0/0
- Submission (587) from 0.0.0.0/0
- HTTP (80) from 0.0.0.0/0 (for SSL certificate)
- HTTPS (443) from 0.0.0.0/0
- IMAPS (993) from 0.0.0.0/0 (optional)

Outbound Rules:
- All traffic to 0.0.0.0/0
```

## Knowledge Requirements

You should be comfortable with:

- Basic Linux commands (`cd`, `ls`, `nano` or `vim`)
- SSH connections
- Copy/paste in terminal
- Understanding of DNS concepts
- Basic networking concepts

!!! tip "Don't Worry!"
    If you're not familiar with all of these, the guide provides detailed step-by-step instructions. You can learn as you go!

## Estimated Time

- **Initial setup**: 1-2 hours
- **DNS propagation wait**: 5-30 minutes per record
- **AWS Port 25 approval**: Up to 24 hours
- **Testing and verification**: 30 minutes

**Total**: 2-4 hours (plus AWS approval time)

## Cost Estimate

- **EC2 t2.micro**: ~$8-10/month (free tier eligible for 12 months)
- **Elastic IP**: Free when attached to running instance
- **Domain**: $10-15/year (varies by provider)
- **Let's Encrypt SSL**: Free

**Monthly ongoing cost**: ~$8-10 USD

## Ready to Start?

Once you have all the prerequisites, continue to [AWS Setup](aws-setup.md) to configure your instance.
