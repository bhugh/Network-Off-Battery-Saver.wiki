This is an experimental functionality for those without rooted devices.

Everything in the _Network Off Battery Saver_ app works just fine without root access on your device.

But the one thing that _Network Off Battery Saver_ can't do without root access is turn the cellular data access on or off.

Using the instructions below, you should be able to give _Network Off Battery Saver_ two additional permissions that will allow it to work.

To use _Network Off Battery Saver_ without root access, two basic steps are required:

**1. Install adb on your computer.** adb allows you to control certain settings on your phone.

**2. Connect your phone to your computer using a USB cord and use adb to change a few permission settings on your phone.**

If you already have adb installed on your computer and know how to use it, you can skip directly to Step 2.

In detail:

## 1. Install adb on your computer

> Step 1: Download the Android SDK Platform Tools. If you’re using a Mac, Homebrew is the preferred method to install ADB—see our guide to starting with Homebrew if you’re new to it. Once you install Homebrew, open Terminal and type:
>
>     brew install homebrew/cask/android-platform-tools
>
> Step 2: If you’re on Windows, install the ADB drivers for your device. You’ll find a list of links for this on the Android developer website. You can also try the simple “15 seconds ADB installer” tool from xda-developers. You don’t need any drivers for Mac.
>
> Step 3: Extract the zip file to your C: drive. The contents sit in a folder called platform-tools. On Mac, this folder lives in the Casks folder.
>
> **On Android**
>
> Back on your Android device, follow these steps:
>
> Step 4: Enable Developer Options (if it isn’t already). To do this, go to Settings > About phone and tap on the Build number seven times.
>
> Step 5: Plug your phone into the computer. Once it’s connected, tap the USB connection notification that appears. Make sure the connection mode is set to PTP.
>
> Step 6: In Settings > Developer Options, toggle the USB debugging slider and proceed through the dialog box that follows.
>
> **Using PowerShell or Terminal**
>
> Step 7: On Windows, hold the Shift key and right-click the platform-tools folder discussed earlier. Choose Open PowerShell window here. To check for ADB, enter this command:
>
>     .\adb devices
>
> Note: In PowerShell, make sure that you put the dot-backslash before adb devices. Otherwise, you’ll see errors. Putting dot-backslash is not needed if you’re using the Command Prompt.
>
> Step 8: You’ll see a prompt on your phone asking for permission to enable USB debugging access. Grant this.
>
> Step 9: If you’re on a Mac, open the Terminal and type in adb devices to start ADB. For each of the app commands below, you can omit the .\ as that’s for Windows users of PowerShell only.

Instructions are from [MakeUseOf](https://www.makeuseof.com/tag/android-adb-apps/). Visit that page for more info and illustrations of each step.

A second similar, but briefer, set of instructions is [here](https://tasker.joaoapps.com/userguide/en/help/ah_secure_setting_grant.html).

## 2. Use adb to change a few permission settings on your phone

In your Terminal, Powershell, or Command Prompt window (as described above), issue these commands:

    .\adb -d shell pm grant com.bbjproductions.android.networkoffbatterysaver android.permission.WRITE_SECURE_SETTINGS

    .\adb -d shell pm grant com.bbjproductions.android.networkoffbatterysaver android.permission.WRITE_SETTINGS

    .\adb -d shell pm grant com.bbjproductions.android.networkoffbatterysaver android.permission.READ_PHONE_STATE

    .\adb -d shell pm grant com.bbjproductions.android.networkoffbatterysaver android.permission.CHANGE_BACKGROUND_DATA_SETTING

    .\adb -d shell pm grant com.bbjproductions.android.networkoffbatterysaver android.permission.CHANGE_BACKGROUND_DATA_SETTINGS

Just copy each command (one line at a time), paste it into the terminal/powershell window, and hit enter.

Now try running _Network Off Battery Saver_ and see if it can turn cellular data on/off as well as wifi.

Note: You may be able to get by with only allowing some of those permissions.  Try them one at a time and see (and please let me know the results).

## WARNINGS
Do be aware that in running the above commands, you are giving _Network Off Battery Saver_ a lot of powerful permissions to do things on your device.  It doesn't actually do any of those things, except turn cellular data on and off.  (You can verify this by looking at the source code elsewhere in this repository).

Nevertheless, you should definitely think twice before giving any app these powerful permissions.

This is an experimental procedure and may or may not work with your device.

With adb you can do many things to your phone, up to and including erasing everything on it.

If you only issue the commands above exactly as written, you won't change anything but the _Network Off Battery Saver_ permissions--which you can remove completely by simply uninstalling the app.