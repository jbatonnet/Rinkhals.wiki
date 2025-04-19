### My printer is stuck with error 11407

GoKlipper is not starting properly, it's most likely due to a printer configuration issue. Please Check the information in https://github.com/jbatonnet/Rinkhals/wiki/Rinkhals-%E2%80%90-Printer-configuration#i-got-11407-or-my-printer-doesnt-boot-anymore

### After installing Rinkhals, the camera doesn't work in Anycubic apps

The camera cannot work both in OctoApp / Mainsail / Fluidd and Anycubic apps at the same time.
Rinkhals uses mjpg-streamer by default (available as an app). When the app is started and enabled, the camera will be available in OctoApp, Mainsail, Fluidd and other Moonraker clients. You have to disable and stop the app to make the camera work in Anycubic apps.

### I cannot see my camera in OctoApp / Mainsail / Fluidd

First, make sure the mjpg-streamer app is enabled as described above. Then you will need to add your camera in Mainsail or Fluidd for it to be available in other apps. Default settings will work.

### How to make Spoolman work?

Follow this guide: https://github.com/utkabobr/DuckPro-Kobra3/issues/54#issuecomment-2540040852
The code modifications are already in Rinkhals.