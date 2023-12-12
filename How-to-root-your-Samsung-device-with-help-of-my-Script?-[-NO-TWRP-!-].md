## Requirements : PC, USB Cable, :brain: 

### Patching Process

01. First, download the "required files for Magisk" using my [script](https://github.com/ravindu644/Scamsung). (Located in your Google drive > output)
02. Extract the ZIP and copy the TAR to your desktop.
03. Copy the extracted TAR to your phone's internal storage.
04. [Download and Install the Latest Magisk APK from here.](https://github.com/topjohnwu/Magisk/releases)
05. Open Magisk and check your "Ramdisk" status.
- if it is yes, then no need to worry. If it is "no", we need some additional steps to do, so I'll mention them at the end of the script. Just follow the below steps respectively.
06. Press the first "Install" button at the top of the Magisk > Select and Patch a file.
- If your device doesn't have a ramdisk, you will see a option called "recovery mode" and don't worry about it. all are fine.)
07. Now choose the TAR file in your storage and Magisk will patch the TAR for the root.
08. The Patched file is located in the "Downloads" folder in your storage. So, Kindly copy that "Magisk_patched_xxxx.tar" to your PC.

### Bootloader Unlocking Process -Old phones like J and Old A series.
01. Open settings > about phone > software information and tap the build number for 7 times.
02. Once developer options are enabled, simply go to the developer options and Tick "OEM Unlocking" and "USB Debugging".

## 💥 Download mode key combinations.
01. Phones with a bixby button :
- Power off the phone.
- Press and hold both volume down and bixby key > plug to your pc while holding the keys.

02. Phones with a home button
- Turn off the phone.
- Press and hold Volume Down + Home + Power button together for a few seconds.

03. Normal phones 😌.
- Turn off the phone.
- Press and hole both volume keys while connecting to the pc. 
<hr>

### Bootloader Unlocking Process - New Devices.

01. Make sure OEM Unlock and USB debugging is ON in developer settings.
02. Turn off the phone.
03.  Enter the Download mode.
04. Long press vol up, then confirm you want to unlock bootloader (this is needed one time only)

* Please be aware all your data will be erased including internal storage and phone will reboot!!

05. Let the phone boot normally, you must connect to internet >  pass the setup and turn on developer options and make sure OEM Unlock is enabled and greyed out in order to unlock RMM ;)

06. Enable USB debugging again and put the device to the download mode > press "volume up key" to enter the download mode.
10. Once you entered the download mode, you will see a logo called "Downloading".

### Flashing/Rooting Process.

01. Download > extract > and install the necessary files for flashing : [Link 1](https://cloud.ravindu-deshan.workers.dev/0:/Samsung%20Tools%20for%20flashing%20-%20Ravindu%20Deshan.zip) , [Mirror](https://drive.google.com/file/d/10XM_j-ZOMXOTTJoqkJ_BoNDEpfPeQSmf/view?usp=sharing), Or download "Odin" and "Samsung USB drivers" from google.
02. After installing USB driver, Open ODIN.
03. Click the "AP" slot in Odin > Choose the magisk_patched_XXXX.tar.
04. Make sure "Auto reboot" is enabled in ODIN's options.
05. Start the Flashing process and the device will reboot.
06. If you saw a message like "Unable to start android" in android recovery, only thing need to do is "Wipe data/ factory reset" via recovery.
07. Once your system is booted, you must connect to the internet and setup the device normally.
08. Then, install the Magisk app and you will see, your device is rooted.

### Debugging process.

01. If the system is boot looping, do a "Wipe data/ factory reset" via recovery.
02. If you see a blue message like "unable to verify vbmeta", [use this tool to get rid of it](https://t.me/Logs_R/60) or flash stock vbmeta.img from my "Base files zip". (extract only the vbmeta.img > make a tar using 7zip > flash in ap block).
03. if Nothing worked, flash the Base files.tar" and setup your phone, try to patch the tar using an another Magisk fork like Magisk delta).

### For devices without a ramdisk : https://topjohnwu.github.io/Magisk/install.html#magisk-in-recovery

### ⚠️ Escaping from VBMETA error message :

01. Search in google "How to enter download mode in your_device_name", and note down the key combinations.
02. Connect your phone to pc.
03. Press and hold vol down and power buttons for 7 secs.
04. Once the screen went black, press keys to enter the download mode immediately within 1ms 😅

The device should reboot into the download mode without any red warns. Then you can flash whatever you want.

Written by [@SamsungTweaks](https://t.me/SamsungTweaks)