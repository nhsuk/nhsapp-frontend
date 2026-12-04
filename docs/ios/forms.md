---
layout: layouts/docs.njk
title: Forms
section: iOS
subsection: Layouts
theme: Layouts
---

Form views let users answer [questions](/patterns/questions/) or change settings.

![A form asking how to be contacted, with Email and Text message selected, Phone off, and a Continue button at the bottom. Back and Close buttons appear at the top.](/assets/images/ios/form.png)

## When to use

Use a form view when the screen collects user input or configuration, for example using [toggles](/ios/toggle), pickers or text fields.

## When not to use

Do not use a form view if the screen contains a list of similar items that the user can navigate to or take actions on, use [list views](/ios/lists) instead.

If the screen only contains content and buttons or links, use a [scroll view](/ios/scroll-views) instead.

## How to use

Use a standard SwiftUI `Form` and apply styling by adding a `formStyle(.nhsForm)` modifier. This will automatically apply the toggle style to any included toggles.

Add a `formActions { }` modifier to contain the primary button. This will pin it to the bottom of the screen, with the content scrolling beneath it.

If an answer is required, disable the Continue button until one has been given.

This example shows a form with some toggles:

```swift { .nhsuk-code--button }
@State private var email = false
@State private var phone = false
@State private var textMessage = false

var body: some View {
    Form {
        Title("How do you want to be contacted about this?")

        Section {
            Toggle("Email", isOn: $email)
            Toggle("Phone", isOn: $phone)
            Toggle("Text message", isOn: $textMessage)
        }
        .nhsSectionStyle()
    }
    .formStyle(.nhsForm)
    .formActions {
        Button("Continue") {
            // Action would go here
        }
        .buttonStyle(.nhsPrimary)
        .disabled(!email && !phone && !textMessage)
    }
}
```

For full documentation, see [SwiftUI: Form](https://developer.apple.com/documentation/SwiftUI/Form) on the Apple developer documentation website.
