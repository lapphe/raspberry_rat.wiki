Pi computers can be accessed remotely, meaning you can control many pis from a single PC without needing a display or other devices connected to the pi. The instructions below walk you through how to gain remote access to your pis using VNC viewer. This assumes you already know your pi's ip address or you have set up your pi to email you  the ip address when it boots. 

1. Install VNC viewer on your PC that will be used to control the pis. Download [here.](https://www.realvnc.com/en/connect/download/viewer/)

2. Make sure your PC is connected to the same network as the pi you are trying to access remotely. 

3. Power on the pi if it is not turn on yet. Check your email for the ip address. 

4. Open VNC viewer. Enter the ip address in the search bar in the VNC viewer.  
The first time connecting, a box will pop up asking you to confirm identity. Press Continue.

5. A box will then pop up asking for login info. Enter the username and password when setting up the pi. If you did not make any changes, enter the default username "pi" and default password "raspberry". Check the “Remember password” box for easy access. 

6. A window with the pi’s desktop should pop up. You now have remote access to the headless pi!

7. If using multiple cameras, it is helpful to rename the pis in the VNC viewer with user-friendly names that will make sense to you opposed to default names like to avoid confusion. This can be done by clicking on the desired pi and choosing the ‘Rename’ option. 




