## **Syncthing**

Retro Game Corps has made an awesome guide for Syncthing! Find it [here](https://retrogamecorps.com/2024/08/11/guide-using-syncthing-with-retro-handhelds/#spruceOS).

## **Boxart Scraper**

Release Version 2.1 has the ability to scrape boxart for your game library! The App is still in development but we wanted to get it out as soon as we could. Currently it is missing a few systems but we are adding them as fast as we can. The next release will have an updated Boxart Scraper App.

## **WiFi File Transfer**

This allows you to manage your files wirelessly. You can upload, download, move and delete files all using your internet browser.

1. Connect to WiFi ([update your firmware first!](https://github.com/spruceUI/spruceOS/wiki/Updating-Firmware-and-Unbricking-an-A30)). 

2. Select WIFI FILE TRANSFER in the App menu. It should now say "WIFI FILE TRANSFER - ON".

3. Go to your Settings menu and look at the WiFi tab, it will show an IP address.

4. In your internet browser type your IP address from step 4 followed by ":8080" and press Enter. 

**It should look like this: XXX.XXX.X.X:8080 or XX.X.X.XXX:8080.**

**The Username is "spruce" and the password is "happygaming"**

In your browser, you will see a screen like this:

![Screenshot 2024-08-27 164017](https://github.com/user-attachments/assets/842b457a-daa5-45be-9824-c90014dc3e84)


## **SSH**

SSH (secure shell) gives a direct look into the Linux brain of your A30. This is mostly only useful for devs and tinkerers, but it’s there if you’d like to take advantage of it (thanks FragBait79!)

Setup Instructions (Windows):

1. Install putty on your computer: https://the.earth.li/~sgtatham/putty/latest/w64/putty-64bit-0.81-installer.msi

2. Connect your A30 to WiFi, and make note of its IP address. Then, run the SSH app on your A30 to enable the service.

3. Launch putty. Type your A30’s IP address into the box, and make sure SSH is checked.

4. (Optional) You can save your IP for next time to make it quicker: just type “Black A30” or whatever in the “Saved Sessions” box and click Save.

5. Click Open. A command line pops up, and you log in using username `root` and password `tina`. *clackity hacker key noises* “I’m in!”


## **Boot Logo**

Using this and changing your boot logo is at your own risk.

The logos included have been tested and will not brick your A30. The app will also recognize a logo that is not the correct size and prohibit you from running the app and bricking your A30. 

Place your bootlogo.bmp file within the "BootLogo" folder. Run the app to change your boot logo with the file you put in the Bootlogo App folder.

**App>BootLogo>bootlogo.bmp**

Please use with EXTREME CAUTION if you are using [your own custom made boot logo.](https://github.com/spruceUI/spruceOS/wiki/Creating-a-Custom-Boot-Logo!)

## **Emu Fresh**, see [Adding Games!](https://github.com/spruceUI/spruceOS/wiki/Adding-Games!)

This scans your Roms folders for content and loads each system with games present into the Games menu.

Emu Fresh also refreshes your roms list at the same time!

After you add games or videos to your Miyoo A30 go to Apps and select Emu Fresh, that's it! Your games will now show, easy right?

## **File Management**

This program (AKA Dingux Commander) can be used to navigate, view, edit, move, copy and delete files directly using the A30.


## **Random Game**

There are actually two versions of this App on spruce. One is in the App menu and the other is in the X menu in the Game list. Their function is extremely simple.

For the App version simply press A on it and it will boot a random game directly.

For the X Menu version press X while you are in the Game List (like you are changing core or CPU speed) and select Random Game. This will bring you to a random spot in the list giving you the option to boot the game or not.




## **Miyoo Gamelist**

This will scan every console subfolder for the gamelist.xml file and will generate a miyoogamelist.xml.

It cleans up game names removing ( )'s and [ ]'s from appearing.


## **PICO-8**

Pico8 Dat and Dyn (from RasberryPi version) files should be placed into the bin folder.

**App>PICO>bin**

## **Recents**

This is a switch that turns ON/OFF the Recents Tab on the main spruce menu.

## **Retroarch**

This gives you access to Retroarch and lets you change settings etc. If you are not familiar with Retroarch you should not use this at all.


## **Retroarch Expert Mode**
This toggles ON/OFF Retroarch Expert Mode (REM), removing the in-game menu and making spruce be more Retroarch-centric.

If you do not have a great understanding of how to set up hotkeys or adjust settings in Retroarch you do not want to use this mode.

Retroarch can be difficult to understand and use... don't just take my word for it: 

**"It's very clunky and overwhelming."** *-Jim Gray*

## **Real-Time-Clock (RTC)**

RTC is supported on the A30! Using this App will let you set the date and time.

## **LED Control**

This App has three modes: LED - ON, LED - OFF and LED - ON IN MENU ONLY.

This controls the behavior of the LED, spruce comes standard with LED - OFF.

# **Deprecated Apps**

If you’ve found yourself struggling with one of these apps: update your friggin’ spruce!

## **Icon Fresh**

This sets the icons from the current theme as the default icons for any theme you choose. 

To use the App, first change the theme (Settings>Themes) to the one that has the icons you want, then run Icon Fresh.

You can now change to any Theme and the new icons will still be applied.

***


**[Spruce Installation Instructions](https://github.com/spruceUI/spruceOS/wiki/Installation-Instructions)**


***

 
**[Updating to the Latest Release](https://github.com/spruceUI/spruceOS/wiki/Updating-to-the-Latest-Release)**


***


**[Adding BIOS!](https://github.com/spruceUI/spruceOS/wiki/Adding-BIOS!)**


***


**[Adding Games!](https://github.com/spruceUI/spruceOS/wiki/Adding-Games!)**


***

**[Arcade and MAME Explained!](https://github.com/spruceUI/spruceOS/wiki/Arcade-and-Mame-Explained!)**

***


**[Using Apps!](https://github.com/spruceUI/spruceOS/wiki/Using-Apps!)**


***


**[Having Problems with spruce?](https://github.com/spruceUI/spruceOS/wiki/Having-Problems-with-spruce%3F)**


***


**[FAQ](https://github.com/spruceUI/spruceOS/wiki/FAQ)**


***


**[Updating Firmware and Unbricking an A30](https://github.com/spruceUI/spruceOS/wiki/Updating-Firmware-and-Unbricking-an-A30)**


***


_**Need More Help?**_

Find us on Reddit at [r/MiyooMini](https://www.reddit.com/r/MiyooMini/)

or

DM me at [u/SundownerSport](https://www.reddit.com/user/sundownersport/) I am happy to help one on one.