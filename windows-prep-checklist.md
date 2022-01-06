Note: "Rclick" means to right-click on an item (that is, with right button of mouse or trackpad

* Do a 2-minute short self-test of the drive with Gsmartcontrol. (Install the  [Windows 64-bit Installer](https://gsmartcontrol.sourceforge.io/home/index.php/Downloads). If it says "read failure" (as shown on right below, then we need to replace the drive. If  it says "completed  without  error" then proceed. ![read-failure](https://github.com/porteusconf/kiosk/raw/master/images/new-ssd-replaces-hd-with-read-failure.PNG)

* Connect to un-metered internet so we can upgrade win10. Quickest way: ~~Insert DVD marked win10-64~~ or usb-flash-drive with win10-installer, then Setup.exe. (As of 2017, Windows-10 installer no longer fits on a single-sided DVD.) Choose to do updates, and for "Choose what to keep" select "Data and Apps". Takes 15-30 minutes. Whether usb-upgrade worked or not, keep checking for and installing updates until there are no updates left to do, typically taking 15-45 minutes (or much longer if usb-upgrade failed and you have to get 1909-upgrade from Settings > Updates). Note: you can do most of steps below while updates are installed in background.

* Google-> ... -> Help -> About (let it update if it wants). Version should be 79.x or newer (*not* 78.x) Settings -> Home add 4th tab [https://bit.ly/vitahelp](https://bit.ly/vitahelp)  
Anyone know is this the correct link for folks managing appointments: [https://account.appointment-plus.com/ap/ap_admin_v2/login.php?_ga=2.182071527.1515330467.1512426601-262300478.1512426601](https://account.appointment-plus.com/ap/ap_admin_v2/login.php?_ga=2.182071527.1515330467.1512426601-262300478.1512426601) That is, do they use https://account.appointment-plus.com/ to manage appointments?

* Ric's bookmarks. Download and save [VITA-Prep-Bookmarks-FS2020.html](https://raw.githubusercontent.com/porteusconf/kiosk/master/images/VITA-Prep-Bookmarks-FS2020.html) file. Newer file may be [here on gdrive.](https://drive.google.com/file/d/1UCpjiYRkePG6ktbirF3p5dTs9LEKKHzI/view?usp=sharing) In Chrome > Select Settings > Bookmarks > Import bookmarks and settings.  Choose "Bookmarks HTML File" and click "Choose File".  Select the file you downloaded.  Insure the "Show bookmarks bar" is on and click "Done". 

* Download [OrangeVITA-computers.pdf](https://github.com/porteusconf/kiosk/raw/master/images/OrangeVITA-computers.pdf) to desktop. Should open in "Adobe Acrobat Reader DC" -> Help -> Check for updates.
Should be [20]19.021.2058 or newer. If on desktop, delete old "Orange Vita Computer...[Usage TY2018].pdf file.


* Rclick Start (search) Printers -> Rclick on the HP printer (if any) -> Set as default
 
* Rclick Start (search) Mouse Settings -> Additional Mouse Settings -> Right-most tab. Enable any options to "show in taskbar (or in system tray)". If you see it, enable any option to similar to "Disable internal pointing device when external usb pointing device (aka "a mouse") is attached"

![disable-tpad-when-mouse-plugged-in.png](https://github.com/porteusconf/kiosk/blob/master/images/disable-tpad-when-mouse-plugged-in.png?raw=true)

* Once windows has no more updates to do, verify the verify windows version is 10.8.18363.535 (or newer): Rclick Start -> cmd  or  Start > Windows PowerShell (admin) > ```cmd``` to see version:   
``` terminal
cmd
ver
Microsoft Windows [Version 10.0.18363.535]
```
(If older than 535, like 10.0.18363.476, you may need to install update [KB4530684](http://www.catalog.update.microsoft.com/Search.aspx?q=KB4530684)).

Then Rclick start -> Settings -> Updates -> Advanced options. Turn off first 3 items, turn on the 4th:
![turn-off-updates.png](https://github.com/porteusconf/kiosk/blob/6464f4a58d9c0ff5292c0a41f930457656515fff/images/turn-off-updates.png?raw=true)

* Connect ethernet cable. In network, Rclick "Network...", Properities -> Set as metered. On site, we'll want to also set every wifi network to metered. Finally, select "forget" and/or un-check "automatically connect when in range" for every wifi *except* DogwoodTech. Once every wired and wireless connection is set to metered, downloads of *windows* updates will be prevented, so do this only once all the updates and steps above are finished. (Non-microsoft software, like Google Chrome and Adobe Acrobat Reader DC will still be able to be updated, even on metered connections.