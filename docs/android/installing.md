---
layout: layouts/docs.njk
title: Adding the design system
order: 2
section: Android
subsection: Get started
theme: Get started
---

The Android design system for the NHS App is a library for [Jetpack Compose](https://developer.android.com/compose), shared as an [Android library file](https://developer.android.com/studio/projects/android-library#aar-contents) (an AAR file). At the moment, you need to build the library file yourself and add it to your app by hand. We plan to make this easier soon.

If you started from the NHS App Android prototype repo, the library is already added. You only need to follow the steps for [updating the design system](#updating-the-design-system).

## Before you start

You’ll need:

- [Android Studio](https://developer.android.com/studio)
- a [GitHub](https://github.com) account with access to the Android design system repo, which is currently private
- an app made with Android Studio’s ‘Empty Activity’ template (not ‘Empty Views Activity’), with a ‘Minimum SDK’ of API 26 (Android 8.0) or higher
- Kotlin 2.4.10 or later – the steps below set this for you

In Android Studio, change the menu at the top of the ‘Project’ tool window from ‘Android’ to ‘Project’. The ‘Android’ view hides the `build` and `libs` folders that you’ll need.

## Building the library file

1. In Android Studio, go to ‘File’, then ‘New’, then ‘Project from Version Control’, and enter `https://github.com/NHSDigital/nhsapp-design-system-android`. Sign in to GitHub if you’re asked to.
2. In the ‘Terminal’ tool window, switch to the latest release and build the library file. The latest version is marked ‘Latest’ on the [design system’s releases page](https://github.com/NHSDigital/nhsapp-design-system-android/releases). For example, for version 0.1.0:

```bash { .nhsuk-code--button }
git checkout v0.1.0
./gradlew :designsystem:assembleRelease
```

On Windows, use `gradlew.bat` instead of `./gradlew`.

The library file will be at `designsystem/build/outputs/aar/designsystem-release.aar`.

## Adding the library to your app

1. In your app’s project, right-click the `app` folder, then choose ‘New’, then ‘Directory’, and name it `libs`. Skip this if the folder already exists.
2. Copy `designsystem-release.aar` into the `libs` folder and rename it to `designsystem.aar`.
3. Add these lines to the `[versions]` and `[libraries]` sections of your app’s `gradle/libs.versions.toml` file. If a line with the same name is already there, keep whichever version is newer.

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

4. Make sure the `dependencies` block in your app’s `app/build.gradle.kts` file includes these lines. The first line, `implementation(files("libs/designsystem.aar"))`, adds the design system. The others add libraries that it uses.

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

5. Go to ‘File’ and select ‘Sync Project with Gradle Files’.

## Using the NHS theme

Wrap your app’s content in `NHSAppTheme`, for example in `MainActivity.kt`:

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

Without it, your app will use the default Material colours and fonts, and won’t switch to the NHS dark mode or high contrast colours.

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
4. Check whether the design system’s dependencies have changed. The versions on this page are for design system version 0.1.0. Compare them with `designsystem/build.gradle.kts` and `gradle/libs.versions.toml` in the design system project, and update your app’s `gradle/libs.versions.toml` file and `dependencies` block to match.
5. Go to ‘File’ and select ‘Sync Project with Gradle Files’.

## Troubleshooting

If the sync fails with ‘Null extracted folder for artifact’, Android Studio cannot find the library file. Check that it’s called exactly `designsystem.aar` and is in `app/libs`, not inside `src`.

If the build fails with ‘Module was compiled with an incompatible version of Kotlin’, check that `kotlin` in `gradle/libs.versions.toml` is 2.4.10 or later.

If Android Studio says that a newer version of a library is available, you can ignore this.
