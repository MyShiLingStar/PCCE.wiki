It is possible to get the APK of an app you downloaded from the Google Play Store without rooting your Android device.

You can use an app like [Total Commander](https://play.google.com/store/apps/details?id=com.ghisler.android.TotalCommander&hl=en) or adb/USB debugging.



## Use Total Commander
1. Select `Installed apps`
2. Click `ACCEPT` to allow Total Commander to access the list
3. Scroll down and look for `Pocket Camp C 7.1.2`
4. Long Press (Press and hold) on it and select `Copy/Move/Send via Bluetooth`
5. Leave the path as `/storage/emulated/0/Download` and click `COPY`
6. You now have your APK file in your `Download` folder
7. Rename it to `base.apk`

## Use adb
1. Have `adb` installed on your PC from the `Android SDK`
2. On your Android device, enable `USB debugging` in `Developer options`
3. Connect your device to the PC with a USB cable and allow USB debugging
4. Open the command prompt and use the following commands

   `adb shell pm path com.nintendo.zasa`

5. This will show a path that starts with `package:`

6. Use the following command to pull the APK off your device. Make sure not to include the `package:` from the start.

   `adb pull [path] base.apk`

7. You will get the `base.apk` file.

8. You can then disable `USB debugging` and `Developer options` if you want.