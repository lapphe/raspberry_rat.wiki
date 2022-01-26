# Format SD card
Before you add the operating system to the SD card, you will need to make sure it is formatted correctly.  See more information on SD cards for raspberry pis [here. ](https://www.raspberrypi.com/documentation/computers/getting-started.html#sd-cards)
## SD cards 32 GB or less
Insert your SD card into your PC.  
### Windows  
- Open "My Computer" and find the SD card drive. 
- Right click the SD card drive and select "Format"
- Select "FAT" under "File System"

### Mac os -coming soon

## SD cards larger than 32 GB
Windows does not allow you to format SD cards greater than 32GB using FAT32 partitions, so you will need to use a third party utility to do this. I have used [rufus](https://rufus.ie/en/) in the past for this purpose with no issues. 

# Add raspberry pi operating system to the SD card
1. Download the Raspberry Pi imager [here.](https://www.raspberrypi.com/software/)  
2. Follow installation instructions.  
3. Choose the Raspberry pi OS (32-bit) operating system (Debian bullseye with the Raspberry Pi Desktop). This is the recommended option.  
4. Click "Storage" and choose your SD card. Be sure it is the correct location!
5. Click "Write".  
6. A warning will pop up explaining that all data on the SD card will be replaced. Click "Yes" to continue. 

# Assemble your pi
_Before_ connecting the power cord and booting the pi:
1. Add any heatsinks that came with it to the appropriate location on the pi. 
2. Connect the ribbon cable to the pi as shown below. Make sure the metal side on the end is facing away from the ethernet port.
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
  _Note: If you are attempting to connect to a wifi network that requires you to login/authenticate before accessing the network, you may have trouble connecting your pi. WPA2 enterprise can make it very hard to connect. Some instructions for connecting to a WAP2 enterprise [here. ](https://forums.raspberrypi.com/viewtopic.php?t=261526)  
   Another option is to connect to a iot network if one is available. To do this, you may need to first register your device with the institution and supply your pi's MAC address. After registering, you will receive a password for the iot network specific to your device._  
  _To find out your device's MAC address:  
  Open terminal and type
  `ifconfig`

5. If internet connection was successful, follow prompt to update and check the operating system and applications.  
   _Note: This will take several minutes to complete._

## Connecting to iot network-----------

## Enable camera
The default camera stack has recently changed for raspberry pis to the open-source libcamera stack. However, these scripts were written before the switch, so we need to enable the legacy camera option in order for recording scripts to work.  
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
3. Go to the "Interfaces" tab. 
4. Switch "VNC" to "enable".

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
After installation, you can empty the trash quickly in terminal using   
`trash-empty`  

## Create a "Logs" folder
Some of the scripts create a log file to document the progress of recordings, video conversion, or video uploads to the cloud. To be able to create those files, we need to create a "Logs" folder in the "Documents" directory. 
1. Open the File explorer by clicking the Folder icon on the top on the desktop. 
2. Add a folder and rename it "Logs"
 
# Set up the pi to send it's IP address upon start up

