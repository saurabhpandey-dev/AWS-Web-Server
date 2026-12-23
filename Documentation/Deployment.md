# Deployment Documentation

## Step 1: Create an EC2 Instance

1. Log in to the AWS Management Console.
2. Navigate to the EC2 dashboard.
3. Select Launch Instance.
4. Enter an instance name.
5. Select Ubuntu Server as the AMI.
6. Choose an appropriate instance type.
7. Configure or create a key pair if required.
8. Configure the network settings.
9. Launch the instance.

## Step 2: Security Group Configuration

A Security Group controls network access to the EC2 instance.

For this project, the following inbound rules are relevant:

| Type | Port | Purpose |
|---|---|---|
| SSH | 22 | Remote server access |
| HTTP | 80 | Website access |
| HTTPS | 443 | Secure website access |

Note: SSH remote access is not yet demonstrated in the current project.

For security, SSH access should be restricted to the administrator's IP address.

## Step 3: Nginx Installation

Connect to the Ubuntu server using an available management method.

Update the package list:

```bash
sudo apt update
```

Install Nginx:

```bash
sudo apt install nginx -y
```

Check Nginx service status:

```bash
sudo systemctl status nginx
```

## Step 4: Verify Nginx

Check whether Nginx is running:

```bash
sudo systemctl is-active nginx
```

Expected output:

```text
active
```

## Step 5: Access the Website

1. Open the AWS EC2 dashboard.
2. Select the running instance.
3. Copy its Public IPv4 address.
4. Open a web browser.
5. Enter the following address:

```text
http://EC2_PUBLIC_IP
```

If Nginx is running and HTTP traffic is allowed, the Nginx welcome page should appear.

## Step 6: SSH Remote Access (Additional Exercise)

SSH access is not part of the current recorded demonstration.

The following command can be used for a future SSH exercise:

```bash
ssh -i your-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

The private key must have appropriate file permissions, and port 22 must be accessible from the connecting IP.

## Deployment Status

- EC2 instance creation
- Ubuntu Server setup
- Security Group configuration
- Nginx installation
- Website accessibility verification
- SSH remote access demonstration