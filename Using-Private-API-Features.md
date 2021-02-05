# How to get reactions & typing indicators in BlueBubbles

In order to get reactions, typing indicators, and other features, you must disable macOS' extra security measures, aka, `SIP`/`csrutil`. The reason for this is because, by default, Apple does not expose the private APIs for the iMessage app, or any other app. As a result, we need to disable `SIP`/`csrutil` in order to access these APIs using a macOS app called, `MacForge`. In a way, installing MacForge is similar to Jailbreaking your iPhone and installing Cydia.

Due to Apple not publicly exposing the private APIs, this is the only way to get these features into our ecosystem. Unfortunately, the only other alternative is to use AppleScript (osascript). The issue with AppleScript is it is super limited in what it can do, it only exposes certain APIs, and it doesn't always have a high success rate (based on your macOS environment). In addition, Apple continues to remove AppleScript APIs, further limiting the native AppleScript features. For instance, chat creation on Big Sur no longer works due to Apple removing/changing the API.

**Disclaimer**: Similar to Jailbreaking, installing MacForge _could_ put your macOS device/server at risk if you are not careful with what plugins you install into it. However, if you are careful with what you install/download, you should be safe. That said, disable `SIP`/`csrutil` at your own risk! We are not responsible for any damages caused by using MacForge and other, non-BlueBubbles plugins.

1. Open Terminal on your macOS device/server
2. Run the following command (enter your password when prompted)
    * `sudo defaults write /Library/Preferences/com.apple.security.libraryvalidation.plist DisableLibraryValidation -bool true`
3. Next, disable `SIP` on your macOS device/server by booting into `Recovery Mode`:
    * Restart your macOS device/server and hold down CMD+R (when it begins to boot back up) to reboot into `Recovery Mode`
    * In `Recovery Mode`, click on `Utilities`
    * Select `Terminal`
    * Type this command (and hit enter) to disable SIP: `csrutil disable`
4. Restart your macOS device/server
    * Click the Apple logo in the top menu, then click `Restart`
5. Download MacForge from their official site: https://www.macenhance.com/macforge
6. Unzip and install the MacForge app (copy the app to your `Applications` folder as instructed)
7. Download the latest `BlueBubbles Nightly macOS Server App`, `Android/Desktop App`, and `MacForce Bundle` build from the `#nightly-builds` channel in our Discord.
    * Currently, these are posted by the verified developers in the #nightly-builds channel.
    * You may need to scroll up a bit to find the downloads. You will need to download the macOS nightly server and the MacForce `BlueBubblesHelper.bundle` individually onto your Mac.
    * If you have not joined, you can join here: https://discord.gg/6nrGRHT
8. If you have not already, unzip the `BlueBubblesHelper.bundle`. Then, open the `MacForce App`, and drag and drop the `.bundle` file into the `Manage Plug-ins` page/tab. 
    * This will automatically install this helper plugin. To verify, you may check under the `/Library/Application Support/MacEnhance/Plugins/` directory, where you should see `BlueBubblesHelper.bundle`
9. Start/Open the BlueBubbles macOS server
    * Make sure your have Full Disk Access and Accessibility permissions enabled for BlueBubbles
10. Install the Android App downloaded in step 6

**Enjoy**
