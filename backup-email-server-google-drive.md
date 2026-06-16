# Creating Automated Backup of MailCow Server & Uploading to Google Drive
In this tutorial, we'll learn how to set up an automated backup of a mail server e.g. `MailCow` & upload it on `Google Drive` with Cron Job.

In this tutorial, we'll create and set up `Shell` scripts and manage them in Cron Job using `Crontab`.

## Step 1.
First, we need to create a file with the extension `.sh`. This file is a `Shell` script file which is executed in the terminal. You need to 
name it `backup_and_upload.sh`. To create a new file just open the `path to mail cow /mailcow-dockerized/helper-scripts` directory and run
this command.
```
sudo touch backup_and_upload.sh
```
This command will create a file with the name `backup_and_upload.sh`. This is an empty file. You need to add new script data in this file.
Open the file using this command in any of your editors. Like `nano`, and `vim`. I'll use `nano`.
```
sudo nano backup_and_upload.sh
```
This command will open `sh` file in terminal. Now copy the script commands down below and paste these commands to terminal where you have
opened `sh` file.
```
#!/bin/bash

# Constants
DEFAULT_BACKUP_DIR="/mailcow-backups"
MAX_BACKUPS=3
REMOTE_DRIVE_FOLDER="{GoogleDrive}:MailCowBackups"

# Set backup location (use default if not provided)
BACKUP_DIR=${1:-${DEFAULT_BACKUP_DIR}}

# Run MailCow backup
sudo ./backup_and_restore.sh backup all

# Rotate backups
backup_count=$(ls -1 ${BACKUP_DIR} | grep -c 'mailcow-.*')
if [ ${backup_count} -gt ${MAX_BACKUPS} ]; then
    # Remove the oldest backup
    oldest_backup=$(ls -1t ${BACKUP_DIR} | tail -1)
    sudo rm -rf ${BACKUP_DIR}/${oldest_backup}
    if rclone ls ${REMOTE_DRIVE_FOLDER}/${oldest_backup}; then
        # Delete the corresponding backup folder from Google Drive
        rclone delete ${REMOTE_DRIVE_FOLDER}/${oldest_backup}
    fi
fi

# Upload to Google Drive using RClone
RClone copy ${BACKUP_DIR} ${REMOTE_DRIVE_FOLDER}
```
Replace `{GoogleDrive}` with the remote drive name that you have created using `RClone`. If you did not setup your `RClone` or configured it, [Click Here](https://github.com/HumansMetaTech/server-docs/blob/main/installing-and-configuration-rclone.md) to set up `RClone`.
# Step 2.
There is another file `backup_and_restore.sh` exists in the current folder. Open this file using an editor of your choice. This file is responsible for creating a backup of our mail server. We've used it inside of our custom file `backup_and_upload.sh`.

Now open the `backup_and_restore.sh` file to change its configurations and type these commands in this file.
```
DEFAULT_BACKUP_LOCATION="/mailcow-backups"
BACKUP_LOCATION="${MAILCOW_BACKUP_LOCATION:-$DEFAULT_BACKUP_LOCATION}"
```
Just add the above lines of code in `backup_and_restore.sh` just below the `DEBIAN_DOCKER_IMAGE="mailcow/backup:latest` line.

**That's it! If you run this file** `backup_and_upload.sh` **Using this command** `./backup_and_upload.sh`, this will take a backup of your MailCow server and upload it to Google Drive.

**Note:** This file will create 3 Backups of the server. From time to time if you create a new backup, it will delete the last oldest backup file against the new backup file from local as well as from `Google Drive`.

## Step 3.
Now we'll set up a `Crontab` background job to work this file to create backups and uploads in the timeframe that we'll set up for this.
Let's take a look at how we'll set up these tasks.

Open the `Crontab` file using this command.
```
crontab -e
```
This will open the file where you will find other jobs included already. Now add the following line in this file.
```
0 2 * * * /path/to/mailcow-dockerized/helper-scripts/backup_and_upload.sh
```

## Last Step
Now the last one, you need to permit to `backup_and_upload.sh` file to be executed by `Crontab`. To do so, run the following command
down below.
```
chmod +x /path/to/mailcow-dockerized/helper-scripts/backup_and_upload.sh
```
**Note:** Make sure you have changed the actual path to the `backup_and_upload.sh` file. And this `Crontab` job is set to take backup every **Sunday** to run and take backup. You can change this time frame in the `Contab` job as you want.

This is the overview of how the `Crontab` job time frameworks.
```
0 2 * * * your/script
```
You can see above the `Crontab` job. `0 2 * * *` is the pattern of the time frame. Below is mentioned, how time is calculated.
```
Minute (0 - 59) Hour (0 - 23) Day of month (1 - 31) Month (1 - 12) Day of week (0 - 6) (Sunday to Saturday)
```
For example, the cron schedule `0 2 * * *` means the backup will run at 2:00 AM every day.
