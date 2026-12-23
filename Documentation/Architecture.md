# Project Architecture

## Overview

This document explains the basic architecture of the AWS EC2 and Nginx deployment project.

## Architecture Diagram

```text
              USER
                |
                |
          Web Browser
                |
                |
           HTTP Request
                |
                |
          Internet
                |
                |
        AWS Infrastructure
                |
                |
          Security Group
                |
                |
          EC2 Instance
                |
          Ubuntu Server
                |
                |
             Nginx
                |
                |
          Web Content
                |
                |
          HTTP Response
                |
                |
          Web Browser
```

## Component Description

### 1. Amazon EC2

Amazon Elastic Compute Cloud provides virtual servers in the AWS cloud.

An Ubuntu-based EC2 instance is used to host the web server.

### 2. Ubuntu Server

Ubuntu is the operating system running on the EC2 instance.

It provides the environment required to install and manage Nginx.

### 3. Security Group

A Security Group works as a virtual firewall for the EC2 instance.

It controls incoming and outgoing network traffic through configured rules.

### 4. Nginx

Nginx is an open-source web server used to serve web content over HTTP and HTTPS.

### 5. Web Browser

The browser sends HTTP requests to the EC2 instance and displays the website served by Nginx.

## Request Flow

1. A user opens the EC2 public IP address in a browser.
2. The request reaches the AWS network.
3. The Security Group evaluates the incoming traffic.
4. The request reaches the EC2 instance.
5. Nginx processes the HTTP request.
6. The web page is returned to the browser.