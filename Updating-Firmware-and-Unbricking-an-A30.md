

**INSTRUCTIONS FOR UNBRICKING AND UPDATING FIRMWARE ON AN A30**

_We have taken great care to ensure that the Firmware Updater App is safe to use, please use caution when using it and follow all written instructions._

_We are not responsible for damage to your device. You must use spruce and its features at your own risk._

***

## **Updating Firmware**

*NOTE FOR 3.0.0 AND HIGHER*

There is an automatic App for updating your firmware. If you see this in your App list it means you need to update it. Follow the prompts and you will be done before you know it!

## Manual Firmware Updating

1. [Download](https://github.com/spruceUI/spruceOS/releases/download/MiyooFWfixesWiFi/miyoo282_fw.img) the Firmware.

2. Format a spare microSD card to FAT32.

3. Copy+Paste the Firmware onto the microSD card.

4. Eject the card and insert it into your A30.

5. Plug it into a charging brick, NOT A COMPUTER.

6. Turn it ON by holding the power button (there will be a little Rocket Ship and a loading bar) and wait for it to finish. It will turn OFF on its own.

7. Eject and set aside the firmware microSD card and reinsert your spruce card into your A30.

## **Firmware Updater App**
### Requires Spruce v3.0.0 & Above

Starting with spruce v3.0.0 we are now including a firmware updater app that will detect if you aren't on the latest firmware. You'll know this is you if in the app section you see `A Firmware Update Available` alongside your other apps.

Running this will setup the firmware so it's available for the A30 to use on next boot and should give you instructions to prepare for the firmware update. One of the most important being your device needs to be plugged in for the Miyoo A30 to run the firmware update.

***

## **Unbricking an A30**

1. [Download](https://github.com/spruceUI/spruceOS/releases/download/UnbrickerImage/spi_burn_20240402.img) and Extract the Unbricker Image.

2. Using Rufus, flash the Unbricker as a bootable image onto a fresh microSD card formatting it to FAT32.

3. Eject your card and insert it into your A30.

4. Plug your A30 into a charger and power it on. The Miyoo boot logo will appear and then get fuzzy side to side slowly covering the entire screen. It is totally normal, it looks scary. DO NOT POWER IT OFF AT ANY POINT DURING THIS PROCESS. It will eventually turn itself off. 

![Screenshot 2024-11-20 175821](https://github.com/user-attachments/assets/66211e1a-372e-49cc-974c-94d51dbf0e29)

5. Power on the A30.

6. Install spruce (or reinsert your old spruce card) and update the Firmware (version 3.0.0 and above have a built in firmware updater app).

***

## **Having issues with your microSD card?**

Here's how to fix it!

Try [this](https://www.sdcard.org/downloads/formatter/) Formatting tool on "Quick" mode. Afterwards format to FAT32 as you would normally and install spruce. It's working like MAGIC getting seemingly dead SD cards working again on the A30!


***


Thank you Shauninman and e1000 for all your help!
