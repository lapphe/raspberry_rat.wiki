# Format SD card
Before you add the operating system to the SD card, you will need to make sure it is formatted correctly.  See more information on SD cards for raspberry pis [here. ](https://www.raspberrypi.com/documentation/computers/getting-started.html#sd-cards)
## SD cards 32 GB or less
1. Insert your SD card into your PC.  
2. Reformat the card to the FAT file system:  
### Windows  
- Open "My Computer" and find the SD card drive. 
- Right click the SD card drive and select "Format"
- Select "FAT" under "File System"

### Mac os

## SD cards larger than 32 GB
Windows does not allow you to format SD cards greater than 32GB using FAT32 partitions, so you will need to use a third party utility to do this. I have used [rufus](https://rufus.ie/en/) in the past for this purpose with no issues. 

# Add raspberry pi operating system to the SD card
1. Download the Raspberry Pi imager [here.](https://www.raspberrypi.com/software/)  
2. Follow installation instructions.  
3. Choose the Raspberry pi OS (32-bit) operating system (Debian bullseye with the Raspberry Pi Desktop). This is the recommended option.  
4. Click storage and choose your SD card. Be sure it is the correct location!
5. Click "Write".  
6. A warning will pop up explaining that all data on the SD card will be replaced. Click "Yes" to continue. 

# Assemble your pi
_Before_ connecting the power cord and booting the pi:
1. Add any heatsinks that came with it to the appropriate location on the pi. 
2. Connect the ribbon cable to the pi as shown below. Make sure the metal side on the end is facing away from the ethernet port.
3. Place the pi and camera in it's case. 
4. Insert the SD card into the SD card slot located on the back of the pi.  
5. Connect the mouse and keyboard to the USB ports. Connect the display to the pi using an HDMI cable.  
6. **Last,** connect the power cord to the pi. Switch it on if needed. This will boot the pi.  

# Set up desktop

# Enable camera

# Get updates

# Connect to wireless network
