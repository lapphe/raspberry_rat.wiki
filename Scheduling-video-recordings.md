The ability to schedule recordings can be really useful when you are trying to record from many pis at once. This page will walk you through instructions for scheduling video recordings, cloud uploads, trash emptying, and sending an email with a log for all of these jobs so you know whether they ran as planned.

# How to schedule a task
We will use [crontab](https://www.adminschoice.com/crontab-quick-reference) to schedule these tasks. Luckily, The pis already have crontab, so we do not have to install anything additional.  
  
In terminal, type `crontab -e` to open the crontab editor.  
The first time you do this, it will ask you which text editor you would like to use. I recommend using nano.  
-------------> pic of editor option  
 
A window will open with text explaining how to schedule a task, with an example at the bottom of the file.  
Essentially, you first tell it _when_ to carry out the task using the first 5 character. You then tell it _what_ the task is.  
## When to carry out the task  
Each column refers to a specific time unit and columns are separated by a space:  
column 1: minute  
column 2: hour  
column 3: day (of month) 
column 4: month  
column 5: day (of week)  
You can enter number for each of these, or symbols that have special meaning:  
* --> any value  
, --> used to separate a list of values  
- --> used to specify a range of values  
So, to tell it to record every day at 12pm:  0 12  * * *  
Learn more [here. ](https://docs.oracle.com/cd/E19455-01/805-7229/sysrescron-62861/index.html)