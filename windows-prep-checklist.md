Note: "Rclick" means to right-click on an item (that is, with right button of mouse or trackpad

* Do a 2-minute short self-test of the drive with Gsmartcontrol. (Install the  [Windows 64-bit Installer](https://gsmartcontrol.sourceforge.io/home/index.php/Downloads). If it says "read failure" (as shown on right below, then we need to replace the drive, so set the pc aside for IT, and proceed no further. But, if  it says "completed  without  error" then proceed. ![read-failure](https://github.com/porteusconf/kiosk/raw/master/images/new-ssd-replaces-hd-with-read-failure.PNG)

* Connect to un-metered internet so we can upgrade win10, if need be, to a supported version (like 20H2, 21H1, or 21H2). Rclick Start -> (search for and then run): WINVER  and in the "Windows10" window the version should have an H, such as 20H2, 21H1, or 21H2. If it is 20H2, you do not need to upgrade to 21H1 nor 21H2. Or if 21H1 you do not need to upgrade to 21H2.

If version has no "H" in it you need to upgrade windows. Quickest way: ~~Insert DVD marked win10-64~~ or usb-flash-drive with win10-installer, then Setup.exe. (As of 2017, Windows-10 installer no longer fits on a single-sided DVD.) Choose to do updates, and for "Choose what to keep" select "Data and Apps". Takes 15-30 minutes. Whether usb-upgrade worked or not, keep checking for and installing updates until there are no updates left to do, typically taking 15-45 minutes (or much longer if usb-upgrade failed and you have to get the major-upgrade from Settings > Updates). Note: you can do most of steps below while updates are installed in background.

* Google Chrome -> ... -> Help -> About (let it update if it wants). Google Chrome gets a new version about every 4 weeks. You can see what the newest current version is at [https://www.whatismybrowser.com/guides/the-latest-version/chrome](https://www.whatismybrowser.com/guides/the-latest-version/chrome). 

* Chrome: Settings (3 dots at upper right) -> Home add 4th tab [https://bit.ly/vitahelp](https://bit.ly/vitahelp)  
Anyone know if this is correct link for folks managing appointments: [https://account.appointment-plus.com/ap/ap_admin_v2/login.php?_ga=2.182071527.1515330467.1512426601-262300478.1512426601](https://account.appointment-plus.com/ap/ap_admin_v2/login.php?_ga=2.182071527.1515330467.1512426601-262300478.1512426601) That is, do they use https://account.appointment-plus.com/ to manage appointments?

* Ric's bookmarks. Download and save [VITA-Prep-Bookmarks-FS2020.html](https://raw.githubusercontent.com/porteusconf/kiosk/master/images/VITA-Prep-Bookmarks-FS2020.html) file. Newer file may be [here on gdrive.](https://drive.google.com/file/d/1UCpjiYRkePG6ktbirF3p5dTs9LEKKHzI/view?usp=sharing) In Chrome > Select Settings > Bookmarks > Import bookmarks and settings.  Choose "Bookmarks HTML File" and click "Choose File".  Select the file you downloaded.  Insure the "Show bookmarks bar" is on and click "Done". 

* Download [OrangeVITA-computers.pdf](https://github.com/porteusconf/kiosk/raw/master/images/OrangeVITA-computers.pdf) to desktop. Should open in "Adobe Acrobat Reader DC" -> Help -> Check for updates.
Should be [20]19.021.2058 or newer. If on desktop, delete old "Orange Vita Computer...[Usage TY2018].pdf file.

* Rclick Start (search) Printers -> Rclick on the HP printer (if any) -> Set as default
 
* Rclick Start (search) Mouse Settings -> Additional Mouse Settings -> Right-most tab. Enable any options to "show in taskbar (or in system tray)". If you see it, enable any option to similar to "Disable internal pointing device when external usb pointing device (aka "a mouse") is attached"

![disable-tpad-when-mouse-plugged-in.png](https://github.com/porteusconf/kiosk/blob/master/images/disable-tpad-when-mouse-plugged-in.png?raw=true)

* Once windows has no more updates to do, restart. After restart, the verify windows version is 10.8.18363.535 (or newer): Rclick Start -> (search for and then run): WINVER  and in the "Windows10" window the version should have an H, such as 20H2, 21H1, or 21H2.


Then Rclick start -> Settings -> Updates -> Advanced options. Turn off first 3 items, turn on the 4th:
![turn-off-updates.png](https://github.com/porteusconf/kiosk/blob/6464f4a58d9c0ff5292c0a41f930457656515fff/images/turn-off-updates.png?raw=true)

* Connect ethernet cable. In network, Rclick "Network...", Properities -> Set as metered. On site, we'll want to also set every wifi network to metered. Finally, select "forget" and/or un-check "automatically connect when in range" for every wifi *except* DogwoodTech. Once every wired and wireless connection is set to metered, downloads of *windows* updates will be prevented, so do this only once all the updates and steps above are finished. (Non-microsoft software, like Google Chrome and Adobe Acrobat Reader DC should still be able to be updated, even on metered connections.