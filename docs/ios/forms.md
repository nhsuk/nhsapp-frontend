---
layout: layouts/docs.njk
title: Forms
section: iOS
subsection: Layouts
theme: Layouts
---

Form views let users answer questions or change settings.

![Screenshot showing a title 'Do you have any of these health conditions?' with off toggles for Asthma, Diabetes, Hay fever, High blood pressure and Sleep apnoea, and a Continue button at the bottom of the screen](/assets/images/ios/form.png)

## When to use

Use a form view when the screen collects user input or configuration, for example using [toggles](/ios/toggle), pickers or text fields.

## When not to use

Do not use a form view if the screen contains a list of similar items that the user can navigate to or take actions on, use [list views](/ios/lists) instead.

If the screen only contains content and buttons or links, use a [scroll view](/ios/scroll-views) instead.

## How to use

Use a standard SwiftUI `Form` and apply styling by adding a `formStyle(.nhsForm)` modifier. This will automatically apply the toggle style to any included toggles.

Add a `formActions { }` modifier to contain the primary button. This will pin it to the bottom of the screen, with the content scrolling beneath it.

This example shows a form with some toggles:

```swift { .nhsuk-code--button }
@State private var hasAsthma = false
@State private var hasDiabetes = false
@State private var hasHayFever = false
@State private var hasHighBloodPressure = false
@State private var hasSleepApnoea = false

var body: some View {
    Form {
        Title("Do you have any of these health conditions?")

        Section {
            Toggle("Asthma", isOn: $hasAsthma)
            Toggle("Diabetes", isOn: $hasDiabetes)
            Toggle("Hay fever", isOn: $hasHayFever)
            Toggle("High blood pressure", isOn: $hasHighBloodPressure)
            Toggle("Sleep apnoea", isOn: $hasSleepApnoea)
        }
        .nhsSectionStyle()
    }
    .formStyle(.nhsForm)
    .formActions {
        Button("Continue") {
            // Action would go here
        }
        .buttonStyle(.nhsPrimary)
    }
}
```

### Submitting a form

When submitting a form that requires a request to a server, consider what should happen next. If the user needs to know that the request was successful, or if the response determines which screen to show next, show the submit button in a [loading state](/ios/buttons#loading-button).

If the user doesn’t need to know that the request was immediately successful, for example, sending some feedback on a service, the request should be asynchronously sent in the background to avoid delaying the user.

To stop users changing the form while it is being submitted, disable the form and put only the submit button into the loading state. The other buttons and inputs turn grey, and the submit button keeps its colours:

![Screenshot of 2 'Notifications' forms side by side. On the left, the toggles, the green 'Save preferences' button and the 'Cancel' button are active. On the right, the toggles and 'Cancel' button are greyed out, and the green button shows a spinner and 'Saving'](/assets/images/ios/button-loading-form.png)

```swift { .nhsuk-code--button }
Form {
    Toggle("Appointments", isOn: $appointments)
    Toggle("Prescriptions", isOn: $prescriptions)
}
.formStyle(.nhsForm)
.formActions {
    Button("Save preferences") { save() }
        .buttonStyle(.nhsPrimary)
        .nhsButtonLoading(isSaving, title: "Saving")
    Button("Cancel") { cancel() }
        .buttonStyle(.nhsSecondary)
}
.disabled(isSaving)
```

Apply `.nhsButtonLoading()` to the submit button only. If you apply it to `.formActions` or another container, every NHS-styled button inside it will show the loading state.

For full documentation, see [SwiftUI: Form](https://developer.apple.com/documentation/SwiftUI/Form) on the Apple developer documentation website.
