# Installing MailCow Mail Server
In this chapter, we'll learn how to install and configure the `MailCow` Mail server in our own Ubuntu server. To proceed further, we need to fulfill our prerequisites to move to the next steps.
So, let's get started.

## Prerequisites
1. **Domain**: You must have a domain so that you can manage your Mail Server by using this domain name. This domain must be `FQDN (Fully Qualified Domain Name)`. You can learn more about FQDN [Here](https://en.wikipedia.org/wiki/Fully_qualified_domain_name)
2. **VM / VPS**: Your server could be a Virtual Machine or a Virtual Private Server. You can install the mail server on one of them. **Note:** Your server must have a static `IP Address` either for VM or for VPS.
3. **Reverse DNS Manageable:** You must have access to the DNS editor of the domain provider to manage Reverse DNS.
4. **System Requirements:** 8GB RAM, 4vCores CPU, 50GB HDD or SSD, and Ubuntu 22.0 as OS.
## Setting Up VM / VPS
Setting up the system includes the installation of a fresh operating system on a VM or VPS. The installation of OS is also pretty simple but
you can find out more on the internet about the installation method if you don't know how to install Ubuntu.
### Securing VPS / VM
The security of a system matters. You must make sure your system is fully secured or not. To secure your system, follow these steps.

Login to your VPS or VM by using the terminal or command prompt in Windows by writing this line of code on it.
```
ssh your-username@your-vps-ip-address
```
A password action will be prompted. You need to specify the password that you have created during the installation of the `OS`.

After logging into your system, you need to open the `root` user to upgrade your system. Run these commands.
```
apt update -y && apt upgrade -y
```
Install the `Sudo` tool to run the commands using sudo. To install it, run this command.
```
apt install sudo -y
```
After installing `sudo`, you need to add the user to the sudo group. To do so, run this command.
```
sudo usermod -aG sudo [your username here]
```
Now you have to log off your `root` user by typing `exit` in the terminal. This will close the root user session and take you to your previous logged-in user.
Now you need to copy your `SSH Public Key` by running this command.
```
ssh-copy-id your-username@your-server-ip-address
```
A password field will be prompted. You can proceed next without providing the password.

Since we have to disable password-based authentication using `SSH`, you can open `ssh_config` to check the password-based authentication by running this command.
```
sudo nano /etc/ssh/sshd_config
```
The above command will open the `nano` editor to edit the config file. Look for the `#PasswordAuthentication yes` entry remove the #tag and change the value of `yes` to `no` like this `PasswordAuthentication no`. Save the file and restart the `sshd` service by running this command.
```
sudo systemctl restart sshd
```
### Preventing Brute Force Attack
To prevent our system from brute force attacks, we need to install a tool `fail2ban`. Which prevents brute force attacks. To install it, run the command down below.
```
sudo apt install fail2ban -y
```
### Enabling Firewall Protection
Now we have to enable firewall protection.
```
sudo apt install ufw -y
```
Disallow `incoming` traffic using the firewall. Run this command to do.
```
sudo ufw default deny incoming
```
Allow default `outgoing` traffic by running this command.
```
sudo ufw default allow outgoing
```
Allow required ports to the firewall by running this command.
```
sudo ufw allow 22,25,80,110,143,443,465,587,993,995,4190/tcp
```
Now we have to enable the firewall. You can enable it by running this command.
```
sudo ufw enable
```
**Now our system is set up and secured.**
### Reverse DNS
Now you have to edit your `DNS` to edit the reverse DNS entry. You can do this by opening the dashboard of your hosting provider.
This is a little task that you have to do with you have the add the name of the machine of your actual server.
### Basic DNS Setup
You have to add the following records in the `DNS` dashboard or Zone Editor of your hosting panel.
1. `A` Record with a specific name like `mail.example.com` and the `value` should be the IP address of your server.
2. `MX` Record with the name `@` and value to the previous record name like `mail.example.com`.
That's it. The basic DNS setup is done.
## Installing MailCow Server
Open the terminal of your machine and SSH into your server. After logging in, you need to switch to the `root` user once again. Install the required tools. Run these commands mentioned below.
```
apt install curl -y
```
Install Docker using this command.
```
curl -sSL https://get.docker.com/ | CHANNEL=stable sh
```
```
systemctl enable --now docker
```
```
curl -L https://github.com/docker/compose/releases/download/$(curl -Ls https://www.servercow.de/docker-compose/latest.php)/docker-compose-$(uname - s)-$(uname -m) > /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```
### Installing Git
Now we have to install git. Run this command to install it.
```
apt install git -y
```
### Downloading MailCow Server
Get MailCow from `Github` using this command.
```
git clone https://github.com/mailcow/mailcow-dockerized
```
Change the directory by using this command `cd /opt/mailcow-dockerized`

Now, run this command to generate `generate_config.sh` file. To do so, run this command.
```
./generate_config.sh
```
This will take information from you like `hostname`, `Timezone` etc. Provide the `hostname` value domain name that you have created for the mail server.

## Installing MailCow Server
This is the main step for the installation of mailcow server. Run these commands to install it.
```
docker-compose pull
```
This will take a few minutes to get and install packages for the Mailcow server.

After installation, you need to start the MailCow server by running this command.
```
docker-compose up -d
```
**That's it! The installation is done. You can now open the URL of the MailCow server and start configuration using UI**
The default `username` is **admin** and `password` is **moohoo**.
## Adding Domain & Finishing DNS Setup
### Adding Domain
You need to add a domain to your mail server. To do so, open the MailCow server by typing the URL of the mail server. Login using the above credentials. Just navigate to `Configuration > Mail Setup`. Here you have to add a new domain. For example, in my case, my mail server is `mail.example.com`. The domain name will be `example.com`.

After entering the required details in the related fields, click on the `Apply Domain & Restart SOGo` button. This will add a new domain to the database. Now click on the added domain's `DNS` button. This will pop up a screen with DNS information. This will show you what configurations you have to do with your `DNS`. Here is a list of configurations that you have to change.
1.   `autodiscover` You have to add this value to your DNS record of `CNAME` `name` = autodiscover.example.com and `value` = mail.example.com.
2.   `autoconfig` You have to add this value to your DNS record of `CNAME` `name` = autoconfig.example.com and `value` = mail.example.com.
3.   `dkim._domainkey` You have to add this value to your DNS record of `TXT` `name` = dkim._domainkey and `value` = **The value provided by the DNS pop-up form**.
4.   Click on the link opposite the `_dmarc`. This will open a new tab. Here you have to fill in values to get data against it. This will return data like this `v=DMARC1;p=none;rua=mailto:dmarc@example.com`. Add this record in DNS with type `TXT`, `name` = _dmarc, value = **The data returned by the form that you have filled. Like above**.
5.   Now click on the link to the SPF record. Copy this `v=spf1 a mx -all` and add another `DNS` record of type `TXT` with `name` = @, `value` = `v=spf1 a mx -all`.

There are three kinds of entries that you have to add for security checks.
1. [DKIM](https://en.wikipedia.org/wiki/DomainKeys_Identified_Mail)
2. [DMARC](https://en.wikipedia.org/wiki/DMARC)
3. [SPF](https://en.wikipedia.org/wiki/Sender_Policy_Framework)

**That's it! The configuration is completed now. You can now add new mailboxes to start sending and receiving emails. Test the server now.**
