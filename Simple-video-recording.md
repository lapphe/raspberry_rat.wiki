This page provides instructions for doing a simple video recording on your pi. 

You will need the "video_recording.py" file on your pi. 

# How to record  
1. Double click the “video_recording.py” file on the desktop. This will open the recording script in a program editor.  

2. Make changes to the variables at the top of the script as needed.  
`this_pi` → this is where you should enter the subject id or other identifying information for the video. This info will appear in the text annotation in the video and as part of the video file name. Use single quotation marks.  
`brightness`/`contrast` → a value between 0 and 100. 50 is usually a good starting point for most light conditions. Adjust as needed.  
`recording_length` → length of the entire recording in seconds. I suggest adding more time than you need. However, you must decide ahead of time how long the recording will be and it will need to run for the entire duration. You can’t stop a recording part way through without losing that data.  
E.g.  to record subject 20 for 1 minute:  
`this_pi = ‘subject_20’`   
`brightness = 50`  
`contrast = 50`  
`recording_length = 60`

3. Press the green play button at the top of the window to run the script when you are ready to record. Your recording will appear in the "Videos" folder.   
![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/play_button.png)  
   _The script will print “Starting recording” when recording begins and “Finished recording” when it’s done. Do not interrupt the program while recording is in progress or you will lose that data._  
  
  
 Recording notes: 
 * Pi's do not automatically focus the camera, so it must be manually adjusted before recording. Some pi cameras come with a small plastic round tool you can use to move the lens to adjust the focus. Pliers or tweezers also work. More info on adjusting the camera focus can be found  [https://projects.raspberrypi.org/en/projects/infrared-bird-box/6](here.)  
 * It is always a good idea to check the space left on your pi before starting a recording to make sure you have enough room for the video. Free space is noted at the bottom of the File explorer.   
 * Videos can be transferred to cloud manually by opening Chromium (blue globe icon at the top of the desktop) internet browser, logging into the cloud storage website, and uploading the video files.  
 * Pi recordings are H264 files, which are pretty large. There is sometimes difficulty uploading larger (e.g. > 40 mins) files to some types of cloud storage. Smaller files are recommended if possible. Alternately, you can remove videos from the pi using a flash drive. H264 files can also be converted to other formats (e.g. mp4, avi). See information on how to do that [here.](https://github.com/lapphe/raspberry_rat/wiki/Record,-convert-to-mp4,-and-upload-to-cloud)  
 * The pi is capable of transferring videos and recording videos at the same time. 
 * Once videos are transferred, be sure to delete the copy of the video on the pi to clear room for more videos. Deleted files go to the trash can, but aren’t permanently removed from the device until the computer restarts or the trash is emptied manually. To empty the trash using terminal, type  
 `trash-empty`

# Changing recordings settings
Below are a few basic options for making changes to the recordings. 
### File name  
The video file name contains the identifying info you specified at the top of the script (`this_pi`) and the date and time the recording was taken.  
You can edit the file name manually in line 28. Make sure it ends in ".h264".  

### Resolution
Default resolution is set to 1280 X 768. You can change the resolution in line 43. Lower resolution will decrease file size.  
  
### Greyscale/color  
The default settings produces a black and white recording. You can switch to a color recording by deleting or commenting out line 47  
 `#camera.color_effects=(128,128)` to turn off greyscale  
  
### Text bar annotation displayed in video  
By default, the recording will contain a bar of text with the defined recording information (`this_pi`) and date and time the recording was started. I find this is a useful backup to keep track of recordings. You can remove this feature by deleting or commenting out line 49 and 50 in the script.  
 `#camera.annotate_text = this_pi + ' ' + d2'`    
 `#camera.annotate_background = False'` 

# Tips for adjusting camera view with headless pis
Unfortunately, you are only able to see the camera preview of the recording when you have a display attached to the pi directly. Pi cameras do not come with a viewfinder, so it can be challenging to get the perfect camera view when your pi is headless. I've come up with two solutions to address this problem, described below. Once you have the camera view you need, I highly recommend marking locations of the camera mount, cages, testing equipment, and anything else that might get moved between recordings so you don't have to retest the camera view for every recording. 

## Option 1: Short recordings
The first option is to run a short recording (e.g. 2 seconds long) while remotely connected to the pi. When the recording is finished, check the camera view using the by playing back the recording you created in the VLC media player on the pi. While the camera preview isn't visible with remote access, you are still able to see completed video recordings. Make adjustments to the camera position as needed and record again to check the change. Repeat this process until you have the view you need.  

## Option 2: Use a portable touchscreen display
This method is quicker than option 1, but requires a portable touchscreen display that can be connected to the pi. It also requires using the screen_check.py file, so make sure you have that on your pi desktop. 

1. Place  the pi in position for recording. Do not plug in the power cord yet!  
  
2. Connect the transportable touchscreen monitor to pi by connecting HDMI and USB cords to the pi. Plus in the touchscreen power cord to an outlet.   
  
3. Plug in the pi power cord to an outlet and connect to the pi. This must be done last, otherwise the pi might not recognize the touchscreen. 
The HDMI cord transmits screen info to the monitor and the USB cable enable touch screen use.
  
4. Wait for the pi to boot up.   
  
5. Open the “screen_check.py” file on the Desktop by double clicking it on the touchscreen. This will open the script in a programming editor.

6. Press the green play button at the top of the program editor window to run the script. You should see a camera window pop up showing a preview of what the camera sees.   
You have 10 seconds to make adjustments to the camera before the script closes. If you need more time, simply press the play button again to run the script again. 
	
_This script records a 10 sec video and then automatically deletes the recording. A 10 s video should not take up much space on the pi, but will if run enough times. Keep in mind that deleted videos get sent to trash and aren’t fully deleted until the computer restarts or the trash is emptied manually._ 
  
7. Once you have the camera view you need, shut down the pi by going to the menu in the top left corner of the desktop. Scroll down to “Logout”. Select “Shutdown” from the pop up window.  
**Do not disconnect the pi from power before shutting it down. Doing that multiple times may corrupt the OS.**  


8. Wait until the pi is fully shut down.  

9. Disconnect the HDMI and USB monitor cords.  

10. The red led will still be on even after it is shutdown, but the green light should be off. Don't forget to turn the pi back on to access it remote when you are ready to start recording!    
  
_I highly recommend using tape to mark your cage/arena location and avoid moving the camera so you do not have to keep adjusting the camera view while running an experiment._ 



