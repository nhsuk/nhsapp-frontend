---
layout: layouts/docs.njk
title: Testing the prototype app 
order: 3
section: Android
subsection: Get started
theme: Get started
help: no
---

Use this guidance to test a prototype build of the Android app on your phone.

## Before you start

You'll need:

- Access to the project in Azure DevOps. If you don't have access to Azure DevOps, make a request to @Stefan Bezzina.
- An Android phone and a USB cable.

## Step 1: Download the APK from the Pipeline

1. In Azure DevOps, go to Pipelines and open Prototype Android App CI.
2. Open your latest successful PR build (green status). Failed runs may not have published artifacts.
3. On the run summary section, under **Related**, click **Published**
4. Click the three dots (...) next to the artifact and select **Download artifact**.
5. Use the .apk file, not the .aab file.
   An Android App Bundle (.aab) is intended for uploading to the Google Play Store and cannot be installed directly onto a phone.

## Step 2: Enable Developer Options and USB Debugging

1. On your phone, open **Settings** > **About phone**.
2. Tap Build number seven times. Enter your PIN if prompted. You should see the message: You are now a developer. On some phones, Build number is located under **Software information**.
3. Return to Settings and open Developer options (often under System).
4. Enable USB debugging.

## Step 3: Set Up ADB (Android Debug Bridge)

1. Find the location of the Android SDK (Software Development Kit) Platform Tools in Android Studio by opening Settings > Languages & Frameworks > Android SDK and copying the Android SDK Location.
2. Open Terminal and run: `open ~/.zshrc`
3. Move to the bottom of the file and add: `export PATH="$PATH:/Users/<your-username>/Library/Android/sdk/platform-tools"` (replace everything between the colon and /platform-tools with the SDK location you copied).
4. Save and close the file.
5. Run: `source ~/.zshrc`
6. Run: `adb version`. You should see a line beginning with Android Debug Bridge version.
7. If you see command not found, verify that the Platform Tools path in ~/.zshrc is correct.
8. Connect your phone via USB and run `adb devices` in terminal.
9. Unlock your phone and tap Allow when prompted with Allow USB debugging?. Select Always allow from this computer.
10. Run `adb devices` again. Your device should appear with the status device.

## Step 4: Install the APK

1. Run: `adb install -r path/to/app-release.apk`. The -r flag reinstalls the app while preserving its existing data. Drag the APK file into the Terminal window to automatically insert the full file path.
2. When the command outputs Success, the app has been installed successfully and is ready to use.

## Glossary

- APK (Android Package Kit): the file used to install the app on a phone
- CI (Continues Integration) : an automation system that builds and tests the app every time someone changes the code.
- Artifact: A file produced by the build, such as the APK, which you can download and install.
- SDK (Software Development Kit): a bundle of tools for building the app.
- ADB (Android Debug Bridge) is a command-line tool that allows your computer to communicate with an Android device.
- .zshrc file: it's a hidden setting file terminal reads each time it opens. Adding ADB here means you can use it from any folder.

## Troubleshooting

- If ./zshrc file doesn't exists yet, create it by coping the following command in your terminal: `touch ~/.zshrc`
