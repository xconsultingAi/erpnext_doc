# Installing Frappe Framework (Version 16)
In this document, we're going to install Frappe Framework on `Ubuntu 24.04`.
## Installing Updates
Before we start the installation, we need to update our system so we can install fresh packages for the Frappe framework.

To download updates, run the following commands.
```
sudo apt-get update -y
```
After downloading, run this command to install updates.
```
sudo apt-get upgrade -y
```
## Add User
Before proceeding, we need to add a user for the Frappe framework to work as the development environment. To create a new user, run this command.
```
sudo adduser [your username here]
```
Replace `[your username here]` with the actual name that you want to create. This could be any, like in my case, `erp`.

This will take a while to get information about the user like passwords and name, etc.

After creating a user, you need to allow permissions to that user. To do so, run the command below.

```
usermod -aG sudo [your username here]
```

Replace `[your username here]` with the actual name that you have used to create a new user.

Change the user from your terminal by running this command.
```
su [your username here]
```
Replace `[your username here]` with the actual name that you have used to create a new user.

Navigate to the home directory by running this command: `cd /home/[your username here]`.

## Installing Packages
Since Python runs on the `interpreter`, we need to download & install the Python Packages for our framework. To download it, run these commands.

Install `git`, `redis`, and `mariadb`.
```
sudo apt install git redis-server nginx libmariadb-dev mariadb-server mariadb-client pkg-config
```
## Installing LibFont

```
sudo apt install xvfb libfontconfig
```

```
sudo apt install -y build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev libffi-dev liblzma-dev tk-dev uuid-dev wget
```

Download and install the wkhtmltopdf package from <https://wkhtmltopdf.org/downloads.html>, then run this command to install the package.

```
sudo dpkg -i wkhtmltox_file.deb
```

## Configuring MariaDB
We need to configure `MariaDB` by creating users & updating `root` passwords. To do so, run this command. This will get information from you in steps.
```
sudo mysql_secure_installation
```
## Editing MariaDB Config File
Now, it's time to edit the configuration file of the `MariaDB` server that you installed earlier. Open your favorite editor and run this command.
```
sudo nano /etc/mysql/my.cnf
```
Put the following lines in your config file `/etc/mysql/my.cnf`.
```
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
[mysql]
default-character-set = utf8mb4
```
Now, restart `MariaDB` by running this command.
```
sudo service mysql restart
```

## Installing NVM & Node
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```
```
nvm install 24
```
## Installing Yarn
`Yarn` is also a package manager CLI tool. You also need to install this tool because the Frappe framework also uses this tool to manage packages.
```
sudo npm install -g yarn
```
# Install uv and python
```
curl -LsSf https://astral.sh/uv/install.sh | sh
```
After UV is installed, you may have to close your terminal and open another tab/window, or source your shell's rc file (example: ~/.bashrc or ~/.zshrc. Then run the following command to install Python.
```
uv python install 3.14 --default
```
# Installing Frappe Bench
Now, this is our main step for installing `Frappe-Bench`. Frappe Bench is also a CLI tool to manage the frappe framework with frappe sites and apps. This tool is used to build apps, create sites, migrate, and other operations in Frappe. To install `Frappe Bench`, we will use the `pip` package manager to install the `Frappe Bench` package. To install it, run the following command below.
```
uv tool install frappe-bench
```
Now, it's time to initialize our `frappe-bench` directory for the frappe framework. This will take a little bit more time than others. Run the following commands.
```
bench init --frappe-branch version-16 frappe-bench
```
**Note:** You can change the Frappe version by changing the `version-16` to any other.
```
cd frappe-bench
```
Change the permission of the directory by running this command. **Note:** You must be inside the `frappe-bench` directory to run this command.
```
sudo chmod -R o+rx /home/[your username here]
```
Replace `[your username here]` with the user that you created earlier during the installation of the Frappe Bench.
## Creating New Site
Since the bench supports multitenancy, you can create multiple sites on it. These sites can be accessed either by `PORT` or using `DNS`. Run the following command to create a new site.
```
bench new-site [your site name here]
```
You can replace `[your site name here]` with your site name like `mysite.com`.
## Getting Apps
**Note:** From Version 14 and above, ERPNext becomes a monolith. So if we need to install every domain of ERPNext, we need to install every single app from Frappe's official `Github` account. Run the following commands to get apps.
```
bench get-app payments
```
```
bench get-app --branch version-16 erpnext
```
**Note:** You need to get the same version of ERPNext as the Framework installed. In our case, we've installed `v16`, so we need to install `ERPNext-v16`. Otherwise, you can install other versions of ERPNext based on the version of Frappe Framework that you have installed.
```
bench get-app education
```
```
bench get-app hrms --branch version-16
```
Now, you have to install these apps on the required site. In my case, I'll install it on my site.
```
bench --site example.com install-app erpnext
```
```
bench --site example.com install-app hrms
```
```
bench --site example.com install-app payments
```
**That's it! Your installation is done. Now you can test your site by running this command.**
```
bench start
```
**Note:** If you see nothing when you go to the browser and type the URL of your site, you have to set your site as the default site to run. To do so, run the command below.
```
bench use [your site name]
```

# Setting Up Frappe Bench Production
The default installation of `Frappe Bench` is in development mode. The development mode is not suitable for the production environment. Frappe uses the `WSGI` server for its production setup.
So, we need to upgrade our `frappe-bench` to Production during deployment. Let's take a look at how we can upgrade it in production.

## Changing DNS Settings
`Frappe-Bench` supports multitenancy. There are two types of multitenancy.
1. Port Base
2. DNS Base
### 1. Port Base
Port base tenancy means you can access your site using the port. For example, I have created a site by running this command `bench new-site example.com`. This site by default set to port 80.
If I need to access this site, I need to open my browser and type in the URL bar `http://127.0.0.1` or `http://localhost`. This URL will access that site which is configured to port 80.

On the other hand, I created a new site using the command `bench new-site another.example.com`. This site is set to port `8002`. This means that if I need to access this site then I have to
write the following URL on the browse. `http://127.0.0.1:8002` or `http://localhost:8002`.

### 2. DNS Base
DNS base tenancy supports URL mapping. Let's take a look at what is URL mapping.

URL mapping is the process of creating a site in the `frappe-bench` with the same name as your domain name. For Example, I have a domain `example.com`. I have created a new site in `frappe-bench` by using the command `bench new-site example.com`. As you can see, my domain name is the same as my site name in `frappe-bench`. 

This means when I set up the `frappe-bench` to DNS base tenancy and type the URL `example.com` in my browser's URL box, this domain will find the related domain name site from the server of `frappe-bench`.

## Enabling DNS Tenancy
To enable DNS base tenancy, run the following commands down below.
```
bench config dns_multitenant on
```
DNS multitenancy is now `ON`. Now you have to set up Nginx. Run this command to set up Nginx. 
```
bench setup nginx
```
Now reload the Nginx Service by running this command.
```
sudo service nginx reload
```
## Setting Up Production
Enable Scheduler for the specific site. Run this command to enable the scheduler.
```
bench --site [your site here] enable-scheduler
```
Set the Maintenance mode `Off` for that site.
```
bench --site [your site here] set-maintenance-mode off
```
Run this command for the production user
```shell
bench setup procfile
```
```shell
source env/bin/activate
```
Install Ansible
```shell
pip3 install ansible
```
Install honcho for manager
```shell
pip install honcho
```
```shell
bench setup env --python PATH="$PATH"
```
```shell
sudo -E env PATH="$PATH" bench setup sudoers $(whoami)
```
```shell
sudo -E env PATH="$PATH" bench setup production [your username]
```
```shell
sudo systemctl reload nginx
```
```shell
bench setup nginx
```
```shell
sudo supervisorctl restart all
```
```shell
sudo -E env PATH="$PATH" bench setup production [your username]
```
```shell
sudo systemctl reload nginx
```
## Certbot SSL
```
sudo certbot --nginx
```
**That's it. Your bench is now running in production mode.**
