---
layout: layouts/docs.njk
title: Adding the design system
order: 2
section: Android
subsection: Get started
theme: Get started
---

The Android design system for the NHS App is a library for [Jetpack Compose](https://developer.android.com/compose), shared as an [Android library file](https://developer.android.com/studio/projects/android-library#aar-contents) (an AAR file).

To use it, you’ll need to add the library as a dependency to your prototype or production app.

At the moment, you need to build the library file yourself from the design system’s source code and add it to your app by hand. We plan to make this process easier soon and will update this guidance when that happens.

If you started from the NHS App Android prototype repo, the library is already added. You only need to follow the steps for [updating the design system](#updating-the-design-system).

## Before you start

You’ll need:

- [Android Studio](https://developer.android.com/studio)
- a [GitHub](https://github.com) account with access to the Android design system repo, which is currently private
- an app that uses Jetpack Compose, with a minimum SDK of 26 (Android 8.0) or higher and a compile SDK of 37 – if you do not have one yet, follow the steps for [creating an app](#creating-an-app)

## Creating an app

If you do not have an app yet, create one in Android Studio:

1. Go to ‘File’, then ‘New’, then ‘New Project’.
2. Under ‘Phone and Tablet’, choose ‘Empty Activity’, then select ‘Next’. Do not choose ‘Empty Views Activity’, because it does not use Jetpack Compose.
3. For ‘Minimum SDK’, choose ‘API 26 (“Oreo”; Android 8.0)’ or higher.
4. Select ‘Finish’.

## Building the library file

In Android Studio:

1. Go to ‘File’, then ‘New’, then ‘Project from Version Control’.
2. In the URL box, enter `https://github.com/NHSDigital/nhsapp-design-system-android`.
3. Select 'Clone', then open the project when it has downloaded. If you’re asked to, sign in to GitHub.
4. Open the ‘Terminal’ tool window, and switch to the latest release. You can find the latest version on the [design system’s releases page](https://github.com/NHSDigital/nhsapp-design-system-android/releases), where it’s marked ‘Latest’, or list all versions by running `git tag`. For example, to switch to version 0.1.0:

```bash { .nhsuk-code--button }
git checkout v0.1.0
```

5. Build the library file:

```bash { .nhsuk-code--button }
./gradlew :designsystem:assembleRelease
```

On Windows, use `gradlew.bat :designsystem:assembleRelease` instead.

When it has finished, the library file will be at `designsystem/build/outputs/aar/designsystem-release.aar`. Android Studio’s ‘Android’ view hides the `build` folder, so to see it, open the menu at the top of the ‘Project’ tool window and change it from ‘Android’ to ‘Project’. To find the file on your computer, right-click it, then choose ‘Open In’, then ‘Finder’ (or ‘Explorer’ on Windows).

## Adding the library to your app

1. In your app’s project in Android Studio, open the menu at the top of the ‘Project’ tool window, which usually says ‘Android’, and change it to ‘Project’. The ‘Android’ view hides the `libs` folder.
2. If there’s no `libs` folder inside the `app` folder, right-click the `app` folder, then choose ‘New’, then ‘Directory’, and name it `libs`. This is an ordinary folder. It should be directly inside `app`, next to `build.gradle.kts`, not inside `src`.
3. Copy `designsystem-release.aar` from the design system project, then right-click the `libs` folder and choose ‘Paste’. You can also drag the file into the folder.
4. Rename the file to `designsystem.aar`. To do this, right-click it, then choose ‘Refactor’, then ‘Rename’. The file should now be at `app/libs/designsystem.aar`.
5. Open your app’s `gradle/libs.versions.toml` file. This is your app’s version catalog, which lists the libraries your app uses and their versions. Add these lines to the `[versions]` and `[libraries]` sections. If the file already has an entry with the same name, do not add it again – just check its version.

```toml { .nhsuk-code--button }
[versions]
activityCompose = "1.13.0"
appcompat = "1.8.0"
browser = "1.10.0"
coil = "3.6.2"
composeBom = "2026.09.00"
kotlin = "2.4.10"

[libraries]
androidx-activity-compose = { group = "androidx.activity", name = "activity-compose", version.ref = "activityCompose" }
androidx-appcompat = { group = "androidx.appcompat", name = "appcompat", version.ref = "appcompat" }
androidx-browser = { group = "androidx.browser", name = "browser", version.ref = "browser" }
androidx-compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "composeBom" }
androidx-material-icons-extended-android = { group = "androidx.compose.material", name = "material-icons-extended-android" }
androidx-material3 = { group = "androidx.compose.material3", name = "material3" }
androidx-material3-adaptive = { group = "androidx.compose.material3.adaptive", name = "adaptive" }
androidx-material3-adaptive-navigation-suite = { group = "androidx.compose.material3", name = "material3-adaptive-navigation-suite" }
androidx-ui = { group = "androidx.compose.ui", name = "ui" }
androidx-ui-graphics = { group = "androidx.compose.ui", name = "ui-graphics" }
androidx-ui-tooling = { group = "androidx.compose.ui", name = "ui-tooling" }
androidx-ui-tooling-preview = { group = "androidx.compose.ui", name = "ui-tooling-preview" }
coil-compose = { group = "io.coil-kt.coil3", name = "coil-compose", version.ref = "coil" }
coil-network-okhttp = { group = "io.coil-kt.coil3", name = "coil-network-okhttp", version.ref = "coil" }
```

If you created your app from the ‘Empty Activity’ template, it already has `activityCompose`, `composeBom` and `kotlin`, but usually with older versions. Change them to the versions above, or keep them if they are newer. It also already has the `androidx-activity-compose`, `androidx-compose-bom`, `androidx-material3` and `androidx-ui` entries.

The Compose libraries do not have their own versions, because the Compose BOM (bill of materials) sets them.

Your app needs Kotlin 2.4.10 or later, because the design system was built with it.

6. Open your app’s `app/build.gradle.kts` file and add the design system library to the `dependencies` block:

```kotlin { .nhsuk-code--button }
implementation(files("libs/designsystem.aar"))
```

7. Add the libraries that the design system uses to the same `dependencies` block. These are not included in the library file, so your app needs to add them too. Some of them will already be there if you used the ‘Empty Activity’ template, so do not add them twice.

Your `dependencies` block should include:

```kotlin { .nhsuk-code--button }
dependencies {
    implementation(files("libs/designsystem.aar"))

    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.androidx.activity.compose)
    implementation(libs.androidx.appcompat)
    implementation(libs.androidx.browser)
    implementation(libs.androidx.material.icons.extended.android)
    implementation(libs.androidx.material3)
    implementation(libs.androidx.material3.adaptive)
    implementation(libs.androidx.material3.adaptive.navigation.suite)
    implementation(libs.androidx.ui)
    implementation(libs.androidx.ui.graphics)
    implementation(libs.androidx.ui.tooling.preview)
    implementation(libs.coil.compose)
    implementation(libs.coil.network.okhttp)

    debugImplementation(libs.androidx.ui.tooling)
}
```

These versions are for design system version 0.1.0. If you build a different version, check the `dependencies` block in `designsystem/build.gradle.kts` and the versions in `gradle/libs.versions.toml` in the design system repository.

Android Studio may underline some versions and say that a newer version is available. You can ignore this.

Then go to ‘File’ and select ‘Sync Project with Gradle Files’.

If the sync fails with an error that starts ‘Null extracted folder for artifact’, Android Studio cannot find the library file. Check that the file is at `app/libs/designsystem.aar`, is called exactly `designsystem.aar` (not `designsystem-release.aar`), and is not inside `src`, then sync again.

If the build fails with ‘Module was compiled with an incompatible version of Kotlin’, check that `kotlin` in `gradle/libs.versions.toml` is 2.4.10 or later, then sync again.

After you’ve added the library, there’s one more thing to do so your app uses the NHS colours, fonts and shapes. Wrap your app’s content in `NHSAppTheme`, for example in `MainActivity.kt`:

```kotlin { .nhsuk-code--button }
import uk.nhs.design.system.theme.NHSAppTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            NHSAppTheme {
                // Your app’s screens
            }
        }
    }
}
```

If you skip this step, your app will still build, but it will use the default Material colours and fonts, and won’t switch to the NHS dark mode or high contrast colours.

## Updating the design system

Whenever there’s a new release of the design system, you’ll need to update the library file in your app.

To do this:

1. Open the design system project in Android Studio.
2. In the ‘Terminal’ tool window, get the latest changes and switch to the new release, for example:

```bash { .nhsuk-code--button }
git fetch --tags
git checkout v0.2.0
```

3. Build the library file again, and replace `app/libs/designsystem.aar` in your app with the new `designsystem-release.aar`.
4. Check whether the design system’s dependencies have changed, and update your app’s `gradle/libs.versions.toml` file and `dependencies` block to match.
5. Go to ‘File’ and select ‘Sync Project with Gradle Files’.
