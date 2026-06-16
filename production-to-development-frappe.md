# Setting Up Development Environment From Production
In this chapter, we'll cover how you can move your system from production to development. This is pretty simple. Just follow these steps.
1. First you need to go to your `frappe-bench` directory using the command `cd [your bench folder name or directory]`
## Disable Production
Since we're going to develop from production, we need to disable production. To do so, run this command.
```
bench disable-production
```
## Disable Nginx
Nginx is used to serve different sites of `Frappe`. Nginx cannot be used in development because we need to run our bench manually to test and
run the site. To disable Nginx run this command.
```
sudo service nginx stop
```
We also need to stop the `Supervisor` service. Since the supervisor service is responsible for the site activity. Like if we reboot our
system, the supervisor will boot up the sites to serve. Now we have to stop it too. Run this command to stop it.
```
sudo service supervisor stop
```
## Setup Bench Procfile
`Procfile` is a configuration file for `Bench` CLI. Since we're going to move our system from production to development, it is mandatory to 
update the `Procfile` of the bench. Run this command to update it.
```
bench setup procfile
```
Now this is the last step to enable the system configuration to set `developer_mode = 1`. Run this command to edit the configuration of the site.
```
bench set-config -g developer_mode 1
```
**That's it! Now you can run your bench by running this command** `bench start` **to start developing system.**
