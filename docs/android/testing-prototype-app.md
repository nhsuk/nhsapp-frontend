---
layout: layouts/docs.njk
title: Testing a prototype app 
order: 3
section: Android
subsection: Get started
theme: Get started
help: no
---

Use this guidance to test a prototype build of the Android app on your phone. There is a glossary at the end of the guidance if you need help understanding the terms used.

## Before you start

You'll need:

- Access to the project in Azure DevOps. If you need access to Azure DevOps, follow the [Confluence setup guidance](https://nhsd-confluence.digital.nhs.uk/spaces/NO/pages/583846030/Tooling+Access+-+Role+Templates).
- An Android phone with access to Google drive or Email.
- A USB cable.

There are two ways to install an APK (Android Package Kit) from Azure DevOps pipeline onto an Android phone:

- Option 1: Install the APK using sideloading. Download the APK onto your phone using Email or Google Drive and install it directly.
- Option 2: Install the APK using ADB (Android Debug Bridge).

## Step 1: Download the APK (Android Package Kit) from the pipeline

1. In Azure DevOps, go to Pipelines and open Prototype Android App CI.
2. Open your latest successful PR build (green status). Failed runs may not have published artifacts.
3. On the run summary section, under **Related**, click **Published**
4. Click the three dots (⋮) next to the artifact and select **Download artifact**.
5. Unzip the downloaded build by double-clicking the ZIP file to extract its contents. Open the extracted folder and locate the .apk file.
6. Use the .apk file, not the .aab file.
   An Android App Bundle (.aab) is intended for uploading to the Google Play Store and cannot be installed directly onto a phone.

## Option 1: Install using sideloading

### Step 1: Send the APK into your phone

#### Method A: Using Email

1. Open your email.
2. Create a new email and attach the downloaded .apk file.
3. Send the email to an address you can access on your Android phone.
4. Open the email on your phone.
5. Download the attached APK.

Note: Some email providers block APK attachments. If this happens, use Google Drive instead.

#### Method B: Using Google Drive

1. On your computer, go to drive.google.com and sign in
2. Click **New**, then **File upload**.
3. Pick the APK file and wait for it to finish uploading.
4. On your Android phone, open the Google Drive app and sign in with the same account.
5. Find the APK in My Drive, tap the three dots (⋮) next to the file.
6. Select **Download**.

### Step 2: Install the downloaded APK

Once the APK is downloaded onto your phone:

1. Open the Files or My Files app.
2. Navigate to the Downloads folder.
3. Tap the .apk file.
4. If prompted, enable "Allow from this source", for the app opening the APK.
5. Tap **Install**. Google Play Protect may ask you to scan the app before installing. Tap **Install without scanning** to carry on.
6. Once installation is complete, tap **Open**.
7. Once the app's installed, switch "Install unknown apps" back off. Open **Settings** and search for "unknown apps". Tap the app you installed from e.g. **Files** or **Outlook**. Then turn the toggle off. This stops anything else installing through that app without you knowing.

### Step 3: Verify the installation

1. Open the installed app.
2. Check that the app launches successfully.
3. Confirm that the expected changes are present.
4. Test the functionality you intended to verify.

## Option 2: Install using ADB

Note: These steps are for macOS. Steps 1 & 2 only need doing once.

### Step 1: Enable Developer options and USB debugging

1. On your phone, open **Settings** > **About phone**.
2. Tap **Build number** seven times. Enter your PIN if prompted. You should see the message: You are now a developer. On some phones, Build number is located under **Software information**.
3. Return to **Settings** and open **Developer options** (often under System).
4. Under **Debugging**, enable **USB debugging**.

### Step 2: Set Up ADB (Android Debug Bridge)

1. Find the location of the Android SDK (Software Development Kit) Platform Tools in Android Studio by opening Settings > Languages & Frameworks > Android SDK and copying the Android SDK Location.
2. Create the ~/.zshrc file by copying and running the following command in your terminal: `touch ~/.zshrc`
3. Open the file by running: `open ~/.zshrc`
4. Move to the bottom of the file and add: `export PATH="$PATH:/Users/<your-username>/Library/Android/sdk/platform-tools"` (replace everything between the colon and /platform-tools with the SDK location you copied).
5. Save and close the file.
6. Run: `source ~/.zshrc`
7. Run: `adb version`. You should see a line beginning with Android Debug Bridge version.
8. If you see command not found, verify that the Platform Tools path in ~/.zshrc is correct.
9. Connect your phone via USB and run `adb devices` in terminal.
10. Unlock your phone and tap **Allow** when prompted with "Allow USB debugging?". Select **Always allow from this computer**.
11. Run `adb devices` again. Your phone should appear with the status device.

### Step 3: Install the APK

1. Run: `adb install -r` and then drag the APK file into the Terminal window to insert its full file path. The -r flag reinstalls the app while preserving its existing data.
2. When the command outputs Success, the app has been installed successfully and is ready to use.

## Glossary

- ADB (Android Debug Bridge): a command-line tool that allows your computer to communicate with an Android phone.
- APK (Android Package Kit): the file used to install the app on a phone.
- Artifact: A file produced by the build, such as the APK, which you can download and install.
- CI (Continuous Integration): an automation system that builds and tests the app every time someone changes the code.
- SDK (Software Development Kit): a bundle of tools for building the app.
- ~/.zshrc file: it's a hidden settings the file terminal reads each time it opens. Adding ADB here means you can use it from any folder.

## Troubleshooting

- If ~/.zshrc file doesn't exist yet, create it by copying the following command in your terminal: `touch ~/.zshrc`
