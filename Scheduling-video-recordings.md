The ability to schedule recordings can be really useful when you are trying to record from many pis at once. This page will walk you through instructions for scheduling video recordings, cloud uploads, trash emptying, and sending an email with a log for all of these jobs so you know whether they ran as planned.

# How to schedule a task
We will use [crontab](https://www.adminschoice.com/crontab-quick-reference) to schedule these tasks. Luckily pis already have crontab, so we do not have to install anything additional.  
  
In terminal, type `crontab -e` to open the crontab editor.  
The first time you do this, it will ask you which text editor you would like to use. I recommend using nano.  
    ![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/crontab_editor.png)   
 
A window will open with text explaining how to schedule a task, with an example at the bottom of the file.  
Essentially, you first tell it _when_ to carry out the task. You then tell it _what_ the task is.  
## When to carry out the task  
Each of the five "cells" refers to a specific time unit. Cells are separated by a space:  
cell 1: minute  
cell 2: hour  
cell 3: day (of month)  
cell 4: month   
cell 5: day (of week)  
You can enter number for each of these, or symbols that have special meaning:  
\* --> any value (or think of it as _every_ value)  
\, --> used to separate a list of values within a cell  
\- --> used to specify a range of values  
So, to tell it to execute a task every day at 12pm:  `0 12  * * *`   
To execute a task on the first and fifth day of the month, every month, at 12pm: `0 12 1,5 * *`  
Learn more about this format [here.](https://ostechnix.com/a-beginners-guide-to-cron-jobs/)  
  
## What task to execute  
  Next, you need to tell the pi what tasks to complete during the date/times you indicated. You can point it to run specific scripts, you just need to tell it how to run the scripts and where they are located in the pi. I suggest keeping all of your script files (except "screen_check.py") in the "/home/pi" folder to make things easier.  
All of the scripts supplied here end in ".py" indicating they are python scripts. To run a python script, simply type `python` and the location of the script.   
e.g. to run the "video_recording.py" file: `python /home/pi/video_recording.py`  
   
You also have the option to run several commands sequentially. To do this, separate each command by a semicolon:   
e.g. to clear the trash and then run the "record_convert_upload.py" script:  
`trash-empty; python /home/pi/record_convert_upload.py`   
  
_Note: All of your recording settings will need to be saved ahead of time. You can edit the recording scripts and save as needed. Because the video filenames are set to include that date and time of the start of the recording, they will be unique for each scheduled recording._   

# Email the recording log file to yourself after recording  
When running these scripts while connected to the pi, you get printed statements informing you of the progress of the program as it runs. You will also see a message any time there is an error and the program was interrupted. Scheduled recordings take place without your supervision, so you will not know if there any problems executing the tasks you gave it. This section covers instructions on how to get an email notifying you of the status of the recording tasks once they are complete. Hopefully, this email just to  everything went well, but in the that everything went well, but in the event there is an error it may give you an opportunity to respond more quickly to problems when you are managing many pis at once.  
  
You may have noticed that the recording scripts are designed to create a log file where the status of specific steps (e.g. video recording, video conversion, video upload) are recorded, similar to the print statements you see when running the recording scripts as outlined on the other wiki pages. Running the "send_log.py" file will email you a copy of this log sheet as an attachment.  
    
## Set up
This is similar to the process for setting up the pi to email you the ip address when it boots. Refer back to the Setup wiki page for more information as needed.   
1. Make sure your email account is set to allow access by third parties.  If you are already able to receive the email with the pi's ip address, this is already done.  
2. Double click the "send_log.py" file to open it with a program editor.  
3. Edit line 17 with the pi identifier (optional).  
e.g. For pi1: `this_pi = 'Pi_1'`  
4. Update lines 33-35 with your email account info.   
Optional: change the subject line of the email in line 36. It is currently set to be your pi identifier and the date.  
5. Save your changes.   
There is also a file that will delete all files in the "Logs" folder. This is useful for making sure you start with a clean log at the beginning of a recording. You do not need to make any changes to that file.     
  
# Putting it all together  
A few examples of how these scripts can be scheduled so they work together are shown below. The code reflects what you should include in the crontab file.     

*Everyday at 10am: Run a basic recording (no mp4 conversion), upload to cloud, email log file*  
`0 10 * * * python /home/pi/video_recording.py; python /home/pi/cloud_upload.py; python send_log.py`  
  
*Everyday at 10am: delete log files, empty the trash, record/mp4 conversion/cloud upload, email log file*  
_It may be better to empty the trash and delete log files right before a recording begins rather than at the end so you can go back and access them if needed_   
`0 10 * * * python /home/pi/delete_logs.py; trash-empty; python /home/pi/record_convert_upload.py; python /home/pi/send_log.py`   

*You can also schedule multiple jobs by using multiple lines. E.g. if you need to start your recording at exactly 10am, you can schedule trash emptying and log file deleting at 9:55am.*  
`55 9 * * *  python /home/pi/delete_logs.py; trash-empty`   
`0 10 * * * python /home/pi/record_convert_upload.py; python /home/pi/send_log.py`    

![](https://raw.githubusercontent.com/lapphe/raspberry_rat/main/images/crontab_example.png)  

**Things that may come up with scheduled tasks:**  
1. You can schedule multiple recordings throughout the day, just make sure they will not overlap. There is only one camera, so only one video can be recorded at once.   
2. Some cloud providers have limits on the number of different devices that can access one account at the same time. For example, my dropbox account will only allow logins from four devices at once, so I can only have up to four pi uploading videos simultaneously or it will start kicking some pis out. If you have more pis than the limit, you can avoid this problem by staggering  the video uploads after the recording. For example, record video from all pis at 12pm, but stagger the scheduling of videos uploads in 1 hour increments so the pis don't overlap (upload time will depend on video file size and network strength).   
3. If you are doing a lot of video recording and sending the files to the cloud, you may run into data caps imposed by your institution. It's a good idea to talk with the IT department at your institution ahead of big projects to make sure you don't run into this issue in the middle of recording. 



   
