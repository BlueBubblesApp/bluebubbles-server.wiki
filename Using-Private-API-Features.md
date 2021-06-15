# How to get reactions & typing indicators in BlueBubbles

In order to get reactions, typing indicators, and other features, you must disable macOS' extra security measures, aka, `SIP`/`csrutil`. The reason for this is because, by default, Apple does not expose the private APIs for the iMessage app, or any other app. As a result, we need to disable `SIP`/`csrutil` in order to access these APIs using a macOS app called, `MacForge`. In a way, installing MacForge is similar to Jailbreaking your iPhone and installing Cydia.

Due to Apple not publicly exposing the private APIs, this is the only way to get these features into our ecosystem. Unfortunately, the only other alternative is to use AppleScript (osascript). The issue with AppleScript is it is super limited in what it can do, it only exposes certain APIs, and it doesn't always have a high success rate (based on your macOS environment). In addition, Apple continues to remove AppleScript APIs, further limiting the native AppleScript features. For instance, chat creation on Big Sur no longer works due to Apple removing/changing the API.

**Disclaimer**: Similar to Jailbreaking, installing MacForge _could_ put your macOS device/server at risk if you are not careful with what plugins you install into it. However, if you are careful with what you install/download, you should be safe. That said, disable `SIP`/`csrutil` at your own risk! We are not responsible for any damages caused by using MacForge and other, non-BlueBubbles plugins.

## Supported macOS Operating Systems

* **Minimum**: 10.13 - High Sierra
* **Maximum**: 10.15 - Catalina

## Instructions

1. Open Terminal on your macOS device/server
2. Run the following command to disable Library Validation
    * `sudo defaults write /Library/Preferences/com.apple.security.libraryvalidation.plist DisableLibraryValidation -bool true`
        - Enter your password when prompted
3. Run the following commands to force your Mac to reboot into recovery mode:
    * `sudo nvram "recovery-boot-mode=unused"`
    * `sudo reboot recovery`
        - **WARNING**: This will instantly reboot your Mac. Save all documents before executing this command!
4. In `Recovery Mode`, click on `Utilities`
    * Select `Terminal`
    * Type this command (and hit enter) to disable SIP: `csrutil disable`
5. Restart your macOS device/server
    * Click the Apple logo in the top menu, then click `Restart`
6. Download MacForge from their official site: https://www.macenhance.com/macforge
7. Unzip and install the MacForge app (copy the app to your `Applications` folder as instructed)
8. Download the latest `BlueBubbles Nightly macOS Server App` from the `#nightly-builds` channel in our Discord, and `MacForge Bundle` build from the `#releases` channel, also in our Discord.
    * Currently, nightly builds are only posted by verified developers. Do not trust anyone who is not a verified developer.
    * You may need to scroll up a bit to find the downloads. You will need to download the macOS nightly server and the MacForge `BlueBubblesHelper.bundle` individually onto your Mac.
    * If you have not joined, you can join here: https://discord.gg/6nrGRHT
    * To install the macOS Server App, simply double click the `.dmg` provided in the downloaded server package, and copy the `BlueBubbles.app` into your `Applications` directory as prompted.
9. If you have not already, unzip the `BlueBubblesHelper.bundle`. Then, open the `MacForge App`, and drag and drop the `.bundle` file into the `Manage Plug-ins` page/tab. 
    * This will automatically install this helper plugin. To verify, you may check under the `/Library/Application Support/MacEnhance/Plugins/` directory, where you should see `BlueBubblesHelper.bundle`
10. Confirm that the BlueBubblesHelper plugin is toggled to `library`, and not `user`, within MacForge
11. If you have previously installed/were running another version of the `BlueBubbles macOS Server App`, it's best to do a fresh install. To remove any preset configurations from prior installs, delete the `bluebubbles-server` directory under `~/Library/Application Support/` (`~` indicates your home directory).
    * Follow the instructions for installation, and make sure you have `Full Disk Access` permissions enabled for BlueBubbles in your `System Preferences > Security & Privacy` settings, under the `Privacy` tab
12. Start/Open the BlueBubbles macOS server & immediately disable auto-update in the settings
    * If you are having trouble getting the Private API features working, simply reinstalling the nightly BlueBubbles MacOS Server App will fix the issues. Sometimes the app updates to a non-nightly version before you can disable updates.
    * Make sure your have Full Disk Access and Accessibility permissions enabled for BlueBubbles
13. Verify that the `BlueBubblesHelper.bundle` plugin is detected and links to the `macOS Server App`.
    * You can do this by starting the macOS Server App (if you haven't already). Then navigate to the debug tab, and click the `Restart via Terminal` button.
    * If you are on Big Sur, you **will not** see this, because Big Sur is not yet supported
14. Once the server is set up, install the BlueBubbles Android App from the Google Play Store or the BlueBubbles Desktop App from its' corresponding GitHub Releases.
    * If everything is working correctly, you should now be able to use reactions and see typing indicators just like on the native iMessage platform.

**Enjoy**
