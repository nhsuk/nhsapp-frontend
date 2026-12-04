---
layout: layouts/docs.njk
title: Adding the design system
order: 1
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
- an app that uses Jetpack Compose, with a minimum SDK of 26 (Android 8.0) or higher and a compile SDK of 37

## Building the library file

In Android Studio:

1. Locate the repository URL by searching for `nhsapp-design-system-android` in GitHub.
2. Go to ‘File’, then ‘New’, then ‘Project from Version Control’.
3. Enter the repository URL. If you’re asked to, sign in to GitHub.
4. Select ‘Clone’, then open the project when it has downloaded.
5. Open the ‘Terminal’ tool window, and switch to the latest release, for example version 0.1.0:

   ```bash { .nhsuk-code--button }
   git checkout v0.1.0
   ```

6. Build the library file:

   ```bash { .nhsuk-code--button }
   ./gradlew :designsystem:assembleRelease
   ```

   On Windows, use `gradlew.bat :designsystem:assembleRelease` instead.

When it has finished, the library file will be at `designsystem/build/outputs/aar/designsystem-release.aar`.

## Adding the library to your app

1. Copy `designsystem-release.aar` into your app’s `app/libs` folder (create the folder if it does not exist) and rename it to `designsystem.aar`.
2. Open your app’s `app/build.gradle.kts` file and add the library to the `dependencies` block.
3. Add the libraries that the design system uses. These are not included in the library file, so your app needs to add them too. Some of them may already be in your app.

Your `dependencies` block should include:

```kotlin { .nhsuk-code--button }
dependencies {
    implementation(files("libs/designsystem.aar"))

    implementation(platform("androidx.compose:compose-bom:2026.09.00"))
    implementation("androidx.activity:activity-compose:1.13.0")
    implementation("androidx.appcompat:appcompat:1.8.0")
    implementation("androidx.browser:browser:1.10.0")
    implementation("androidx.compose.material:material-icons-extended-android:1.7.8")
    implementation("androidx.compose.material3:material3:1.4.0")
    implementation("androidx.compose.material3:material3-adaptive-navigation-suite:1.4.0")
    implementation("androidx.compose.material3.adaptive:adaptive:1.3.0")
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-graphics")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("io.coil-kt.coil3:coil-compose:3.6.2")
    implementation("io.coil-kt.coil3:coil-network-okhttp:3.6.2")

    debugImplementation("androidx.compose.ui:ui-tooling")
}
```

These versions are for design system version 0.1.0. If you build a different version, check the `dependencies` block in `designsystem/build.gradle.kts` and the versions in `gradle/libs.versions.toml` in the design system repository.

Then go to ‘File’ and select ‘Sync Project with Gradle Files’.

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
4. Check whether the design system’s dependencies have changed, and update your app’s `dependencies` block to match.
5. Go to ‘File’ and select ‘Sync Project with Gradle Files’.
