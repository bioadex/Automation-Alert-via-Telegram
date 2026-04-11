# Automation-Services-Alert-via-Telegram
After Server is Successful Update, Upgrade , Reboot or When there is Failure get Alert via Telegram  

In this project i will explain and how to setup alert via Telegram whenever your services reboot or update, upgrade

Step 1: 
Setup Telegram bot 
Open Telegram and search for @BotFather (official bot creator)

/newbot        # start a chat 

Follow the prompt 

Give your bot a name (example ServerNotification)
Give it a username ending in bot (example ServerNotifyBot)

After successful creation the BotFather will give you the "BOT TOKEN" some like 

123456789:ABCdefGhIJKlmnoPQRstuVWXyz12345678

Step 2:
Get Your Chat ID from Telegram 
Send a message to the new bot (ServerNotification) type hello 
output result like this: 
https://api.telegram.org/bot<BOT_TOKEN>/getUpdates       # replace the BOT_TOKEN with the one you created in Step 1 

https://api.telegram.org/bot123456789:ABCdefGhIJKlmnoPQRstuVWXyz12345678/getUpdates   # copy that into the URL 

Output result in json: 

{
  "update_id": 123456789,
  "message": {
    "message_id": 1,
    "from": {
      "id": 987654321,                    # here is your CHAT ID 
      "is_bot": false,
      ...
    },
    ...
  }
}

Step 3:
Create a Script e.g HomeServer-reboot.sh 
sudo touch Server_notify-reboot.sh 

Step 3:
Paste this inside 
sudo nano Server_notify-reboot.sh 

#!/bin/bash
# Example using curl and Telegram Bot API

BOT_TOKEN="123456789:ABC-DEF1234ghIkl-zyx57W2v1u123ew11"          # change this (get this Telegram bot you setup in step 1)
CHAT_ID="987654321"                # change this (get this Telegram bot you setup in step 1)
MESSAGE="🖥️ Home Server has rebooted successfully at $(date)"

curl -s -X POST https://api.telegram.org/bot$BOT_TOKEN/sendMessage \
    -d chat_id=$CHAT_ID \
    -d text="$MESSAGE"
Step 4:
Make the script executable 
chmod +x /usr/local/bin/Server_notify-reboot.sh

Step 5:
Set Up Cron @reboot job by editing crontab 

crontab -e

10 0 * * 1-5 [ "$(date +\%Y)" -eq "2026" ] && /path/to/your/script.sh        # change the path to where you have your reboot script, also this cron job will reboot the servers 00:10 mon to fri 

Step 6:

TEST 

sudo reboot 

You should get Notification on Telegram 

# ScreenShoot 
<img width="485" height="149" alt="image" src="https://github.com/user-attachments/assets/1142523e-3c7d-4d59-8cac-773ae255cca6" />


