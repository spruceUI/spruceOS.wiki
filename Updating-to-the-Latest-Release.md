

![Update meme](https://github.com/user-attachments/assets/dd621a54-b836-4399-bb51-1df6b1a75f91)

## Updating to the Latest Release:

Updating will allow you to carry over any Save, ROM and BIOS files you have already written onto your microSD card vastly shortening the time required versus a full fresh installation. This entire process will only take a few minutes.

# EZ Updater for spruce  versions 2.3.0 and below

We now have an auto updater package available with the 3.0.0 release. This will update you to the latest version and keep all your user data.

1. Download the "EZ.Updater.spruceVx.x.x.zip" from the [Latest Release](https://github.com/spruceUI/spruceOS/releases).
2. Place files onto the card:
- Windows users should extract the `.zip` directly onto your microSD card allowing files to overwrite when prompted.
- Mac users should copy the contents of the `.zip` onto the root of the microSD card and **merge** files when prompted.
3. Turn on your A30.
4. Go to the `"Apps" section and find the "EZ Updater" app and click on it.

It will go through the update process automatically! After it runs and a successful backup of your data it will update and shutdown your device. All you need to do is turn it back on and you're on the latest version of Spruce. It is as EZ as that!

For more detailed information, error explanations, and FAQs you can check the `readme.txt` on the [AutoUpdater repository](https://github.com/spruceUI/AutoUpdater).

# EZ Updater for spruce versions 3.0.0 and above

1. Download the "spruceVx.x.x.7z" from the [Latest Release](https://github.com/spruceUI/spruceOS/releases).
2. Copy/paste this file directly onto the root of your microSD card. **DO NOT EXTRACT THIS FILE**
3. Turn on your A30.
4. Go to the "Apps" section and find the "spruce Updater" app and click on it.

It will go through the update process automatically! After it runs and a successful backup of your data it will update and shutdown your device. All you need to do is turn it back on and you're on the latest version of Spruce. It is as EZ as that!

# Manual Update Instructions

If you wish to manually update or something went horrifically wrong with your auto update process these steps can be followed to manually update.

**There are too many possible configuration changes possible to have this process preserve custom settings for advanced users.**

**Spruce is intended to be simple and accessible to beginners, advanced users with lots of changes should proceed with caution or just accept that you might need to redo your custom settings.** 

## Windows

1. Download the latest spruce release.

>(optional) Copy and save back ups of a few things, see [below.](https://github.com/spruceUI/spruceOS/wiki/Updating-to-the-Latest-Release#files-to-back-up-if-you-want)

2. On your microSD card **DELETE EVERYTHING EXCEPT** "`Roms`, `Saves`, and `BIOS`".

3. Open File Explorer and navigate to the latest release .zip.

4. Right-click it and select "extract all".

5. Extract the .zip directly onto the microSD card.

6. When prompted, allow the new files to replace the existing ones.

> (optional). Paste your backup files back in.

7. After this has finished you can eject the microSD card from your computer an insert it into your device.

![replace](https://github.com/user-attachments/assets/58372377-12e6-4441-bda0-1aa1ffca2b41)

## Mac

1. Download the latest spruce release.

2. Insert your microSD card into your computer.

>(optional) Copy and save back ups of a few things, see [below.](https://github.com/spruceUI/spruceOS/wiki/Updating-to-the-Latest-Release#files-to-back-up-if-you-want)

4. On your microSD card **DELETE EVERYTHING EXCEPT** `Roms`, `Saves`, and `BIOS`".

5. SHOW HIDDEN FILES by pressing Command + Shift + . (Period).

6. Navigate to the `spruceVX.X.zip` and double-click it (it will extract it automatically).

7. Copy/paste the **ENTIRE CONTENTS** of the extracted spruce release onto your microSD card. You will get a few prompts, always select "Merge"

>(optional). Save a copy of the Syncthing `launch.sh`. Paste your backup files in. Paste in the new `launch.sh`.

8. Use an App like CleanEject (https://www.javawa.nl/cleaneject_en.html) to eject and clean the junk .dot files from your microSD card.

<img width="418" alt="merge" src="https://github.com/user-attachments/assets/5f83bcd3-d2fe-4a1d-a944-58ce2db53bad">

## Important Note:

The .config and .temp_Update files might be hidden. **YOU MUST SHOW HIDDEN FILES**.

## Files to Back Up if you want

#### PPSSPP Saves and configs:

`.config/ppsspp/PSP/SAVEDATA`

`.config/ppsspp/PSP/SYSTEM`


#### Syncthing configuration:

`App/Syncthing/confg`


#### NDS Saves:

`Emu/NDS/backup`

`Emu/NDS/savestates`


#### RetroArch config:

`RetroArch/retroarch.cfg`
