# Nginx Load Balancer with SSL/TLS Configuration

## Project Overview
This project demonstrates the implementation of a highly available web solution using Nginx as a load balancer with secured HTTPS connections through SSL/TLS certificates. The setup includes automatic certificate renewal and proper domain configuration.

## Architecture
- **Load Balancer**: Nginx running on Ubuntu Server
- **Web Servers**: Multiple backend servers (Web1, Web2)
- **Domain**: briancheruiyot.publicvm.com
- **SSL/TLS**: Let's Encrypt certificates with auto-renewal
- **Infrastructure**: AWS EC2 with Elastic IP

## Implementation Steps

### 1. Infrastructure Setup

#### Elastic IP Configuration
Allocated and associated a static Elastic IP (`13.62.238.168`) to ensure consistent public IP address for the load balancer.

![Elastic IP Configuration](./screenshots/elastic-ip-associated.png)

#### DNS Configuration
Configured A records to point the domain `briancheruiyot.publicvm.com` to the Elastic IP address.

![DNS Records](./screenshots/DNS_Records_briancheruiyot.publicvm.com.png)

### 2. Nginx Load Balancer Setup

#### Service Installation and Status
Installed and configured Nginx as a load balancer, with the service running successfully.

![Nginx Running](./screenshots/nginx-running.png)

#### Load Balancer Configuration
Configured Nginx with upstream server definitions and proper proxy settings for load balancing between backend web servers.

![Nginx Configuration](./screenshots/nginx-configuration-file.png)

#### Local DNS Resolution
Updated `/etc/hosts` file for local DNS resolution of backend web servers.

![Hosts File](./screenshots/hosts-file-configuration.png)

### 3. SSL/TLS Certificate Setup

#### Prerequisite Service
Verified snapd service was running properly before Certbot installation.

![Snapd Service](./screenshots/snapd-service-running.png)

#### Certificate Installation
Successfully installed Certbot and obtained SSL/TLS certificates from Let's Encrypt for the domain.

![Certbot Installation](./screenshots/certbot-installation-success.png)

#### HTTPS Verification
Confirmed HTTPS is working with valid SSL certificate and padlock icon in browser.

![HTTPS Working](./screenshots/https-working-padlock.png)

### 4. Automation and Maintenance

#### Certificate Renewal
Tested certificate renewal process in dry-run mode to ensure automatic renewal will work.

![Certbot Renewal](./screenshots/certbot-renewal-success.png)

#### Cron Job Configuration
Set up automated cron job for periodic SSL certificate renewal to maintain continuous HTTPS service.

![Cron Job](./screenshots/cron-job-configured.png)

### 5. Application Verification

#### Website Access
Confirmed the web application is accessible through the load balancer with proper login interface.

![Website Login](./screenshots/website-login-page-before.png)

## Technical Specifications

### Load Balancing Method
- **Algorithm**: Weighted Round Robin
- **Backend Servers**: Web1 and Web2 with equal weight distribution
- **Health Checks**: Implicit through connection attempts

### SSL/TLS Configuration
- **Certificate Authority**: Let's Encrypt
- **Certificate Type**: Domain Validated (DV)
- **Validity Period**: 90 days
- **Auto-Renewal**: Every 12 hours via cron job

### Security Features
- HTTP to HTTPS automatic redirect
- Secure headers configuration
- TLS protocol enforcement
- Regular certificate updates

## Conclusion

This implementation successfully demonstrates a production-ready load balancing solution with proper SSL/TLS security and automated certificate management. The setup ensures high availability, security, and maintainability for web applications.