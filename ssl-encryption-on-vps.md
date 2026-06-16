# Adding SSL on Frappe Site on VPS Using Certbot
Installing an SSL certificate on your VPS with Certbot using Python. We will use **Certbot** for SSL encryption and here are the following steps that we'll cover during the installation of Certbot
## Step 1 - Prepare the VPS
Before installing the SSL, make sure that your VPS:

1. Has a web server running (eg. Apache, NGINX, etc.)
1. The website hosted on your VPS is set up to be opened by entering the domain name on the address bar – not the IP
1. The domain is fully propagated and pointing to your VPS child nameservers. Installing an SSL with Certbot while the domain is still propagating will create a self-signed certificate, which may cause errors when accessing your website
## Step 2 - Install Dependencies
Certbot recommends using `snapd` for installation. Since `snapd` is not supported on Hostinger Linux-based VPS, you can use Python by installing it first on your server.
To start the process, connect to your VPS using SSH. Next, install the required dependencies (Python 3.6+, venv, and Augeas) according to your OS:
For APT-based distributions (such as Debian or Ubuntu), run the following:
```
sudo apt update
```

And then run this:

```
sudo apt install python3 python3-venv libaugeas0
```
## Step 3 - Install Certbot
To prevent any conflicts with previous versions, **remove any Certbot packages** already installed before installing the newest version. You can use your package manager (apt, dnf, yum, etc.) for this.

Once it's ready, run the following to set up a **Python Virtual Environment**:

```
sudo python3 -m venv /opt/certbot/
```
```
sudo /opt/certbot/bin/pip install --upgrade pip
```

To install **Certbot**, Run following command for **Nginx**:

```
sudo /opt/certbot/bin/pip install certbot certbot-nginx
```

For Apache Server run this:
```
sudo /opt/certbot/bin/pip install certbot certbot-apache
```

Next, create a **Symbolic Link** so that Certbot can be executed from any path:

```
sudo ln -s /opt/certbot/bin/certbot /usr/bin/certbot
```

**Install and activate SSL** for your websites and have Certbot do all the configurations by executing the following command for Apache:
```
sudo certbot --apache
```

For **Nginx**
```
sudo certbot --nginx
```

### NOTE:
To obtain only the certificates and configure the SSL manually, append `certonly` after certbot and before `--apache` or `--nginx`.

Since the SSL is active for 90 days, it is recommended to set up automatic renewal. You can do so by running the following:

```
echo "0 0,12 * * * root /opt/certbot/bin/python -c 'import random; import time; time.sleep(random.random() * 3600)' && sudo certbot renew -q" | sudo tee -a /etc/crontab > /dev/null
```
