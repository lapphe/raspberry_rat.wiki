# Format SD card
The Raspberry Pi operating system runs off an SD card, so the first thing you'll need to do is prepare the SD card. You will need to format the SD card before adding the operating system.  See more information on SD cards for raspberry pis [here. ](https://www.raspberrypi.com/documentation/computers/getting-started.html#sd-cards)
## SD cards 32 GB or less
Insert your SD card into your PC.  
### Windows  
- Open "My Computer" and find the SD card drive. 
- Right click the SD card drive and select "Format"
- Select "FAT" under "File System"  
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/formatSD1.png)  
- A warning message will pop up tell you that formatting the card will erase all data. Click "OK".  
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/formatSD2.png)  
Your SD is formatted.   

### Mac os -coming soon

## SD cards larger than 32 GB
Windows does not allow you to format SD cards greater than 32GB using FAT32 partitions (they default to exFAT, which does not work with the pi OS), so you will need to use a third party utility to do this. I have used [rufus](https://rufus.ie/en/) in the past for this purpose with no issues. 

# Add raspberry pi operating system to the SD card
Next, You must add the operating system to your SD card by flashing the OS image onto the card. Once it's added, you can use the SD card with your pi.  
1. Download the Raspberry Pi imager [here.](https://www.raspberrypi.com/software/)  
2. Follow installation instructions to install the pi imager on your PC.  
3. Open the Raspberry Pi imager. Choose the Raspberry pi OS (32-bit) operating system (Debian bullseye with the Raspberry Pi Desktop). This is the recommended option.  
4. Click "Storage" and choose your SD card. Be sure to choose the correct location of the SD card!  
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/flashimage1.png)
5. Click "Write".  
6. A warning will pop up explaining that all data on the SD card will be replaced. Click "Yes" to continue.   
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/flashimage2.png)  \
  
# Assemble your pi
_Before_ connecting the power cord and booting the pi:
1. Add any heatsinks that came with it to the appropriate location on the pi.  
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/pi_assemble.png)  
2. Connect the ribbon cable to the pi as shown below. Make sure the metal side on the end is facing away from the ethernet port.  
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/camera_connect.png)  
3. Place the pi and camera in it's case. 
4. Insert the SD card into the SD card slot located on the back of the pi.  
5. Connect the mouse and keyboard to the USB ports. Connect the display to the pi using an HDMI cable.  
6. **Last,** connect the power cord to the pi. Press the power button on the power cord if needed. The pi will boot upon receiving power.  
    _Note: There is no physical power button on the pis. Simply connect to power to turn them on.  
     A red led indicates that the pi is receiving power. This light will stay on even after shutting down the pi.  
     A green light (steady or blinking) indicates that the pi is running._  

# Set up desktop
1. The pi will take a few minutes to fully boot. Be patient!  
  
2. A Welcome box will pop up. Click "Next" and follow prompts to set the country, language, and time zone information.
  
3. Click "Next" and follow prompts to change the password.  
   _Note: the default username is "pi" and the default password is "raspberry"_  
  
4. Follow prompt to connect to a wifi network.  
  _Note: If you are attempting to connect to a wifi network that requires you to login/authenticate before accessing the network, you may have trouble connecting your pi. Please see the note in the next section for help connecting._   

5. If internet connection was successful, follow the prompt to update and check the operating system and applications.  
   _Note: This will take several minutes to complete._

## Troubleshooting network connection  
Networks requiring authentication using WPA2 enterprise can be more complicated to connect to. Some instructions for connecting to a WAP2 enterprise can be found [here. ](https://forums.raspberrypi.com/viewtopic.php?t=261526)  
   Another option is to connect to a iot network if one is available. To do this, you may need to first register your device with the institution and supply your pi's MAC address.  
  To find out your device's MAC address, open terminal and type  
  `ifconfig`  
The MAC address can be found in the "eth0" section after the word "ether". It is a 12 digit hexadecimal number in the format AA:BB:CC:DD:EE:FF.  
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/get_mac.png)   
  _The MAC address is associated with the physical pi hardware rather than the operating system that lives in the SD card. It will not change if you change the SD card for a given pi. Similarly, if you insert your SD card into a different pi, you will not automatically connect to the iot network because the MAC address has changed. You will need to use the wifi password associated with the new pi's mac address._  
Follow your institution's instructions for connecting your device to the iot network. You may receive a password for the iot network password specific to each device registered. To connect to the iot network, click on the network icon in the top right corner of the screen, select the network from the list of available networks, and enter the password.  
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/network.png)

## Enable camera
The default camera stack has recently changed for raspberry pis to the open-source libcamera stack. However, these scripts were written before the switch, so we need to enable the legacy camera option.  
1. Open the terminal and type:  
   `sudo raspi-config`  
2. Use the arrow keys to select "Interface options" and press enter.  
3. Select option 1, "Legacy Camera", and press Enter
4. Highlight "Yes" and press Enter to enable legacy camera support. 
5. Press tab and the right arrow key to highlight "Finish". Press Enter to exit.  
  _Don't reboot yet, we will do that in a second after making more changes!_

## Enable VNC for remote access to the pis. 
1. Click the raspberry in the top left corner of the screen to get to a dropdown menu of applications. 
2. Highlight Preferences, then Raspberry Pi Configuration.  
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/pi_config.png)  
3. Go to the "Interfaces" tab. 
4. Switch "VNC" to "enable".  
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/enable_vnc.png)  

## Reboot
Select "Logoff" from raspberry pi menu, then select "Reboot".  
_OR_   
Open the terminal and type  
`sudo reboot`
  
## More updates
In terminal, type  
`sudo apt update`    
`sudo apt clean`  

## Install trash client
Recordings often take up large amounts of space on the pi, so it is often handy to have a short cut for emptying the trash can to clear space quickly. 
In terminal, type  
`sudo apt install trash-cli`  
That's it! After installation, you can empty the trash quickly in terminal using   
`trash-empty`  

## Create a "Logs" folder
Some of the scripts create a log file to document the progress of recordings, video conversion, or video uploads to the cloud. To be able to create those files, we need to create a "Logs" folder in the "Documents" directory. 
1. Open the File explorer by clicking the Folder icon on the top on the desktop.  
2. Add a folder and rename it "Logs"  
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/log_folder.png)  

# Download the files from this github repository to your pi.
1. On your pi, use the Chromium web browser to navigate to the raspberry_rat home page: https://github.com/lapphe/raspberry_rat/  
2. Find the green "Code" button at the top of the page. Select "Download Zip" from the dropdown menu.  
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/github_download.png)  
The zip file will appear in your Downloads folder.   
3. Double click the zip folder to see the contents.  
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/github_zip.png)  
4. Move all files ending in ".py" to "/home/pi/" home folder:  
   -cloud_upload.py  
   -delete_logs.py  
   -ip.py  
   -record_convert_upload.py  
   -screen_check.py  
   -send_log.py  
   -video_recording.py  
**except the "screen_check.py" file which should be moved to the desktop.** 
    
Alternatively, save the files to a flash drive and transfer to your pi. 
 
# Prepare your pi to be headless
A major advantage of using pi's for behavior recordings is the ability to easily control many pis remotely. In order to gain remote access with VNC, you need to know the ip address the pi is using. Unfortunately, ip addresses aren't always static and may change after a reboot. If that happens while the pi is headless (not connected to a display), you will not be able to gain remote access to the pi. To address this issue, this section will walk you through instructions for setting up your pi to automatically email you the ip address when it boots.    
_This set up process requires that you enable third party access to your email. I suggest setting up a dedicated email account for this purpose rather than using your personal or work email._  
1. Double click the "ip.py" file to open the script in a programming editor.  
2. There are a couple places you need to edit the script:  
  
**line 15:** Replace 'XX' with a unique identifier for this device. The name should remain enclosed in single quotation marks. Giving pis unique names becomes especially helpful when you have many pis you are controlling at once. The pi identifier is included in the subject line of the email so you know which pi the ip address is for.  
e.g.  `this_pi = 'Pi_5' #enter the name/number of this pi computer here (helpful if you have multiple pis)` 
  
**line 23-25:** Similar to above, fill in your email address and password in the appropriate places. The email_user and email_send should be the same address.

e.g. `email_user = 'hannahs_email@gmail.com' #enter your email address here`  
     `email_password = 'tHisIsmYpaSswoRd' #enter your email password here`  
     `email_send = 'hannahs_email@gmail.com' #enter your email address again here`  

3. Save the script. 
   _Note: your script must be in in "/home/pi/" location in order to work!_  
  
4. Double check that your email account is set to allow third party access. Access to these settings will vary by email provider. For instance, these permission are disabled by default for gmail and instructions to change that setting can be found [here.](https://support.google.com/accounts/answer/3466521?hl=en)   
  
5. Let's do a test run! With the script open in the program editor, press the green play button at the top of the window. You should see an email arrive to your inbox within a few minutes. 
  
6. The ip address can be found in the email attachment. The ip address is in the wlan0 section after the word "inet".  
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/ip_email.png)  
  
Now that the script is up and running, we need to make a few changes on the pi to tell it to execute the script automatically on start up.  
7. Save the script and close the program editor.  
  
8. In terminal, type   
`sudo nano /etc/rc.local`  
and press Enter. This will open a window with some editable text. 
  
9. Edit the end of the file to look exactly as written below. See the image for comparison.   
  
  `sleep 30`  
  `_IP=$(hostname -I) || true`   
  `if [ "$_IP" ]; then`  
  `  printf "My IP address is %s\n" "$_IP"`  
  `  python /home/pi/ip.py`  
  `fi`  
  `exit 0`
  
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/ip_setup.png)  

10. Save and exit the editor: ctrl + x, y
  
11. Test the change by rebooting the pi while it is still attached to the display (in case it doesn't work). 
In terminal, type  
`sudo reboot`  
OR  Menu>Logout>Reboot  
Check that you receive the email. This can a take a few minutes after the pi is rebooted. 
  
### Your pi is now set up and ready to record!
***

_Pro tip: If you are putting together an army of pis for recording, you can do the above steps once for the first pi, then copy the now-customized image of the operating system from the first pi onto to your pc. Then, use your custom image to flash on to the SD cards for the other pis using a third party utility such as rufus. This can save you a lot of set up time if you have a lot of pis!_ 
 
