CHNTPW stands for "Change NT Password". It allows us to clear local user accounts passwords on Windows machines. You can read more about it here on the developers website. CHNTPW comes preloaded on Kali Linux. 

[CHNTPW FAQ](http://www.chntpw.com/faq/)

In most cases, if you are using a Active Directory service on your network it is easy to reset user passwords. However, I have found this is useful for resetting passwords on computers that are not part of an AD. For instance, my mother had forgotten the password to her old laptop, and with this I was able to regain access to it for her. 

I have successfully regained access to machines running both Windows 8 and 10. 

**This should only be used on machines you have explicit permission to work on.**

This is a relatively easy operation but assumes you have the ability to:

* Boot a live Linux USB
* Basic CLI experience

With this in mind, let's begin. 

1. Have the user account in mind for whose password you want reset. In this example, we will be resetting the password for the account named "Brandon"

2. Restart your computer and change BIOS settings so that you boot to your Linux USB. 

_I have found that shutting down and turning the computer back on can turn Windows files to Read-Only, thus preventing us from editing the SAM file where Windows password info is stored. If you instead restart, this does not happen. Secure boot can also interfere with booting, try disabling it if you run into issues._

3. Setup Kali Linux to act as a Live system
![Kali landing desktop](https://imgur.com/kqhusZE.png)

4. Find the partition that Windows resides on. I used the GUI to quickly locate it. Upon opening the file manager there was an "OS" folder under the Devices panel. This is the folder we are looking for. The exact path we will be using is /media/Kali/OS. Now that we know where we are going. The rest will take place on the command line.
![Showing location of the Windows partition](https://imgur.com/wpoL4FA.png)

5. Navigate to the following location: /media/Kali/OS/Windows/System32/config
![](https://imgur.com/FKVZWhX.png)

6. Run this command to list out the users in the SAM folder we will be editing: 
"sudo chntpw -l SAM"
![](https://imgur.com/mplvxCc.png)

7. Identify the account you wish to wipe the password for (remember we will be erasing the password for the "Brandon" account!)
Run the following command to clear that accounts password (either use the username or the RID in hex with 0x first, I will just use the username):
"sudo chntpw -u Brandon SAM"
![](https://imgur.com/BhuzzKe.png)

8. When prompted type and enter "1" to clear the user password. Feel free to check the other options there for various edits you can make to the user. Afterwards, if you are done, type q to quit editing the user and **MAKE SURE TO WRITE HIVE FILES BY TYPING Y AND ENTERING**
![](https://imgur.com/hVO8VKk.png)

9. Congratulations! The user password is now clear and when you boot back into Windows there will be no login prompt. 








