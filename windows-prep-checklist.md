Note: "Rclick" means to right-click on an item (that is, with right button of mouse or trackpad).

* Google-> ... -> Help -> About (let it update if it wants). Version should be 79.x or newer (*not* 78.x)

* Open any pdf file on desktop. Should open in "Adobe Acrobat Reader CF" -> Help -> Check for updates.
Should be [20]19.021.2058 or newer.

* Verify windows version is 10.8.18363.535 (or newer): Rclick Start -> Windows PowerShell (admin) -> ```cmd```   
(If older than 535, like 10.0.18363.476, install update [KB4530684](http://www.catalog.update.microsoft.com/Search.aspx?q=KB4530684))
``` terminal
cmd
Microsoft Windows [Version 10.0.18363.535]
```
* Rclick Start (search) Printers -> Rclick on the HP printer (if any) -> Set as default 
* Rclick Start (search) Mouse Settings -> Additional Mouse Settings -> Right-most tab. Enable any options to "show in taskbar (or in system tray)". If you see it, enable any option to similar to "Disable internal pointing device when external usb pointing device (aka "a mouse") is attached"

![disable-tpad-when-mouse-plugged-in.png](https://github.com/porteusconf/kiosk/blob/master/images/disable-tpad-when-mouse-plugged-in.png?raw=true)

* Rclick start -> Settings -> Updates -> Advanced options. Turn off first 3 items, turn on the 4th:
![turn-off-updates.png](https://github.com/porteusconf/kiosk/blob/6464f4a58d9c0ff5292c0a41f930457656515fff/images/turn-off-updates.png?raw=true)
