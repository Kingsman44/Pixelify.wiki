# Features Requirements -
### Google photos unlimited backup:
**Requirements**
- Magisk version greater than or equal to 24.0
- Zygisk should be enabled

### Google assistant voice typing :
**Requirements**
- Android version greater than or equal to 12.0
- Selected Next Generation Assistant and Android system intelligence 'Yes'
- The primary language of Gboard, Google, and System should be the same (en-US/jp-JP)
- Google Assistant version should end with .29 (xx.xx.29), and the variant must be  Android 10+

### Google assistant continued the conversation
**Requirements**
- The system, google app language should be en-US (There might be some more native language that supports this feature)
- Google assistant variant must be Android 10+
**Note: Some custom ROMs internally spoof (mostly in android 11) to pixel 3 XL, which breaks this feature**

### Call screening (Eng) / Hold for Me (Eng) / Direct my Call (Eng) :
**Requirements**
- Google dialer must be installed and at least opened once before installation
- Selected Google dialer features 'Yes'
- System language should be en-US. 
**Note: Don't clear data after/before installation. If you aren't getting the option, only clear data from google dialer, open it, wait 5-10 sec, and then force-stop the dialer.**

### Call screening (Other supported languages) / Hold for Me (Eng) / Direct my Call (Eng) :
**Requirements**
- Google dialer must be installed
- Selected Google dialer features 'Yes'
- The system language should same as the native language before installation. 
**Note: Clear data after installation**

### FAQ
**Do I need to install pixel spoof props along with it?**
- No

**Which is the most compatible ROM?**
- Roms which doesn't use pixel internal spoofing are the most compatible ROMs

**How do I install it without volume keys?**
- Download the version with _no-vk.zip
- copy config.prop to /sdcard/Pixelify
- Edit according to your option needs

**Which Android ROM it supports?**
- Currently, Android 7.0 to Android 13 are supported

**Where can I find installation logs?**
- Installation and boot service logs are saved at /sdcard/Pixelify/logs.txt

**How can I delete the backup?**
- backups can be found at /sdcard/Pixelify/backups/ 
- To delete all Remove folders named /sdcard/Pixelify/backup and /sdcard/Pixelify/version
- To delete the particular backup, delete files are followed on the same folders are mention above
- DP-xx - Android System intelligence, xx is SDK version
- nga - Next Generation assistance files
- pl-xx - Pixel Launcher, xx is SDK version
- pixel - Pixel Live Wallpapers
- call screen-xx - Cal screening files, xx is language code

**How do I completely uninstall Pixelify?**
- Due to some magisk uninstall.sh limitation whole Pixelify cannot be removed by automatically.
- To remove completely clear data from Google play services and Google Dialer and reboot.

**Link to Telegram support**
- https://t.me/pixelifysupport

**How can i contribute to this project?**

- You can contribute through many methods

1) Reporting bugs with logs
2) Feature Requests
3) Supporting other persons on issues or telegram group
4) Creating pull requests to enable new features or code improvements
5) Donation
- Paypal link - https://paypal.me/shivan999?country.x=IN&locale.x=en_GB
- UPI id (India only) - shivan.0972@okhdfcbank

## Troubleshooting -
**Pixelify module automatically selects Vol Down and Vol Up**
- Please download the module without _no-vk.zip

**The caller cannot hear the assistant voice**
- It arises due to incompatible audio hal or some other missing device-specific stuff
- https://github.com/Redmi-note-4x/android_hardware_qcom-caf_audio/commit/0074cac9a4b098f8c4c996a4ef7ca44d00b158d9
- https://github.com/Redmi-note-4x/android_hardware_qcom-caf_audio/commit/de2146fdd88771182a677aa94ccb8237479d793d
- Choose files from the above commits according to your board

**Call screening is not downloading**
- Make sure your system language is set correctly 
- set Wi-Fi to unmetered connection and force-stop Google dialer

**Google dialer Loading / Not supported popup**
- It's just a message you can ignore or
- Use the Google dialer version (can download with apkmirror) without the suffix pixel2021 or pixel2022
- example :- 76.0.431816759 (Yes)

<br>

- 76.0.431816759-pixel2021 (No) X
- 76.0.431816759-go (No) X
- 76.0.431816759-downloadable (No) X

<br>

- This is an example; please download the latest one with the above format version from https://www.apkmirror.com/apk/google-inc/google-phone/

**Next-generation assistant not showing**
- Make sure you have the right google app package (check-in requirement)
- Check Google default language and set it to en-US
- clear data

**Next-generation assistant typing is not working**
- Make sure all requirements are done
- All permission is granted to Google app, Gboard, Android System Intelligence 
- A reboot is also a good option

**Google app crashing**
- Grant all permission to the google app

**Weather is not showing in Pixel Launcher At a Glance**
- Grant all permission to Android System Intelligence 
- Disable weather in At a glance setting, then enable it.

**Quick Phrase**
- Language should be en-US
- Try reselecting the main account in the google app
- Grant Alarms and remainder permission if on android 12+
- Reboot after the above steps
- Use ROM, which doesn't use internal spoofing
- We are still trying to improve it

**Hey Google is not available on this device**

- Your Google app should be a system app and with all permission granted
- Select 'Yes' on Next generation assistant while installing

**Hey Google is not available in this language.**
- Flash Ok_Google_Hotword.zip (android 11+). You can find it on the telegram group.

**Activating Hey Google says an error occurred while setting up**
- It arises due to internal spoofing of ROM (Google play services to Pixel 6 Pro)
- Precise data of google app, set Ok Google from Google app> Settings > Voice without triggering assistant

**The continued conversation option is gone after the play store update.**
- Clear data from the play store and check updated version variant is android 10+
- if not, then install android 10+ and make it a system app 

**Quick phrase and continued conversation options are there but not working**
- Google text-to-speech should be installed, and permission must be granted
- Open Google app->settings->voice->offline speech recognition->Installed (Eng US)
- Click on en-US if it shows version 7xxx, then uninstall and update to the language
- A mismatch to the language pack version arises due to ROM internal spoofing. 7xxx is a version exclusive for the Tensor chip, whereas the normal version should be 5xxx. So if your version is 7xxx, please don't update the language pack and reboot.

**Call Screening no transcription**
- Google text-to-speech should be installed, and permission must be granted
- Open Google app->settings->voice->offline speech recognition->Installed (Eng US)
- Click on en-US if it shows version 7xxx, then uninstall and update to the language
- A mismatch in the language pack version arises due to ROM internal spoofing. 7xxx is a version exclusive for the Tensor chip, whereas the normal version should be 5xxx. So if your version is 7xxx, please don't update the language pack and reboot.

**Google Recorder doesn't record**
- Click on profile > Recorder Settings > Microphone
- please set it to Phone Mic.

**Google Recorder doesn't show the transcript.**
- Google text-to-speech should be installed, and permission must be granted
- Open Google app->settings->voice->offline speech recognition->Installed (Eng US)
- Click on en-US if it shows version 7xxx, then uninstall and update to the language
- A mismatch to the language pack version arises due to ROM internal spoofing. 7xxx is a version exclusive for the Tensor chip, whereas the normal version should be 5xxx. So if your version is 7xxx, please don't update the language pack and reboot.

**Cannot select text from recent pixel launcher**
- Android system should be installed as a system app, and all permission must be granted.
- Try to connect to Wi-Fi and set it to an unmetered connection.

**Not able to download Live Translate / Live Captions**
- Well, the Reason is still needed to find out. A half-fix is to use the pixel4 version of Android system intelligence for a live caption.
- Change your custom ROM.

**I can't see Google san font.**
- If your ROM can change fonts, select Gsan Overlay to get Google sans font.
- Otherwise, download a third-party rooted font changer and select the GSan overlay.

**Music is lagging while playing.**
- Disable Now playing on incompatible devices. It can break sound trigger, which can cause this issue.

**At a Glance not showing on the lock screen.**
- Due to your ROM doesn't have code for it

**Quick Tap doesn't get enabled**
- Due to your ROM doesn't have code for it

**Quick Tap is not working**
- Your device does not support it by google's implementation method

**Magic Eraser not showing**
- Download photos from here - https://t.me/google_nws/864

**Magic Eraser crashes**
- Incompatible with your device

**Extreme battery saver crashes**
- Well, we will need logs to resolve it.
- It might be due to some permission issue or SELinux denial.

**Smart Compose/grammar check is not working.**
- Set language to en-US and force-stop
- Make sure Android system Intelligence is installed
- If still not working, clear data
- We are still working to improve this feature