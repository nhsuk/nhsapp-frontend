---
layout: layouts/docs.njk
title: Prototyping
order: 2
section: Android
subsection: Get started
theme: Get started
---

To design and test features or changes for the native Android NHS App, we recommend that you prototype in code rather than in Figma or other visual tools.

This is especially important because the visual appearance and behaviour will vary much more than with the web-based app. It changes based on the version of Android, the make and size of the device, and the user’s settings and accessibility features, for example font size, dark mode and high contrast text.

Unlike the existing [web-based NHS App prototypes](/get-started/nhsapp-prototype/) which use HTML and Nunjucks, for the Android app you will use a language called Kotlin and a framework called [Jetpack Compose](https://developer.android.com/compose).

## Tools you will need

To build a prototype for the native Android app, you will need:

- a Mac, Windows or Linux computer
- the [Android Studio app](https://developer.android.com/studio)
- a [GitHub](https://github.com) account
- access to an Android phone or tablet to test on (you can use the Android emulator but testing on real hardware is recommended)

<!-- TODO: The Android prototype and design system repositories are currently private to NHSDigital. Confirm how people request access, and add a line here about it. -->

## Creating a new prototype

You can create a new prototype by starting a new project in Android Studio. Go to ‘File’, then ‘New’, then ‘New Project’, and choose the ‘Empty Activity’ template. This creates an app that uses Jetpack Compose.

To use the NHS Android design system, add the design system library file (`designsystem.aar`) to your project’s `app/libs` folder, then add it as a dependency in `app/build.gradle.kts`:

```kotlin { .nhsuk-code--button }
dependencies {
    implementation(files("libs/designsystem.aar"))
}
```

<!-- TODO: The design system is not yet published as a package (for example to Maven Central or GitHub Packages). Confirm where people should get designsystem.aar from, and replace this section with a link to an "Adding the design system" page (the Android equivalent of /ios/installing/) once it is published. -->

Alternatively, you can begin by cloning the [NHS App Android prototype](https://github.com/NHSDigital/nhsapp-prototype-native-android) from GitHub. This already has the design system added, and contains the home screen, bottom navigation and some example screens to get you started.

To clone it in Android Studio, go to ‘File’, then ‘New’, then ‘Project from Version Control’, and paste the repository’s URL.

<!-- TODO: iOS links to a separate, minimal example app to use as a template (native-nhsapp-ios-prototype-example). Decide whether we want an equivalent minimal Android example, or whether the full prototype is the right starting point. -->

## Adding screens

Prototype new screens by creating a new Kotlin file for each one, named after what it does, for example `FindAPharmacy.kt`.

To create a new Kotlin file in Android Studio, right-click the package you want to add it to in the ‘Project’ panel, then choose ‘New’, then ‘Kotlin Class/File’, and choose ‘File’.

In the file, add a function marked `@Composable` for the screen, and a function marked `@Preview` so you can preview the screen in Android Studio as you edit it. Wrap the preview in `NHSAppTheme` so it uses the NHS colours and typography.

Your file should look like this:

```kotlin { .nhsuk-code--button }
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import uk.nhs.design.system.components.NHSLargeTopAppBarScaffold
import uk.nhs.design.system.components.NHSPrimaryButton
import uk.nhs.design.system.theme.NHSAppTheme

@Composable
fun FindAPharmacy(onBack: () -> Unit) {
    NHSLargeTopAppBarScaffold(
        title = "Find a pharmacy",
        onBackClick = onBack
    ) { padding ->
        Column(
            modifier = Modifier
                .padding(padding)
                .padding(horizontal = 16.dp)
        ) {
            Text(
                text = "Hello, World!",
                style = MaterialTheme.typography.bodyLarge
            )
            NHSPrimaryButton(
                text = "Continue",
                onClick = {}
            )
        }
    }
}

@Preview(showBackground = true, showSystemUi = true)
@Composable
private fun FindAPharmacyPreview() {
    NHSAppTheme {
        FindAPharmacy(onBack = {})
    }
}
```

Inside the screen, add [components](/android/components/) such as [buttons](/android/buttons/), and use the [colour](/android/colour/) and [typography](/android/typography/) styles from the theme.

<!-- TODO: iOS links to form, list and scroll view layouts here. Link to the Android layout guidance once it exists. -->

To check your screen with different settings, add more `@Preview` annotations, for example with `uiMode = Configuration.UI_MODE_NIGHT_YES` for dark mode or `fontScale = 2f` for large text.

## Running your prototype

To run your prototype, choose a device from the device list in the Android Studio toolbar and select ‘Run’.

You can [create a virtual device in the Android emulator](https://developer.android.com/studio/run/managing-avds) using the Device Manager, or [run the app on an Android phone or tablet](https://developer.android.com/studio/run/device) connected by USB or Wi-Fi. To use a real device, you’ll need to turn on developer options and USB or wireless debugging on it first.

## Sharing your prototype

To share your prototype with other people so they can try it on their own Android phone or tablet, you can upload it to Google Play for internal testing. People you invite can then [install the test app from Google Play](/android/install-test-app/).

<!-- TODO: There is no Android equivalent of the iOS "Uploading to TestFlight" page yet. Write an "Uploading to Google Play" page covering building a signed release (the prototype reads signing details from keystore.properties), uploading to the internal testing track in the Google Play Console, and who has access to do this. Link to it from here. -->
