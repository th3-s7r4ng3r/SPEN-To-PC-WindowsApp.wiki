![SPEN To PC Preview](https://github.com/th3-s7r4ng3r/SPEN-To-PC-WindowsApp/blob/main/assets/Github%20Wiki.png)

# SPEN To PC: Air Actions for your Windows device

SPEN To PC is a free and open-source application designed to seamlessly integrate Samsung S Pen’s Air Actions with Windows devices. This allows Galaxy users to control their computer remotely using Bluetooth-enabled SPen gestures and actions. With features such as customizable key mapping, users can use Air Actions in any situation. Doing a presentation and don’t have a remote, or needing to scroll through a PDF, not a problem S PEN To PC has you covered. 

Now, the app supports all the air action performed by the SPen, this includes swiping up/down/left/right and rotating clockwise/counter-clockwise. Totaling eight actions and gestures can be mapped to perform tasks remotely on your Windows device.

## Supported Models:
The Following Samsung Galaxy models are supported by the SPEN To PC app as they are the only ones compatible with S Pen Air Actions. 


**Fully Compatible**

 - Note9, Note10 Series, Note20 Series
 - S22 Ultra, S23 Ultra, S24 Ultra
 - Tab S6, Tab S7 Series, Tab S8 Series, Tab S9 Series

**Partially compatible**

 - S21 Ultra
 - Z Fold 3, Z Fold 4, Z Fold 5
 - Tab S7 FE, Tab S9 FE

**Not Compatible**

 - Tab S6 Lite

**Note: Partially compatible models require an SPEN Pro to use the Air Actions.*

# What’s New:
- Added support for S24 Ultra devices
- All Air Action gestures are now supported!
- Check and indicate if there's any updates available for apps

# Download Links :
**Note: Clicking on the following links will directly download the .msi and .apk files from the releases. If you prefer downloading them through the release pages, click on the release link of each*

 - **Windows App:** [SPEN-To-PC-Server-v1.1.msi](https://github.com/th3-s7r4ng3r/SPEN-To-PC-WindowsApp/releases/download/v1.1/SPEN-To-PC-Server-v1.1.msi) | [releases](https://github.com/th3-s7r4ng3r/SPEN-To-PC-WindowsApp/releases)
 - **Android App:** [SPEN-To-PC-v1.1a.apk](https://github.com/th3-s7r4ng3r/SPEN-To-PC-AndroidApp/releases/download/v1.1a/SPEN-To-PC-v1.1a.apk) | [releases](https://github.com/th3-s7r4ng3r/SPEN-To-PC-AndroidApp/releases)

# How To:
Before proceeding make sure both devices are connected to the same network. Make sure that the Windows device has only one active network connection. *You also can use the same Galaxy device capable of Air Action to Hotspot/USB Tethered to connect device to the Windows PC.* 

 1. Install the `.msi` file in your Windows device *(You may prompt to install .Net Desktop Runtime 8.0.0 and it’s already bundled with the setup, no need to download)*
 2. Install the `.apk` file on your Galaxy device. *(Installation may get blocked by Google Play Protect, since I’m not a registered Google Play Store developer yet. Press “More details > Install anyway” to continue) (If it prompts that the My Files app is not allowed to install unknown apps, see FAQ section)*
 3. After installing the mobile app, head towards Settings > Advanced Features > S Pen > Air Actions and turn on it. Then scroll down, Click on the SPEN To PC icon, and enable it.
 4. Next, open the SPEN To PC application on the Windows device. *(Make sure it’s connected to the same network as the Galaxy device)*
 5. Open the SPEN To PC app on the Galaxy device. Enter the IP address shown in the Windows device within the Mobile app, and press Connect.
 6. If the status changed to Connected, you are ready to use Air Actions. *(Try to perform an action to confirm the connection. It will show on the Windows app)*  


# What’s Next:
- Ability to Map keyboard shortcuts for Air Actions

# FAQ
- **My Files app not allowed to install unknown apps.**

This is common when installing from an APK file. Within the prompt, click Settings > Search for My Files > Enable it. Then press Install.

- **Mobile app is not installed.**

Since I haven’t registered as a Google Play Store developer yet, the Google Play Protect service warns when installing the APK file that I’m not a recognized developer. If you press “Got It” it will not install the APK file. Therefore, you need to press “More details” and then press “Install anyway” to install the app.

- **It says Connecting… in the mobile app but doesn’t connect to the PC.**

First, make sure both devices are on the same network and the Windows device has only one active network connection (Please turn off VPN connections, if you have any enabled). If the problem is still there, consider using your mobile hotspot or USB tethering to connect to your PC, then re-launch the Windows app and try again connecting.
After confirming the devices are in the same network, and the problem persists. Open Windows Defender Firewall (in the Control Panel) and go to Advanced Settings> Inbound Rules. Check whether there’s an inbound rule is present with the name “SPEN To PC”. 
If not, then click New Rule from the panel on the right side > Select Port option > Next > Select `TCP` and enter `51515` in Specific Local ports > Next > select Allow the connection option > Next > Next > Give it a name `SPEN To PC` > Finish. Now re-launch the Windows application and try to connect again. 

- **Still says “Not Available” after connecting to a network.**

If you change the network connection after opening the Windows app, please close the app re re-open it to work properly.


# GitHub Repos :

 - **Windows App:** [SPEN-To-PC-WindowsApp](https://github.com/th3-s7r4ng3r/SPEN-To-PC-WindowsApp)
 - **Android App:** [SPEN-To-PC-AndroidApp](https://github.com/th3-s7r4ng3r/SPEN-To-PC-AndroidApp)
 - **Backend Server:** [SPEN-To-PC-Backend](https://github.com/th3-s7r4ng3r/SPEN-To-PC-Backend)

# Support
SPEN To PC is a free and open-source passion project developed by me, and your support would be greatly appreciated if this tool helps you in any way. If you're inclined to contribute, and only if you can afford to, consider making a donation to [Buy Me a Coffee](https://www.buymeacoffee.com/th3.s7r4ng3r). 

But even if that's not an option, you can still help by giving this project a star on GitHub, telling your friends about it, or dropping me a quick message on how SPEN To PC has been useful to you. Your feedback and support, in any form, are always appreciated!
