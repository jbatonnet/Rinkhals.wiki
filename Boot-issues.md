References:
- Firmware flashing: https://github.com/Bushmills/Anycubic-Kobra-3-rooted/discussions/5#discussion-7091124
- Cable build: https://github.com/Bushmills/Anycubic-Kobra-3-rooted/discussions/5#discussioncomment-10443776
- Partition modification: https://github.com/Bushmills/Anycubic-Kobra-3-rooted/discussions/5#discussioncomment-11320579


# Boot issues recovery

If you messed up your file structure playing with your printer, you might end up (soft) brickign your printer. In my situation, my printer refused to start, only showing the Anycubic logo with an empty progress bar but nothing more. Some of the system files needed to start were missing, without any possibility of using SSH or ADB in software.

It is possible to recover from this situation and restore the partitions to a bootable state.

XXX

You will need to build a special USB cable and access to a Linux machine (Windows might work but neither confirmed nor documented yet).


## Cable build

The motherboard has USB firmware access using a JST MX / Molex PicoBlade 1.25mm pitch connector. You will need to build a cable to make it usable using a classic USB-A or USB-C connector.

If you want to use a USB-C female connector, you will need to use a USB-A to USB-C cable to connect to your computer. USB-C to USB-C might not work properly.

- Get a JST MX / Molex PicoBlade 1.25mm pitch connector
    - https://www.amazon.com/dp/B0CJJLJ7FP
    - https://www.amazon.ca/dp/B09DYLY95R
- Get a USB-A male or USB-C female breakout connector
    - https://www.amazon.ca/dp/B0CD7X1FFF
    - https://www.amazon.ca/dp/B07R6GNQK4

Follow the wiring shown in the pictures. Beware, the colors don't mean anything here and your cable colors may vary. Here:

- Red is VCC
- Black is Data (-)
- Yellow is Data (+)
- White is GND

![cable_usb_zoom](https://github.com/user-attachments/assets/2033f135-bb68-4aad-a02c-ef6f397b45d8)
![cable_jst_zoom](https://github.com/user-attachments/assets/3c696f0e-4fcb-4ab3-bb34-fc52b2ac6921)


## Motherboard preparation

Then you will need to get access to the motherboard. Unscrew the bottom plate of your printer, there are 2 long screws and some clips to access the inside.

Once inside, you will need to disconnect all the wires and cables marked in red in the picture below. They will prevent your computer from recognizing the motherboard properly.
You can leave the screen (in green) plugged in.

![motherboard_annotated](https://github.com/user-attachments/assets/85e10021-a5ad-4029-acca-e7466871210e)

You can see the JST / Molex connector in blue and the serial debug connection in pink.

Make sure all the cables in red are disconnected. During the flash operation, the motherboard will be powered exclusively from the USB connection.


## Computer connection

At this point, you should be able to plug your JST / Molex connector to the motherboard.
Hold the button in orange in the picture and plug the USB connector to your computer.

Now check if the USB device is recognized properly by typing `lsusb`. You should see a Rockchip device with the ID `2207:110c` listed.

Here are a couple of potential issues and solutions:
- Retry the connection process multiple times, it can be flaky. Wait between each attempt
- Don't release the SW2 button (in orange) too quickly
- Depending on your USB-C connector, only one side might work
- Use `dmesg -w` on your computer to have more information

Please note that some computers will simply refuse to recognize the device. For example, my desktop computer refused no matter what cable or Linux distro I used, but my laptop worked the first time.


## Tooling preparation

Now that the connection is working properly, you will need to collect and compile some tools:

- Dependencies:
    - **libusb-1.0**
    - **unzip**
- xrock (https://github.com/xboot/xrock)
    - Copy of needed: [xrock-master.zip](https://github.com/user-attachments/files/18142065/xrock-master.zip)
    - `git clone https://github.com/xboot/xrock`
    - `cd xrock` or `cd xrock-master`
    - `make`
- upgrade_tool (https://wiki.luckfox.com/Core3566/#332-linux or )
    - Copy if needed: [upgrade_tool_v2.17.zip](https://github.com/user-attachments/files/18142066/upgrade_tool_v2.17.zip)
    - `unzip upgrade_tool_v2.17.zip`
    - `cd upgrade_tool_v2.17`
    - `chmod +x upgrade_tool`
- Some rockchip binaries (https://github.com/rockchip-linux/rkbin/tree/master/bin/rv11)
    - Copy if needed:
        - [rv1106_ddr_924MHz_v1.15.zip](https://github.com/user-attachments/files/18142068/rv1106_ddr_924MHz_v1.15.zip)
        - [rv1106_usbplug_v1.09.zip](https://github.com/user-attachments/files/18142073/rv1106_usbplug_v1.09.zip)



## Flashing procedure

### Initialize the connection

Switch the motherboard in the right mode to interact with the computer:
``` sh
$ sudo ./xrock maskrom rv1106_ddr_924MHz_v1.15.bin rv1106_usbplug_v1.09.bin --rc4-off
# This command should return directly
```

Check the connection reading flash information:
``` sh
$ sudo ./upgrade_tool rfi
Using config.ini
Flash Info:
	Manufacturer: SAMSUNG,value=00
	Flash Size: 7456MB
	Block Size: 512KB
	Page Size: 2KB
	ECC Bits: 0
	Access Time: 40
	Flash CS: Flash<0> 
```

### Read / Backup your partitions

Dump the partition layout:
``` sh
$ sudo ./upgrade_tool pl
Using config.ini
Partition Info(parameter):
NO  LBA        Size       Name
01  0x00000000 0x00000040 env
02  0x00000040 0x00000400 idblock
03  0x00000440 0x00000400 uboot_a
04  0x00000840 0x00000400 uboot_b
05  0x00000c40 0x00000200 misc
06  0x00000e40 0x00008000 boot_a
07  0x00008e40 0x00008000 boot_b
08  0x00010e40 0x00018000 system_a
09  0x00028e40 0x00018000 system_b
10  0x00040e40 0x00020000 oem_a
11  0x00060e40 0x00020000 oem_b
12  0x00080e40 0x00100000 userdata
13  0x00180e40 0x00080000 ac_lib_a
14  0x00200e40 0x00080000 ac_lib_b
15  0x00280e40 0x00020000 ac_app_a
16  0x002a0e40 0x00020000 ac_app_b
17  0x002c0e40 0xffffffff useremain
```

Dump all partitions:
``` sh
sudo ./upgrade_tool pl | tee output/partitions.txt
sudo ./upgrade_tool rl 0x00000000 0x00000040 output/env.img
sudo ./upgrade_tool rl 0x00000040 0x00000400 output/idblock.img
sudo ./upgrade_tool rl 0x00000440 0x00000400 output/uboot_a.img
sudo ./upgrade_tool rl 0x00000840 0x00000400 output/uboot_b.img
sudo ./upgrade_tool rl 0x00000c40 0x00000200 output/misc.img
sudo ./upgrade_tool rl 0x00000e40 0x00008000 output/boot_a.img
sudo ./upgrade_tool rl 0x00008e40 0x00008000 output/boot_b.img
sudo ./upgrade_tool rl 0x00010e40 0x00018000 output/system_a.img
sudo ./upgrade_tool rl 0x00028e40 0x00018000 output/system_b.img
sudo ./upgrade_tool rl 0x00040e40 0x00020000 output/oem_a.img
sudo ./upgrade_tool rl 0x00060e40 0x00020000 output/oem_b.img
sudo ./upgrade_tool rl 0x00080e40 0x00100000 output/userdata.img
sudo ./upgrade_tool rl 0x00180e40 0x00080000 output/ac_lib_a.img
sudo ./upgrade_tool rl 0x00200e40 0x00080000 output/ac_lib_b.img
sudo ./upgrade_tool rl 0x00280e40 0x00020000 output/ac_app_a.img
sudo ./upgrade_tool rl 0x002a0e40 0x00020000 output/ac_app_b.img
sudo ./upgrade_tool rl 0x002c0e40 0xffffffff output/useremain.img
# The last one is dumping indefinitely, not sure why yet
```

### Modify the partitions

Expose the dumped partition as a device, for example with **userdata**:
``` sh
$ sudo losetup --find --show output/userdata.img
/dev/loop0
```

The file **/dev/loop0** is now mapped to your parition dump. Now we can mount it to a directory in order to access and modify it.

``` sh
$ mkdir -p _userdata && sudo mount -o rw /dev/loop0 _userdata
```

At this point, the directory **_userdata** is your partition and you can modify the content. Everything is directly flushed to the partition dump, so make sure the original dump is backed up properly.

### Write / Flash the partition

To write a partition back to the motherboard, reuse the offset from the partition list to write the partition at thr right location, for example for **userdata**:

``` sh
$ sudo ./upgrade_tool wl 0x00080e40 0x00100000 output/userdata.img
```


## Restore broken partitions

I uploaded a copy of working partitions to ease the recovery process. It uses 2.3.5.3 firmware and I deleted / changed all the device-specific keys, you will need to provide/restore yours in the files listed below (in the userdata and useremain partitions).

Link to partition backup: https://1drv.ms/f/s!Ag-0E4JXrqAlwbwtxJkvEgvxqJbI4Q?e=vYBveG

### `userdata` partition

I managed to recover form a deletion of everything in the **userdata** partition. This one contains all the startup scripts for your printer to boot and to start Klipper, the UI, everything.

I took the last official update package (2.3.5.3 at the time of writing, it's available from here: https://1drv.ms/f/s!Ag-0E4JXrqAlwbwl1zK9Le15gYv0sA?e=0gnkI7).

- Unzip the .swu file with this password `U2FsdGVkX19deTfqpXHZnB5GeyQ/dtlbHjkUnwgCi+w=`
- Extract the **setup.tar.gz** file
- There is a **update_shell/update_udisk_init.sh** script, responsible (I guess) to initialize everything from the update itself

I then modified the script to use the path of my partition being modified, and removed all the unecessary parts:
``` sh
update_file_path="./update_swu"
to_update_path="./_userdata/app/gk"
to_update_wifi_cfg="./_userdata/wifi_cfg"
to_run_sh_path="./_userdata/app/kenv"
```

I ran the modified script, made sure all the necessary files are present, including specifically:
- /userdata/app/kenv/run.sh
- /userdata/app/gk/start.sh
- /userdata/app/gk/gkapi, gkcam, gklib and K3SysUi
- /userdata/app/gk/device.ini

Check that all your machine-specific files are present:
- **/userdata/app/gk/config/device.ini**
    - [cloud_prod] and [cloud_global_prod] / mechineCode, deviceUnionId and deviceKey should be filled properly
- **/userdata/app/gk/config/device_account.json**
    - deviceId, username and password should be filled properly
    - deviceId must be the same as **/useremain/dev/device_id**
- **/useremain/app/gk/cert1** and **/useremain/app/gk/cert3**
    - Printer-specific certificates

Then I wrote back the partition to the motherboard, plugged everything back, and it worked!

Here is a copy of the modified script I used: [reset_userdata.zip](https://github.com/user-attachments/files/18142084/reset_userdata.zip)

### `useremain` partition

Until I have a proper guide, check: https://github.com/Bushmills/Anycubic-Kobra-3-rooted/discussions/5#discussioncomment-11504611

### Other partitions

The other partitions are directly available from the official .swu files:
- Unzip the .swu file with this password `U2FsdGVkX19deTfqpXHZnB5GeyQ/dtlbHjkUnwgCi+w=`
- Extract the **setup.tar.gz** file
- Extract the **update_ota.tar** file

You will see 5 .img files.
Those are partition dumps of the other partition you can flash using the method above.