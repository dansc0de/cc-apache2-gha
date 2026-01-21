# EC2 Apache Demo

This repository is part of the CS 1660/2060 virtualization lecture. It demonstrates launching an EC2 instance, configuring security groups, and verifying the setup with a GitHub Action.

## What We're Proving

1. You can provision a virtual server in AWS with a single CLI command
2. Security groups control network access at the instance level
3. CI/CD pipelines can verify infrastructure is configured correctly

## Prerequisites

Before running the GitHub Action, you need a working EC2 instance with Apache installed.

### Create a Security Group
```bash
# Create the security group
aws ec2 create-security-group \
  --group-name apache-demo-sg \
  --description "HTTP from anywhere, SSH from my IP"

# Allow HTTP from anywhere
aws ec2 authorize-security-group-ingress \
  --group-name apache-demo-sg \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0

# Allow SSH from your current IP only
MY_IP=$(curl -s https://checkip.amazonaws.com)
aws ec2 authorize-security-group-ingress \
  --group-name apache-demo-sg \
  --protocol tcp \
  --port 22 \
  --cidr ${MY_IP}/32
```

### Launch the EC2 Instance

you need an Amazon Machine Image to launch first. 

```bash
# @note: 099720109477 is Canonical's AWS Account ID
aws ec2 describe-images \
  --owners 099720109477 \
  --filters "Name=name,Values=ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*" \
  --query 'sort_by(Images, &CreationDate)[-1].[ImageId,Name]' \
  --output text
```

```bash
aws ec2 run-instances \
  --image-id ami-xxxx \
  --instance-type t3.micro \
  --key-name your-key-pair \
  --security-groups apache-demo-sg \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=apache-demo}]'
```

Note: The AMI ID above is Amazon Linux 2026 in us-east-1. Adjust for your region.

### Install Apache

SSH into your instance and run:
```bash
sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
echo "<h1>Hello from EC2</h1>" | sudo tee /var/www/html/index.html
```

Verify it works by visiting `http://<your-ec2-public-ip>` in a browser.

## Running the GitHub Action

1. Go to Settings > Secrets and variables > Actions > Variables
2. Create a variable named `EC2_PUBLIC_IP` with your instance's public IP
3. Push to main or manually trigger the workflow from the Actions tab

The action will curl your instance and verify Apache returns HTTP 200.

## Cleanup

Terminate your instance when done to avoid charges:
```bash
aws ec2 terminate-instances --instance-ids <your-instance-id>
```