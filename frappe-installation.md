# Installing Frappe Framework
In this document, we're going to install Frappe Framework on `Ubuntu 22.0`.
## Installing Updates
Before we start the installation, we need to update our system so we can install fresh packages for the frappe framework.

To download updates, run the following commands.
```
sudo apt-get update -y
```
After downloading, run this command to install updates.
```
sudo apt-get upgrade -y
```
## Add User
Before proceeding next, we need to add a user for the frappe framework to work as the development environment. To create a new user, run this command.
```
sudo adduser [your username here]
```
Replace `[your username here]` with the actual name that you want to create. This could be any like in my case `erp`.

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

Navigate to the home directory by running this command `cd /home/[your username here]`
## Installing GIT
Git is an open-source version control application that is used by developers to track code changes. Since frappe apps are developed and installed using `git`, it is mandatory to install git first. To install git, run the following commands.
```
sudo apt-get install git
```
## Installing Python Environment and Packages
Since Python runs on the `interpreter`, we need to download & install `Python Environment` for our framework. To download it, run these commands.
```
sudo apt-get install python3-dev python3.10-dev python3-setuptools python3-pip python3-distutils
```
Now it's time to install `Python Environment`. Just run these commands.
```
sudo apt-get install python3.10-venv
```
**Note:** If you are using `Python3.10` then you have to run above command. If you are using `Python3.8` then you have to run this command `sudo apt-get install python3.8-venv`

Install the required software for the frappe framework by running this command.
```
sudo apt-get install software-properties-common
```
## Installing MariaDB Server
The frappe framework supports only `MariaDB` and `Postgres`. In this case, we're going to use `MariaDB`
```
sudo apt install mariadb-server mariadb-client
```
## Installing Redis Server
Redis is an open-source in-memory storage, used as a distributed, in-memory key-value database, cache, and message broker, with optional durability. Install `Redis Server` using commands mentioned below.
```
sudo apt-get install redis-server
```
## Installing LibFont & WkHtmlToPdf
Frappe uses the `WkHtmlToPdf` package to generate pdf's from HTML sources.
```
sudo apt-get install xvfb libfontconfig wkhtmltopdf
```
## Installing MySQL Client
Install MySQL client to work with `MariaDB` using Terminal. Run the following commands to install MySQL client.
```
sudo apt-get install libmysqlclient-dev
```
## Installing NGINX
Nginx is a web server that can also be used as a reverse proxy, load balancer, mail proxy, and HTTP cache. Frappe uses `Nginx` for hosting `multitenant` sites.
```
sudo apt install nginx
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
Put the following lines in your config file `/etc/mysql/my.cnf`
```
[mysqld] character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
[mysql]
default-character-set = utf8mb4
```
Now, restart `MariaDB` by running this command.
```
sudo service mysql restart
```
## Installing Curl
CURL is a computer software project providing a library and command-line tool for transferring data using various network protocols.
```
sudo apt install curl
```
```
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
```
## Installing Node & NPM
```
sudo apt-get install -y nodejs
```
```
sudo apt-get install npm
```
## Installing Yarn
`Yarn` is also a package manager CLI tool. You also need to install this tool because the Frappe framework also uses this tool to manage packages.
```
sudo npm install -g yarn
```
# Installing Frappe Bench
Now, this is our main step for installing `Frappe-Bench`. Frappe Bench is also a CLI tool to manage the frappe framework with frappe sites and apps. This tool is used to build apps, create sites, migrate, and other operations in Frappe. To install `Frappe Bench`, we will use the `pip` package manager to install the `Frappe Bench` package. To install it, run the following command below.
```
sudo pip3 install frappe-bench
```
Now, it's time to initialize our `frappe-bench` directory for the frappe framework. This will take a little bit more time than others. Run the following commands.
```
bench init --frappe-branch version-14 frappe-bench
```
**Note:** You can change the Frappe version by changing the `version-14` to any other.
```
cd frappe-bench
```
Change the permission of the directory by running this command. **Note:** You must be inside the `frappe-bench` directory to run this command.
```
chmod -R o+rx /home/[your username here]
```
Replace `[your username here]` with the user that you created earlier during the installation of the frappe bench.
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
bench get-app --branch version-14 erpnext
```
**Note:** You need to get the same version of ERPNext as the Framework installed. In our case, we've installed `v14` so we need to install `ERPNext-v14`. Otherwise, you can install other versions of ERPNext based on the version of Frappe Framework that you have installed.
```
bench get-app education
```
```
bench get-app hrms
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
