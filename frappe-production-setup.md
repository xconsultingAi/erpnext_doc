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
```
sudo bench setup production [your username here]
```
**Note:** `[your username here]` will be the user name that you created first during the installation of `Frappe Bench`
```
bench setup nginx
```
```
sudo supervisorctl restart all
```
```
sudo bench setup production [your username here]
```
**That's it. Your bench is now running in production mode.**
