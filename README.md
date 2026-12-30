# Dathiphone firmware

[Latest signed update](https://github.com/dwasy/dathiphone-releases/releases/latest) · [Release history](https://github.com/dwasy/dathiphone-releases/releases)

These updates are for Dathiphone ESP32-S3 displays with the GitHub updater installed. Connect to Wi-Fi and open **Settings → Updates → Check now**. Review the version, tap **Update** and keep the display powered through the restart.

Each release includes one `.dathi` package. The display checks the signature, hardware target and version before installation. The package is for the built-in updater and cannot be flashed as a raw ESP32 image.

[Public verification key](update-public.pem)

## Android alarm setup

**Firmware 4.1.0 or later · Android 8 or later · Optional on each display**

Your phone’s Clock app remains in charge of its own alarms. The Dathiphone saves a copy of the next alarm and rings independently. Keep the phone alarm enabled.

### 1. Get the app

Open **Settings → Updates** on the display and install 4.1.0 or later. After restart, open **Settings → Alarm → Get app**. Use the phone’s regular camera to scan that code or the one below.

**[Download Dathiphone for Android 1.0 (APK)](https://raw.githubusercontent.com/dwasy/dathiphone-releases/bd49d9c999beceaceb3eb5de31a1f3f3a55c90e5/Dathiphone-Alarm.apk)**

[![Download the Android app](https://raw.githubusercontent.com/dwasy/dathiphone-releases/42b134c43a531ea0559886bbe02159f933ee18a5/download.png)](https://raw.githubusercontent.com/dwasy/dathiphone-releases/bd49d9c999beceaceb3eb5de31a1f3f3a55c90e5/Dathiphone-Alarm.apk)

Open the downloaded APK. This is a direct install outside Google Play. If Android asks for permission to install from your browser, you can turn it off again after installation. Keep Play Protect enabled. See [Android’s installation guidance](https://support.google.com/android/answer/9457058?hl=en).

### 2. Link one phone

1. Connect the phone and display to the same home Wi-Fi. Wait for the display to show the time.
2. Set an alarm a few minutes ahead in your usual Clock app. Open **Dathiphone** on Android and check the time and Clock app under **Next Android alarm**.
3. On the display tap **Back → Link Android**, or reopen **Settings → Alarm → Link Android**. This second code is private. It expires in two minutes if unused.
4. In the Dathiphone app tap **Scan QR code** and scan the private code. You can also enter its 42 characters manually. Choose **Enable sync**, check the Clock app, then tap **Enable**.
5. Look for **Last sync confirmed** and the matching time on the display. Adjust the display’s alarm volume with **−** and **+**. Try **Test**, then let the scheduled alarm ring once with the phone locked.

### 3. Use your regular Clock app

- The app reads [Android’s next alarm](https://developer.android.com/reference/android/app/AlarmManager#getNextAlarmClock()). It sends the time over local Wi-Fi. It has no controls for editing or stopping phone alarms. The companion requests a silent status notification while monitoring.
- The display wakes even at night. Alarm volume is separate from message mute. **Snooze 9 min** and **Stop** affect only the display. Stop the phone separately.
- Only one upcoming phone alarm is visible to the app. If a different app takes that slot, sync clears the phone’s copy on the display. A snooze set on the display remains active.
- **Sync pending** means a change may not have reached the display. A saved alarm can ring offline even after you cancel it on the phone. Check the display and tap **Sync now** when both devices are back on the same Wi-Fi. After power loss the display needs network time.
- To turn this feature off and clear saved alarms, tap **Settings → Alarm → Unlink → Unlink** on the display. Then tap **Forget link** on Android. **Pause sync** alone leaves the saved time on the display.

[App details and signing certificate](https://github.com/dwasy/dathiphone-releases/tree/android) · APK SHA-256 `00a71e7256cb5bece8cd0a92faaaa3d1ae1ee62c7c802ef067ee1b537f054df6`
