---
layout: layouts/docs.njk
title: Alerts
discussionID: 712
section: iOS
subsection: Components
theme: Components
---

Use alerts to interrupt users with important, unexpected information, to check how they want to proceed.

![Screenshot of a popup with the text 'For security reasons, we'll log you out of the NHS App in 1 minute' and a single button labelled 'Stay logged in'](/assets/images/ios/alert-log-out.png)

## When to use

Use alerts when there is critical information users need to know before continuing. This includes when users approach the inactivity time-out limit for the app, to check if they want to stay logged in.

## When not to use

Do not use alerts to confirm actions that users have made from a toolbar button. Instead, use a confirmation dialog (`confirmationTitle`). See the [toolbar](/ios/toolbar) guidance for more details.

Do not use alerts for common actions. Use them sparingly. The more often users encounter alerts, the less likely they are to pay attention to them. Alerts are intentionally disruptive, so using them too frequently will also make journeys harder and longer to complete.

## How to use

Alerts consist of:

- a title
- optional informative text
- up to three buttons

Titles should be direct and concise. They should be no longer than two lines, and they should quickly convey what users need to know or decide. Titles are often best phrased as a question.

Use one or two lines of informative text if you need to expand on the title with more details. Use a full sentence with a full stop at the end.

Button text should be one or two words long, and should use a verb, or a verb phrase. Always use “Cancel” for a button that cancels an alert’s action, in keeping with [Apple’s alert design guidance](https://developer.apple.com/design/human-interface-guidelines/alerts).

Affirmative buttons, which confirm the user wants to go ahead, should always be placed on the right-hand side. Cancelling buttons, which dismiss the alert and stay on the current screen, should be placed on the left-hand side.

Use the standard SwiftUI `.alert` function to present alerts:

```swift { .nhsuk-code--button }

.alert("For security reasons, we'll log you out of the NHS App in 1 minute.", isPresented: $showLogoutAlert) {
    Button("Log out", role: .destructive) { }
    Button("Stay logged in", role: .cancel) { }
}
```

## Research

Alerts and variations of their content have been included in several research rounds.
