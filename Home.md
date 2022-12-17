# Rectify11
Rectify11 is a project aiming to fix the inconsistencies that Microsoft has not fixed, and make it's experience better. 
## FAQ
### PC Bootlooping at Stage 1
Boot your computer using a windows installation medium, open command prompt (shift+f10) open regedit, click on HKEY_LOCAL_MACHINE, click file in the menu and select Load hive. Then navigate to [drive where you have windows 11 installation]:\windows\system32\config, select the SYSTEM file, put any random name then click ok. Then expand the randomly named key and select Setup. On the right side, make every REG_DWORD 0, make CmdLine blank then reboot. It should hopefully fix.
### Background is non-transparent on certain apps (Known software issues: GameBar, PowerToys.PowerOCR)
Add a process rule by the name of the process
![image](https://user-images.githubusercontent.com/87585714/208217155-dff84cde-3f22-45af-9673-12627c8bc3a1.png)
![image](https://user-images.githubusercontent.com/87585714/208217145-83d3e264-9488-4dda-9b61-d32ffb8fba8a.png)
Settings should be set to something similar to the screenshot below
![image](https://user-images.githubusercontent.com/87585714/208217163-937fe813-960a-4dd1-9b11-d7fab5e6e7c4.png)
### Is it safe to update Windows 11 with Rectify11 Installed?
Yes it is. Rectify11 is completely ok with updates. Security updates and bug fixes will not overwrite any Rectify11 files. For feature updates, you will have to reinstall Rectify11 but does not break any elements (except for R11, of course) of your Windows copy.