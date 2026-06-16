# How to configure a PHP project on VPS and NGINX

This tutorial will teach you how to set up a PHP project on VPS using NGINX. You will go through step by step for the installation and configuration of the project.

## Installation
Before installing any PHP project, you must set up your NGINX to run your PHP application.

**Note:** _In our case, we'll work on project_ **EspoCRM** _. All configurations will be according to this application. For the backend, we'll use _`MariaDB`_ as the primary database._

Before proceeding further, we have to install tools to work a `php` project correctly. Run the following command.
```
sudo apt-get install php-fpm php-mysql php-json php-gd php-curl php-mbstring php-xml php-ldap
```
These are the required PHP extensions that we have to install.
Now, it is time to install `NGINX`. To install NGINX, run this command.
```bash
sudo apt-get install nginx
```
This will install `NGINX`, a high-speed web server and proxy server. You can learn more about it [here.](https://nginx.org/en/docs/)

Since we're using `MariaDB` as the backend database, we will install and configure it before using it. To install MariaDB, run this command.
```bash
sudo apt-get install mariadb-server
```
The command mentioned above will install the MariaDB server. Now it's time to configure MariaDB. Run this command.
```bash
sudo mysql_secure_installation
```
This step will guide you about the user creation, changing passwords, etc.

After configuring `MariaDB`, we will create a user and database related to our application. To do so, run these commands.
```SQL
CREATE DATABASE your_database_name;
CREATE USER 'your_username'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON your_database.* TO 'your_username'@'localhost';
FLUSH PRIVILEGES;

```
Now, the database is configured. It's time to download and install your application. Download your application.

Create a new folder inside the `www` directory. Run this command.
```bash
mkdir /var/www/your_app_folder_or_name
```
Now, If the downloaded file is a zipped file, you need to extract it inside the directory you created using the above command. Otherwise, you can skip and move your application files to the above directory you created.

Now, it's time to configure `NGINX`. Run this command to create a new file to edit the server block for nginx.
```bash
sudo nano /etc/nginx/sites-available/your_app_name
```
This will open an editing terminal for you to edit that file. You have to copy and paste the text mentioned below.
```
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name localhost; # domain name
    root /var/www/html/espocrm;
    
    index index.php;
    
    location / {
        try_files $uri $uri/ /index.php?$args;
    }
    
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
    }
    
    location ~ /\.ht {
        deny all;
    }
}

```
This is the default template for nginx. For **EspoCRM**, you have to use this template.
```bash
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name localhost; # domain name

    charset utf-8;
    index index.html index.php;

    client_max_body_size 50M;

    keepalive_timeout 300;
    types_hash_max_size 2048;

    server_tokens off;
    fastcgi_send_timeout 300;
    fastcgi_read_timeout 300;

    gzip on;
    gzip_types text/plain text/css text/javascript application/javascript application/json;
    gzip_min_length 1000;
    gzip_comp_level 9;

    root /path-to-espo/public; # path to public dir

    location /client {
        root /path-to-espo; # path to espocrm root dir
        autoindex off;

        location ~* ^.+.(js|css|png|jpg|svg|svgz|jpeg|gif|ico|tpl)$ {
            access_log off;
            expires max;
        }
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
        include fastcgi_params;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param QUERY_STRING $query_string;
    }

    location /api/v1/ {
        if (!-e $request_filename){
            rewrite ^/api/v1/(.*)$ /api/v1/index.php last; break;
        }
    }

    location /portal/ {
        try_files $uri $uri/ /portal/index.php?$query_string;
    }

    location /api/v1/portal-access {
        if (!-e $request_filename){
            rewrite ^/api/v1/(.*)$ /api/v1/portal-access/index.php last; break;
        }
    }

    location ~ /(\.htaccess|\web.config|\.git) {
        deny all;
    }
}
```
Replace `localhost` with your hostname or URL, `/path-to-espo/public` directory to your app directory as we created `/var/www/` earlier, and change the version of PHP in `fastcgi_pass unix:/var/run/php/php7.4-fpm.sock` with required.

After editing your server block, run this command to make your configuration accessible to `NGINX`.
```bash
sudo ln -s /etc/nginx/sites-available/your_app_name /etc/nginx/sites-enabled/
```
Replace `your_app_name` with the file name you created earlier.

Now, it's time to test your configuration file. Run this command to test your configuration.
```bash
sudo nginx -t
```
This will confirm that your `NGINX` file is OK.

Now, reload your `NGINX` server using this command.
```bash
sudo systemctl reload nginx
```
**That's it! Everything is now setup. You can access your application using the domain that you have specified for this application in NGINX configuration block.**
