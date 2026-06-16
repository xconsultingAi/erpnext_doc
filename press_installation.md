# Installation Setup of the Frappe Press
In this tutorial, we'll learn how to install frappe press on our local machine and in production. So stay with us throughout the journey.

## Setting up Servers
Initially, you have to set up 3 servers for yourself using any server provider, such as **Digital Ocean**, **AWS**, or **Hetzner**.
These servers are:
- **F1**: This is an application server for the Frappe Application.
- **M1**: This is a MariaDB server for databases.
- **N1**: This is an NGINX server which is a proxy server.
**Note:** You have to copy all the private and public IPs that will be used in the future.
## Prerequisites
The following software should be installed on your machine to install a frappe press or work correctly.
- **Docker:** Latest version of docker with sudo access
- **Certbot:** Latest version of the certbot
- **dns-route53** Plugin for certbot. Run this command `pip3 install certbot-dns-route53`

