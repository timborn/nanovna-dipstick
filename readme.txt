### NB time entries, most recent on top

Sun Dec 13 09:46:36 MST 2026
----------------------------
installed Lite 0.16.  ASW

Sat Dec 12 07:18:59 MST 2026
----------------------------
DipStick Lite 0.15 came out this morning.  Load and test.

1. https://github.com/HamRadioDude/NanoVNA-DipStick/releases/tag/lite-0.15
2. put device into DFU mode using menu
3. dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D NanoVNA-H_DipStick-Lite-0.15.bin 
   Some slightly concerning msgs went by from dfu-util:

   dfu-util: Warning: Invalid DFU suffix signature
   dfu-util: A valid DFU suffix will be required in a future dfu-util release

   Determining device status...
   DFU state(10) = dfuERROR, status(10) = Device's firmware is corrupt. It cannot return to run-time (non-DFU) operations
   
   As it appears to have worked I don't think the messages are harmful.


Fri Dec 11 10:24:23 MST 2026
----------------------------
Vasilli shared YouTube of a guy with firmware for NanoVNA that looks 
very useful, called 'DipStick'.

https://www.youtube.com/watch?v=e7sSePDH8Os
https://github.com/HamRadioDude/NanoVNA-DipStick

I have a NanoVNA-H, which looks like it should be able to use
the 'lite' firmware.

Step 1: make a backup!
Using the menu on NanoVNA was able to backup to MSFAT formatted SDCard.
3274710C.BIN
Also took photos of front and rear of NanoVNA-H, as well as the
version screen and config / expert settings.

Step 2: get the new firmware
Current version: WAS Lite 0.11 -- he changed it on me while I was 
downloading things!

Current version: Lite 0.12 (experimental, pre-release on the Releases 
page; tested on a real 2.8" H through the Smith file below). 

firmware - https://github.com/HamRadioDude/NanoVNA-DipStick/releases#release-lite-0.12
manual - https://github.com/HamRadioDude/NanoVNA-DipStick/blob/main/doc/DipStick-Lite-User-Manual.pdf

Plug in NanoVNA using USB-C cable that can do both power and data.
On a mac the new device shows up like this:
	/dev/cu.usbmodem4001

brew install dfu-util

Make (another) backup, this time using dfu-utils.  
dfu-util -d 0483:df11 -a 0 -s 0x08000000:262144 -U h4-backup.bin

>>>>
MaxiMini:nanovna-dipstick timborn$ dfu-util -d 0483:df11 -a 0 -s 0x08000000:262144 -U h4-backup.bin
dfu-util 0.11

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2021 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to http://sourceforge.net/p/dfu-util/tickets/

Opening DFU capable USB device...
Device ID 0483:df11
Device DFU version 011a
Claiming USB DFU Interface...
Setting Alternate Interface #0 ...
Determining device status...
DFU state(10) = dfuERROR, status(10) = Device's firmware is corrupt. It cannot return to run-time (non-DFU) operations
Clearing status
Determining device status...
DFU state(2) = dfuIDLE, status(0) = No error condition is present
DFU mode device DFU version 011a
Device returned transfer size 2048
DfuSe interface name: "Internal Flash  "
Upload	[============             ]  48%       126976 bytesdfu-util: dfuse_upload: libusb_control_transfer returned -9 (LIBUSB_ERROR_PIPE)
>>>>>

This did not go well.  The output file is 131,072 bytes, which is 128KB.
NanoVNA-H is a 128KB machine, so adjust the command line as follows:
dfu-util -d 0483:df11 -a 0 -s 0x08000000:131072 -U nanovna-h-backup.bin

That worked, and it was byte-for-byte identical to the firmware backup
I had made through the stock UI using an SDCard.

Step 3: flash new firmware

>>>>>
MaxiMini:nanovna-dipstick timborn$ dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D NanoVNA-H_DipStick-Lite-0.12.bin 
dfu-util 0.11

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2021 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to http://sourceforge.net/p/dfu-util/tickets/

dfu-util: Warning: Invalid DFU suffix signature
dfu-util: A valid DFU suffix will be required in a future dfu-util release
Opening DFU capable USB device...
Device ID 0483:df11
Device DFU version 011a
Claiming USB DFU Interface...
Setting Alternate Interface #0 ...
Determining device status...
DFU state(2) = dfuIDLE, status(0) = No error condition is present
DFU mode device DFU version 011a
Device returned transfer size 2048
DfuSe interface name: "Internal Flash  "
Downloading element to address = 0x08000000, size = 95328
Erase   	[=========================] 100%        95328 bytes
Erase    done.
Download	[=========================] 100%        95328 bytes
Download done.
File downloaded successfully
Submitting leave request...
Transitioning to dfuMANIFEST state
>>>>>

When completed, device rebooted to new firmware.
Now to test/play.  Woot!
