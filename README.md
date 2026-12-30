# Dathiphone firmware

[Latest signed update](https://github.com/dwasy/dathiphone-releases/releases/latest) · [Release history](https://github.com/dwasy/dathiphone-releases/releases)

These updates are for Dathiphone ESP32-S3 displays with the GitHub updater installed. Connect to Wi-Fi and open **Settings → Updates → Check now**. Review the version, tap **Update** and keep the display powered through the restart.

Each release includes one `.dathi` package. The display checks the signature, hardware target and version before installation. The package is for the built-in updater and cannot be flashed as a raw ESP32 image.

[Public verification key](update-public.pem)

## iPhone

**Optional with firmware 4.1.1 or later.** Use Apple Shortcuts on your iPhone. No companion app, Home hub or server is required. Keep your regular phone alarm enabled. This extra alert depends on the iPhone reaching the display over Wi-Fi **when the alarm goes off**.

**[Download Dathiphone Ring for Apple Shortcuts](https://raw.githubusercontent.com/dwasy/dathiphone-releases/3fb4437f155173f84fb122dd72ddcbede1ffa434/Dathiphone-Ring.shortcut)**

### 1. Link the display

1. Connect the iPhone and Dathiphone to the same trusted home Wi-Fi and wait for the display clock. Open the download on the iPhone. If Safari saves it, open **Files → Downloads → Dathiphone-Ring.shortcut**. Review the actions before adding the shortcut.
2. On the display, go to **Settings → Alarm → iPhone**. If the guide QR is showing, tap **Back**. A display can have one phone link at a time. Unlinking an existing phone clears this display’s saved alarm and snooze.
3. Tap **Link iPhone**. Scan this **private** QR with the iPhone camera and copy the entire text, including the address, hyphen and key. Paste it into the setup question. If you already added the shortcut, tap **…** on its tile and paste it into the first **Text** action. The code expires after two minutes if unused. Tap Back and Link iPhone again for a new code if needed.
4. With the code still on screen, run **Dathiphone Ring** once while unlocked. Allow local network access and the connection to the display’s address if prompted. The first successful run is silent. Check for **Linked** on the display before retrying. Slow permission prompts can cause an attempt to time out.
5. Set the display's alarm volume. Run the shortcut again to test it. Tap **Stop** on the display. The display’s alarm volume works even when messages are muted.

### 2. Choose which alarm rings here

1. In **Shortcuts → Automation → + → Alarm**, choose **Goes Off**. Select **Existing** and pick one alarm, or choose **Any** for all Clock alarms. Choose **Run Immediately** and select the imported Dathiphone shortcut. If needed, use **Run Shortcut** as the only action. [Apple’s alarm triggers](https://support.apple.com/guide/shortcuts/event-triggers-apd932ff833f/9.0/ios/26) and [automatic execution settings](https://support.apple.com/en-nz/guide/shortcuts/apd602971e63/9.0/ios/26) describe the choices.
2. Test with a spare alarm and the phone locked. Check that the iPhone rings normally, including once with the display offline. If your version shows **Allow Running When Locked**, check it for this shortcut.
3. **Stop** and **Snooze 9 min** affect only the Dathiphone. Handle the iPhone alarm separately. The shortcut contains no action to edit, stop or snooze phone alarms, change audio or modify Focus.

### Privacy, reliability and unlinking

- The display stores no future iPhone schedule. It can miss the signal if the automation is delayed, the phone is away, the display is restarting or the network blocks local connections. Consider reserving the display's address on your router. If the address changes, update only the part before the hyphen in the first Text action. The current address appears under **Settings → Alarm** when connected and not snoozing.
- The private code lets its holder ring this display. It stays in the configured shortcut and may sync through iCloud. Never share that copy or its QR. The shortcut uses local HTTP, a fresh challenge and a one-use proof. Traffic is visible on the network. The key, alarm label and alarm time are not sent as request fields. Use trusted Wi-Fi only.
- To disable, turn off the personal automation and choose **Settings → Alarm → Unlink → Unlink** on the display. Delete the configured shortcut if you no longer need it. Re-pair with a fresh code if the private code was exposed.

Blank signed shortcut SHA-256 `4230a21a244a315d4133e58f7672204b2cd6fa74d9700947cc1d947bae55d336`

## Display styles

With 4.1.1 installed, open **Settings → Style**. Classic stays selected until you change it. Editorial pairs a warm serif clock with a portrait. Studio gives longer messages more space. Digital uses amber digits on a dark background. Each display saves its own choice.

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
