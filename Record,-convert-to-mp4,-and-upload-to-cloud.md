The instructions below will walk you through how to set up your pi to run the record_convert_upload.py file. This script allows you to record a video, immediately convert it to mp4 format, then automatically upload it to a cloud location you specify and delete the video from the pi. 

# Install mp4 converter
We will use MP4box to convert the h264 files to mp4 files.  
To install MP4Box, open terminal and type  
`sudo apt install -y gpac`  
That's it!
  
# Set up cloud uploader  
This script uses [rclone](https://rclone.org/) to enable files transfer between the pi and various cloud locations. It supports many popular cloud storage providers including Google drive, Dropbox, and Amazon Drive. Below are instructions for setting up a connection to a google drive account, but the set up for other cloud storage providers is very similar.
Install rclone. In terminal, type  
`curl https://rclone.org/install.sh | sudo bash`   
You should see a message telling you rclone has been successfully installed  
  
Configure your cloud storage location
1. In terminal, type   
   `rclone config`  
2. This will open an interactive rclone session with prompts to guide you through the set up process. The instructions below are form rclone v1.57.0 and may change slightly with different versions of rclone.   
3. Type `n` for new remote  
4. Enter a name for this cloud storage location. In this example, I will use `hannah_drive`. Press Enter.  
5. A list of storage providers will be shown. Choose the number corresponding to your provider on the list, or type "drive" to use google drive.  
6. It will ask for a client_id. Leave blank  
7. It will ask for a client_secret. Leave blank  
8. It will ask for the "scope". enter `1`  
9. It will ask for the root folder id. Leave blank  
10. It will ask for the service__account_file. Leave blank  
11. Type `n` to skip editing the advanced config options.  
12. Type `y` to use auto config.  
13. rclone will now attempt to open a browser and prompt you to grant rclone access to you google account. Select your account. On the next page, click "Allow"  
14. If all goes well, you should see a page like the one below    
    ------> SUCCESS  
15. Back in the terminal, type `n` when asked to configure as a shared drive.  
16. Type `y` to finish your rclone configuration.  
17. Type `q` to quit the interactive rclone session.  
  
# Add your rclone info to script
You will now need to make a few changes to the recording_convert_upload.py file to make it work with your new rclone configuration. 
1.  Double click the recording_convert_upload.py file to open it in a program editor.  
2.  Edit line 13 to set rclone config to the name of the rclone cloud configuration you just made  
e.g. `rclone_config = 'hannah_drive'`  
_Optional:_ If you want to upload to a specific directory/folder in your cloud location, you can do that by using a colon and then entering the path to the location.  
e.g. To upload video to the "Recordings" folder on my google drive:  `rclone_config = 'hannah_drive:Recordings/`
  
# Run the script!
Edit the variables at the top of the script as described under the "Record videos" wiki page.  
When you are ready to record, press the green play button on the top of the the window.  
The program will update you on which step it is on as it is running.  
If all goes well, the recording will automatically convert to an mp4, upload to the cloud, and deletes itself from the pi to make room for the next recording. If any of these steps is unsuccessful, you should see a message telling you what went wrong.  
  
Note: Occasionally, you may see an error message indicating that it was unable to "fetch the token" or "token expired".  
--------> token fail pic  
This usually happens when the connection hasn't been used in awhile. You can solve this problem by reopening the interactive rclone config session and editing your existing setup. This will take you through the steps similar to those described above and will refresh the token to fix the problem. 
   
##### Important note about h264 to mp4 video conversion  
      H264 video recording do not contain timestamps for each video frame the same way other video file formats do. Even when you specify a recording framerate, the actual framerate may be slightly different. The type of video conversion used in these script assumes a framerate of 25 frames per second. Since the h264 recording might be slight off from that, (.g. 24.8 frames per second) the video length of the converted mp4 file
 might be
# Cloud upload only
The cloud_upload.py file allows you to upload all the videos currently in your pi's "Videos" folder to your cloud location.  
To use this script, simply enter your rclone config name in line 7 the same way described above.  
e.g. `rclone_config = 'hannah_drive:Recordings/' #edit to specify your rclone configurated cloud storage location`  
Press the green play button to run the script.  
