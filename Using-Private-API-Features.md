# Private API Features

- Send reactions
- Send and receive typing indicators
- Mark chats read on the server Mac
- Create chats
- Rename group chats
- Add / remove participants from group chats
- Send messages
- Send replies (requires MacOS 11+)
- Send message effects
- Send message with subject
- Update pinned chats on the server Mac (requires MacOS 11, higher versions are currently unsupported)

# Installation

In order to get reactions, typing indicators, and other features, you must disable MacOS extra security measures - System Integrity Protection. The reason for this is because Apple does not let us access the internal iMessage code to do things like send reactions if SIP is enabled. When disabled, we can use an app called MacForge to unlock access to these private APIs. In a way, installing MacForge is similar to Jailbreaking your iPhone and installing Cydia.

**Disclaimer**: Installing MacForge/mySIMBL _could_ put your macOS device/server at risk if you are not careful with what you download or install. That said, disable SIP at your own risk! We are not responsible for any damages or issues caused by disabling SIP or using MacForge/mySIMBL.

## Supported macOS Operating Systems

* **Minimum**: 10.13 (High Sierra)
* **Maximum**: None at this time

**NOTE:** M1 Mac support is currently in alpha, please join our Discord if you'd like to try it out!

## Required Software

In order to run the bundle, you will need to install either MacForge or mySIMBL:

* **MacOS 10.13 (High Sierra)**: [mySIMBL](https://github.com/w0lfschild/mySIMBL/releases)
* **MacOS 10.14+ (Mojave and beyond)**: [MacForge](https://www.macenhance.com/macforge)

## Instructions

If you need any additional assistance, please join our [Discord server](https://discord.gg/6nrGRHT)!

**Note:** If you are running a Virtual Machine, I highly recommend taking a snapshot of the VM while it's shutdown before continuing

**Note 2:** Disabling SIP on an M1 machine could potentially disable the ability to run *iOS* apps on your Mac! If this is a feature you depend on, you might not want to use the Private API.

Please ensure you have the latest BlueBubbles server release found [here](https://github.com/BlueBubblesApp/bluebubbles-server/releases)!

Follow the instructions below for your specific macOS version:

<details><summary><b>macOS 10.12 - macOS 10.15 (Sierra - Catalina)</b></summary>

1. Open Terminal on your macOS device
2. Run the following command to disable Library Validation
    * `sudo defaults write /Library/Preferences/com.apple.security.libraryvalidation.plist DisableLibraryValidation -bool true`
        - Enter your password when prompted
3. Run the following commands to force your Mac to reboot into recovery mode:
    * **WARNING**: *DO NOT do this step or step 4-5* if you are running dos1dude's patched High Sierra/Mojave/Catalina. It may temporarily brick your Mac until you reset your NVRAM/PRAM
    * If you _are not_ using VMWare, do the following:
      - **WARNING**: This will instantly reboot your Mac. Save everything before executing this command!
      - `sudo nvram recovery-boot-mode=unused`
      - `sudo reboot recovery`
    * If you _are_ using VMWare, do the following (this is to ensure you do not get stuck in a boot-loop):
      - Shutdown your VM
      - Choose Power on to Firmware from the Virtual Machine menu
      - Select “Enter Setup”
      - Boot from a file
      - Arrow down to Recovery HD
      - Hit enter until you can pick `boot.efi`
      - Select `boot.efi`
      - Hit enter
4. When you are booted into `Recovery Mode`:
    * Click on `Utilities` in the top menu bar
    * Select `Terminal`
    * Type this command and hit enter to disable SIP: `csrutil disable`
5. Restart your macOS device/server
    * Click the Apple logo in the top menu, then click `Restart`
6. Download MacForge or mySIMBL from their official site (depending on your macOS version; links above)
7. Unzip and install the MacForge/mySIMBL app (copy the app to your `Applications` folder as instructed)
8. Download the latest BlueBubblesHelper Bundle for MacForge/MySIMBL (please pay attention to macOS version on the .zip file): https://github.com/BlueBubblesApp/BlueBubbles-Server-Helper/releases
9. If you have not already, unzip the ZIP file containing the `BlueBubblesHelper.bundle`
10. Follow the instructions below for the software you installed in steps 6-7

<details><summary><b>If you installed MacForge</b></summary>

1. Open the `MacForge App`, then drag and drop the `.bundle` file into the `Manage Plug-ins` page/tab. 
    * This will automatically install this helper plugin. To verify, you may check under the `/Library/Application Support/MacEnhance/Plugins/` directory, where you should see `BlueBubblesHelper.bundle`
    * Confirm that the BlueBubblesHelper plugin is toggled to `library`, and not `user`, within MacForge (the icon should show 2 people, not 1 person)

</details>

<details><summary><b>If you installed mySIMBL</b></summary>

1. Open the `mySIMBL App`, then go to the `Manage` tab
    * Click the `+` button and select the `BlueBubblesHelper.bundle`
    * Verify that the bundle is enabled and running

</details>

11. Restart / start the BlueBubbles MacOS Server, and restart iMessage for good measure
12. Verify that the `BlueBubblesHelper` is detected and links to the `macOS Server App`:
    * Navigate to the debug tab, and make sure a `Private API Helper Connected` log shows
13. Go to settings > Private API Features on the clients you use, and toggle that on. You should now have functioning Private API Features!

**Enjoy**

</details>

<details><summary><b>macOS 11+ (Big Sur+)</b></summary>

1. Open Terminal on your macOS device
2. Run the following command to disable Library Validation
    * `sudo defaults write /Library/Preferences/com.apple.security.libraryvalidation.plist DisableLibraryValidation -bool true`
        - Enter your password when prompted
3. Follow the instructions below for your device type:

<details><summary><b>Physical macOS Device (Apple Hardware)</b></summary>

1. Run the following commands to force your Mac to reboot into recovery mode (INTEL MAC):
    * **WARNING**: This will instantly reboot your Mac. Save everything before executing these commands!
    * `sudo nvram internet-recovery-mode=RecoveryModeDisk`
    * `sudo reboot recovery`
   
   Do the following to force your Mac to reboot into recovery mode (APPLE SILICON MAC):
    * Shut down the Mac normally
    * Press and hold the power button on your Mac until you see "Loading startup options."
    * Click Options, then click Continue, and enter the admin password if requested.
2. When you are booted into `Recovery Mode`:
    * Click on `Utilities` in the top menu bar
    * Select `Terminal`
    * Type this command and hit enter to disable SIP: `csrutil disable`
3. Restart your macOS device/server
    * Click the Apple logo in the top menu bar, then click `Restart`

</details>

<details><summary><b>macOS on a Virtual Machine</b></summary>

1. Follow the guide at https://apple.stackexchange.com/a/415100.

</details>

4. Download MacForge (link above)
5. Unzip and install the MacForge app (copy the app to your `Applications` folder as instructed)
6. Download the latest BlueBubblesHelper Bundle for MacForge (please pay attention to macOS version on the .zip file): https://github.com/BlueBubblesApp/BlueBubbles-Server-Helper/releases
7. If you have not already, unzip the ZIP file containing the `BlueBubblesHelper.bundle`
8. Open the `MacForge App`, then drag and drop the `.bundle` file into the `Manage Plug-ins` page/tab. 
    * This will automatically install this helper plugin. To verify, you may check under the `/Library/Application Support/MacEnhance/Plugins/` directory, where you should see `BlueBubblesHelper.bundle`
    * Confirm that the BlueBubblesHelper plugin is toggled to `library`, and not `user`, within MacForge (the icon should show 2 people, not 1 person)
9. Restart / start the BlueBubbles MacOS Server, and restart iMessage for good measure
10. Verify that the `BlueBubblesHelper` is detected and links to the `macOS Server App`:
    * Navigate to the debug tab, and make sure a `Private API Helper Connected` log shows
11. Go to settings > Private API Features on the clients you use, and toggle that on. You should now have functioning Private API Features!

**Enjoy**

</details>
