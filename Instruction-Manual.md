Welcome to the Scoop instruction manual!

</br>
## Instructions for non-rooted users
1. Install ADB on your computer (confused? Go [here](https://www.xda-developers.com/install-adb-windows-macos-linux/))
2. Enable USB debugging on your phone and connect it to your computer (confused again? Please read the whole article in the link in the first step :) if the instructions there are too vague, go [here](https://developer.android.com/studio/debug/dev-options#enable))
3. Install the app on your phone
4. Open a command prompt
5. Type the command below and press enter
Code:
```
adb shell pm grant taco.scoop android.permission.READ_LOGS
```
6. Open the app

You should now see a notification that indicates that the app is running. Go crash an app and it should show up!

</br>
## Instructions for rooted users
1. Install the app
2. Open the app
2. Grant root permission when the dialog box appears

You should now see a notification that indicates that the app is running. Go crash an app and it should show up!
