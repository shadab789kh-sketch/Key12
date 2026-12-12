# MK FAST KEYBOARD

An Android custom keyboard (IME) that can load a plain-text file and insert its contents into the currently focused text field at a user-selected speed.

## Features
- Android custom keyboard service.
- Import `.txt` files using Android's document picker.
- Start, pause/resume and stop automated typing.
- Adjustable per-character delay from 1 ms to 500 ms.
- Manual space, enter and backspace keys.
- Dark MK-themed interface.
- File content stays on-device in app-private preferences.

## Build the APK
1. Install Android Studio (with Android SDK Platform 35).
2. Open this `MKFastKeyboard` folder in Android Studio.
3. Allow Gradle sync to finish.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

Command-line build (after installing Gradle and Android SDK):
```bash
gradle assembleDebug
```

## Install and enable
1. Install the generated APK.
2. Open **MK FAST KEYBOARD** and tap **LOAD TEXT FILE** to import a `.txt` file.
3. Tap **ENABLE KEYBOARD** and enable MK FAST KEYBOARD in Android settings.
4. Open the destination app and tap its text field.
5. Use the keyboard picker to switch to **MK FAST KEYBOARD**.
6. Tap **START**. Use the delay slider to adjust speed.

## Important
- This app inserts text only into the text field currently focused by the user. It does not automatically press Send or submit forms.
- Android apps can restrict or reject automated text insertion; behavior depends on the destination app and its input field.
- Very low delays may be throttled by Android or the target app. Use a moderate delay for reliability.
- The app does not transmit imported text over the network.
- Review the text before starting. Do not use automated typing to spam people or bypass app protections.
