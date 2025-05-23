

This document outlines the end-to-end process for enabling SLURM job email notifications in the CamberCloud HPC cluster, which is hosted on AWS and uses Google Workspace (Gmail) for email delivery.

### Overview

Cluster Location: AWS (Amazon EC2)

Mail Provider: Google Workspace

Mail Type: No-authenticated SMTP Relay via IP Whitelisting

Email Sender: hpc-noreply@cambercloud.com

Relay Host: smtp-relay.gmail.com



### 1. Google Workspace Configuration

Step 1: Set up SMTP Relay in Google Admin

Go to [Google Admin Console](https://admin.google.com/)

Navigate to:

Apps > Google Workspace > Gmail > Routing > SMTP Relay Service https://admin.google.com/ac/apps/gmail/routing

Add a new SMTP Relay:

Allowed senders: Only addresses in my domains

Authentication: Only accept mail from specified IP addresses

⚠️ Note:Add the public IP address of the NAT Gateway (We are using NAT for Head Node).we can check the out bound traffic IP by 'curl https://ifconfig.me'

Uncheck Require SMTP Authentication

Save



### 2. EC2 Node Preparation (Head & Login Nodes)

Step 1: Install Mail Tool

sudo dnf install mailx ca-certificates -y

Step 2: Configure Mail Program

Add /etc/mail.rc with the following content:

set smtp=smtp-relay.gmail.com:587
set from="hpc-noreply@cambercloud.com"
set ssl-verify=ignore
set nss-config-dir=/etc/pki/nssdb

Set appropriate permissions:

chmod 644 /etc/mail.rc


3. Test Mail

echo "Test email from SLURM node" | mail -s "SLURM Test" youruser@cambercloud.com

### 3. SLURM Configuration (on Head Node)

Edit /etc/slurm/slurm.conf:

MailProg=/usr/bin/mail
MailDomain=cambercloud.com

Use which mail to confirm the path of the mail tool.

Restart SLURM Controller

sudo systemctl restart slurmctld.
Only Head Node Needs Restart.SLURM controller runs only on the head node.

Login Node Mail: Configure mail identically if sending mail directly from login node.

### 4. SLURM Job Script Example

#!/bin/bash
#SBATCH --job-name=example
#SBATCH --output=job.out
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=youruser@cambercloud.com

srun hostname

If MailDomain is configured, you can also write:

```
#SBATCH --mail-user=youruser
```

SLURM will expand it to youruser@cambercloud.com.