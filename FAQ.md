# Frequently Asked Questions

* **Why does BlueBubbles need Full-Disk Access & Accessibility Permissions?**
    - BlueBubbles needs Full-Disk Access permissions because it needs to be able to read from the iMessage chat database so it can detect new messages and fetch your chats.
    - BlueBubbles optionally needs Accessibility permissions because it needs to be able to interact with the Messages app in some niche situations, such as changing a group name or adding a participant to a group
* **Will I need to port-forward to use BlueBubbles?**
    - No, you are not required to port-forward in order to use BlueBubbles. BlueBubbles uses the free [Ngrok](https://ngrok.com/) service so your devices can connect to the macOS device. You can optionally use your Ngrok API key to enable additional Ngrok features.
    - However, if you want to use port-forwarding and disable Ngrok, you can do that via the server's settings.
* **Is my data encrypted?**
    - Yes, due to Ngrok being over HTTPS/TLS, all the communications are automatically encrypted by RSA public/private key encryption.
    - Additionally, you can enable another layer of encryption by enabling the `Encrypt Communications` option in the app's settings.
* **Why do we need to load the Firebase JSON files?**
    - In order to communicate notifications to your devices, we use Google's free Firebase Cloud Messaging Service. This also allows us to reduce our background usage on Android because no always-on background service is required.
* **What information does the QRCode contain?**
    - The QRCode contains your BlueBubbles server password to facilitate connecting
    - The QRCode contains your Google Firebase Client JSON file to register the device with Google Firebase Cloud.
* **Should/Can I share my QRCode with anyone?**
    - No, you should not share your QRCode with anyone you do not trust.
    - To invalidate any QRCodes that have been leaked or shared, you must delete and re-create your Google Firebase project and change your server password
* **Does BlueBubbles work on Big Sur?**
    - BlueBubbles currently operates at about 90% functionality on macOS Big Sur. The only feature that does not work on Big Sur is the ability to create new chats.
* **Can we send reactions and get typing indicators?**
    - Not yet, but **lots of work is being done, and we will have it for you shortly**
* **Does BlueBubbles support SMS?**
    - Currently, BlueBubbles does not support SMS, however, we do plan on adding support for it.
    - You can track the official support for it here: https://github.com/BlueBubblesApp/BlueBubbles-Android-App/issues/21