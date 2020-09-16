### LINUX USAGE
***
The Linux usage steps are written for Ubuntu 20.04. Different operating systems may have different steps. You should follow the Linux setup guide if you are configuring MCsniperPY on a VPS. You can buy VPS from vultr using [my referral link](https://www.vultr.com/?ref=8671284-6G) for $100 free credit. You can also use any other VPS provider. If you choose to purchase a VPS, make sure to set up a root password rather than using SSH keys.
1. Open a command prompt/terminal window.
2. If you are using a VPS, type `ssh root@1.2.3.4`, where `1.2.3.4` is the IP of the Linux VPS. If you are executing the commands directly on the Linux machine, you can skip to step 4.
3. You'll be prompted for a password. Type the password. It will look like you're not typing anything. This is intentional. Just type the password and hit enter.
4. Type the following commands, in order:  
`apt update`  
`mkdir /etc/snipe`  
`git clone https://github.com/Kqzz/MCsniperPY.git`  
`nano /etc/snipe/MCsniperPY/accounts.txt`  
`cd /etc/snipe/MCsniperPY`  
`apt-get install python3-pip`  
`apt update`  
`pip3 install -r requirements.txt`  
`apt-get install chrony`  
`chronyd -q`  
5. Type `>generate` in #bot-commands to receive a webhook that will announce your snipes to the Discord server. A Disord bot will DM you a code. Copy this code in its entirety.
6. Switch to the command prompt/terminal and type `nano /etc/snipe/MCsniperPY/webhook.txt`
7. Paste the code by right-clicking inside of the window. If the code is not pasted after right-clicking, try <kbd>Ctrl</kbd> + <kbd>V</kbd> and <kbd>Shift</kbd> + <kbd>Ins</kbd>
8. Save the file by pressing <kbd>Ctrl</kbd> + <kbd>X</kbd>. Press <kbd>Y</kbd>, then press <kbd>Enter</kbd> to commit your changes.
9. Go to [imgur.com](https://imgur.com) and upload a .png file for the skin you want to automatically upload upon sniping a name. Then, right-click the image and select "Copy image address"
10. Type `nano /etc/snipe/MCsniperPY/skin.txt`.
11. Paste the image address and save the file.
12. Type `nano /etc/snipe/MCsniperPY/accounts.txt`
13. Add the account info into this file in the format `email:password:answer to security question 1:answer to security question 2:answer to security question 3`. If there are no security questions, you can simply write `email:password`. To add more than 1 account, add the second accounts info to the second line. You may add up to 30 accounts.
14. Save and close the file.
15. Type `cd /etc/snipe/MCsniperPY && python3 snipe.py` and follow the prompts.
16. To snipe another name, just retype `cd /etc/snipe/MCsniperPY && python3 snipe.py`.
If you would have a VPS and would like to reconnect to it after closing the window, you can re-open command prompt/terminal and type `ssh root@1.2.3.4` again. 

# Advanced Usage
If you are using a VPS, you may occasionally timeout if you are inactive in the command prompt/terminal window for a long enough time. To resolve this problem, please use an SSH client like [PuTTY](https://www.putty.org/). After downloading PuTTY, follow the steps below to enable TCP keepalives.
1. Click on the "Session" category.
2. Under the "Load, save or delete a stored session" divider, select "Default Settings". Press "Load".
3. Click on the "Connection" category.
4. Change "Seconds between keelalives (0 to turn off)" to 10.
5. Check the box labeled "Enable TCP keepalives (SO_KEEPALIVE option)".
6. Return to the "Session" category, select "Default Settings", and press "Save"
7. Type the IP of your machine into the "Host Name" textbox.
8. Type an alias for the machine in the "Saved Sessions" textbox. Hit "Save".
9. Click "Open".
If you want to re-connect to your machine, you can open PuTTY, select the alias of the machine from the "Load, save or delete a stored session" divider, press "Load", then press "Open".

# Video Tutorial
You can also watch a tutorial video that will give a brief overview of VPS setup [here](https://www.youtube.com/watch?v=CEXcNiTyP7Q).

### WINDOWS USAGE
***
The Windows usage steps are written for Windows 10. Different versions may have different steps.

### MACOS USAGE
***
