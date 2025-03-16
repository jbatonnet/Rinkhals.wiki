Check this page to better understand what is Rinkhals and how it works: https://github.com/jbatonnet/Rinkhals/wiki/Rinkhals-%E2%80%90-How-does-it-work%3F

## Rinkhals installation

- Make sure your printer firmware is supported (as described on the home page and on the releases page)
- Format a USB drive as FAT32
- Create a directory named **aGVscF9zb3Nf**
- Download the version of Rinkhals you want to install from the [Releases](https://github.com/jbatonnet/Rinkhals/releases)
- Copy the **update.swu** file in the **aGVscF9zb3Nf** directory
- Plug the USB drive in the printer
- You should hear a beep, meaning the printer detected the update file
- After about 20 seconds (the time for the printer to prepare the update), you will see a progress bar on the screen
    - If the progress bar turns green and you ear 2 beeps, the pritner reboots and Rinkhals is installed
    - If the progress bar turns red and you ear 3 beeps, the installation failed but everyhting should still work as usual. You will then find more information in the **aGVscF9zb3Nf/install.log** file on the USB drive

### Special note for Kobra 2 Pro [Mainbord Trigorilla Spe **B** v1.0.x] with Firmware 3.1.4

There are a number of issues with stock firmware 3.1.4 on the Kobra 2 Pro. You will need to downgrade to firmware 3.1.2.3 in order to install Rinkhals.

Follow those steps to downgrade to 3.1.2.3:
 - Download firmware from here: https://1drv.ms/f/s!Ag-0E4JXrqAlwbwl1zK9Le15gYv0sA?e=v2YMPT
 - Format a USB drive as FAT32
 - Create a directory named **update**
 - Rename **K2P_3.1.2.3.swu** to **update.swu**
 - Copy the **update.swu** file in the **update** directory
 - Plug the USB drive in the printer
 - Go to "About Machine" in the printer menu
 - Click on the arrow next to the version number
 - Confirm, wait for the installation to complete
 - Then follow the Rinkhals installation steps listed above
 
## Stock firmware installation

Stock firmwares are available over there: https://1drv.ms/f/s!Ag-0E4JXrqAlwbwl1zK9Le15gYv0sA?e=v2YMPT
TODO

## How does Rinkhals work with official updates?

TODO

