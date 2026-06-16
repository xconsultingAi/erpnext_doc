# Installing & Configuring RClone for Google Drive
In this chapter, we'll learn how to install and configure Rclone in Ubuntu 22.0. `RClone` is a `CLI` tool used to sync, copy, manage, and migrate files on cloud storage or remote servers.
## Prerequisites
Before we start we need the following requirements to be fulfilled.
- *Unix Operating System like `Ubuntu` 22.0
- `Root` access on both servers.
Let's begin with our first command.
```
sudo apt install rclone -y
```
After installing Rclone, verify the Rclone version with the following command:
```
rclone --version
```
Sample output will be:
```
rclone v1.53.3-DEV
- os/arch: linux/amd64
- go version: go1.18.1
```
Run the following command to see all options available with Rclone:
```
rclone --help
```
## Configure RClone
First, you will need to configure Rclone to define a storage provider or remote SSH server. In this section, we will configure Rclone to use a remote SSH server as a backup server.

Run the following command to start the `RClone` configuration.
```
rclone config
```
This will guide you through an interactive setup process:
```
No remotes found, make a new one?
n) New remote
r) Rename remote
c) Copy remote
s) Set configuration password
q) Quit config
n/r/c/s/q> n
name> remote
Type of storage to configure.
Choose a number from below, or type in your value
[snip]
XX / Google Drive
   \ "drive"
[snip]
Storage> drive
Google Application Client ID - leave blank normally.
client_id>
Google Application Client Secret - leave blank normally.
client_secret>
The scope that RClone should use when requesting access from the drive.
Choose a number from below, or type in your value
 1 / Full access to all files, excluding Application Data Folder.
   \ "drive"
 2 / Read-only access to file metadata and file contents.
   \ "drive.readonly"
   / Access to files created by RClone only.
 3 | These are visible on the drive website.
   | File authorization is revoked when the user deauthorizes the app.
   \ "drive.file"
   / Allows read and write access to the Application Data folder.
 4 | This is not visible on the drive website.
   \ "drive.appfolder"
   / Allows read-only access to file metadata but
 5 | does not allow any access to read or download file content.
   \ "drive.metadata.readonly"
scope> 1
Service Account Credentials JSON file path - needed only if you want to use SA instead of interactive login.
service_account_file>
Remote config
Use a web browser to automatically authenticate RClone with a remote.
 * Say Y if the machine running RClone has a web browser you can use
 * Say N if running RClone on a (remote) machine without web browser access
If not sure try Y. If Y failed, try N.
y) Yes
n) No
y/n> y
If your browser doesn't open automatically go to the following link: http://127.0.0.1:53682/auth
Log in and authorize RClone for access
Waiting for code...
Got code
Configure this as a Shared Drive (Team Drive).
y) Yes
n) No
y/n> n
--------------------
[remote]
client_id = 
client_secret = 
scope = drive
root_folder_id = 
service_account_file =
token = {"access_token":"XXX","token_type":"Bearer","refresh_token":"XXX","expiry":"2014-03-16T13:57:58.955387075Z"}
--------------------
y) Yes this is OK
e) Edit this remote
d) Delete this remote
y/e/d> y
```
As you can see there is a URL like `127.0.0.1:53682`. This link is running on the live or local server where you have installed RClone. Since you cannot access `127.0.0.1:53682` directly. You can do something by using `Putty`.

Putty is an application that is used to communicate with remote servers using SSH or any other tunnels. You need to configure your SSH connection using `Putty` to your server where RClone is installed. Here is an instruction about configuration below.
![First Configuration of Putty](https://github.com/HumansMetaTech/server-docs/blob/main/putty1.jpg)
![Second Configuration of Putty](https://github.com/HumansMetaTech/server-docs/blob/main/putty2.jpg)

**Now you can access** `127.0.0.1:53682` **on your browser**
