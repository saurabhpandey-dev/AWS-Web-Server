# Troubleshooting Guide

This document contains common issues that may occur during AWS EC2 and Nginx deployment.

## 1. Website Not Opening

**Possible Reasons:**
- HTTP port 80 is not allowed.
- Nginx service is not running.
- Incorrect public IP address.
- EC2 instance is stopped.

**Solutions:**

Check Nginx status:

```bash
sudo systemctl status nginx
```

Restart Nginx:

```bash
sudo systemctl restart nginx
```

Check the Security Group inbound rules and ensure HTTP port 80 is allowed.

## 2. Nginx Installation Issues

Update the package repository:

```bash
sudo apt update
```

Try installing Nginx again:

```bash
sudo apt install nginx -y
```

## 3. Nginx Service Not Running

Start Nginx:

```bash
sudo systemctl start nginx
```

Enable Nginx at startup:

```bash
sudo systemctl enable nginx
```

Verify the service:

```bash
sudo systemctl status nginx
```

## 4. Understanding Security Group Issues

If a website cannot be accessed externally, check:

- Whether HTTP port 80 is allowed.
- Whether the EC2 instance is running.
- Whether the correct public IP is being used.
- Whether the Nginx service is active.

## Conclusion

Troubleshooting is an important part of cloud infrastructure management. Understanding these basic checks helps identify common deployment and connectivity problems.