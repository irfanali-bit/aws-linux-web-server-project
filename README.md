AWS Linux Web Server Deployment & Troubleshooting

Project Overview

I created an Ubuntu web server on AWS EC2 and hosted a website using Nginx.

I also practised Linux commands, networking, server monitoring, security and troubleshooting.

AWS Services Used

- Amazon EC2
- Amazon VPC
- Public Subnet
- Internet Gateway
- Route Table
- Security Group

Practical Work Completed

1. Server Setup

- Created an Ubuntu EC2 instance.
- Installed Nginx.
- Started and enabled the Nginx service.
- Hosted a simple HTML webpage.

2. Networking

- Checked IP addresses using "ip -br addr".
- Checked routing using "ip route".
- Tested connectivity using "ping".
- Checked DNS using "nslookup".
- Checked network path using "traceroute".
- Checked HTTP response using "curl".

3. Linux Administration

- Practised file permissions using "chmod".
- Changed file ownership using "chown".
- Checked CPU and processes using "top".
- Checked memory using "free -h".
- Checked disk space using "df -h".

4. Nginx Troubleshooting

- Checked Nginx service status.
- Checked port 80 using "ss".
- Tested Nginx configuration using "nginx -t".
- Checked access and error logs.
- Stopped and restarted Nginx.
- Verified the website using "curl".

5. Security

- Configured SSH and HTTP inbound rules.
- Restricted SSH access using the EC2 Instance Connect prefix list.
- Allowed HTTP traffic on port 80.

Result

Successfully hosted a website on an AWS Ubuntu EC2 instance and practised basic Linux and networking troubleshooting.

Learning Outcome

Improved my practical understanding of AWS EC2, Linux administration, networking, Nginx and basic server security.




## Project Screenshots

### Nginx Service Status
![Nginx Status](screenshots/nginx-status.png)

### Website HTTP Response
![HTTP 200 OK](screenshots/curl-200.png)

### Server Disk Usage
![Disk Usage](screenshots/df-h.png)
