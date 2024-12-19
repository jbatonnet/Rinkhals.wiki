# Firmware information


## How to install a firmware

At this point you should have a .swu file, either a stock firmware or a custom one.

- Format a USB drive as FAT32
- Create a new directory
    - If the firmware is based on 2.3.3.9 or later (most firmwares should now), name it **aGVscF9zb3Nf**
    - If it's an older one before 2.3.3.9, name it **update**
- Copy your .swu file in this directory as **update.swu**
- Plug the USB drive in the Kobra 3
- You should hear a beep, meaning the printer detected the firmware file
- Give the printer some time
- Then it should reboot itself. If it doesn't, wait 20~30 minutes then reboot the printer manually
- Once installed, the update.swu file will have been removed from the USB drive, you can check as a confirmation


## My printer shows a 11407 error

Don't worry, you can still re-flash stock firmware and try again.
Here is the full process to recover from this state:

- Reflash the stock 2.3.3.9 firmware (https://1drv.ms/f/s!Ag-0E4JXrqAlwbwl1zK9Le15gYv0sA?e=0gnkI7)
- Do a factory reset from the printer touchscreen (Settings > Device information > System restore)
- Once done, let the printer update itself to 2.3.5.3 or flash the stock 2.3.5.3 firmware
- Then perform the regular installation described above

> [!NOTE]
> Even if you get 11407 using a 2.5.3.5 firmware, you might need to downgrade to 2.3.3.9 to recover. Please follow all the steps listed above
