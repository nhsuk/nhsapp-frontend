---
layout: layouts/docs.njk
title: Use default controls
description: When we design native NHS app screens for Android, we start with the controls that come with Jetpack Compose and Material 3. We change them only as much as we need to for them to feel like the NHS.
order: 4
section: Android
subsection: Get started
theme: Get started
---

This applies to the native Android app. It does not apply to the web-based parts of the NHS app. There's also [guidance on using default controls on iOS](/ios/use-default-controls/).

## Why we use default controls

People use the NHS app alongside lots of other apps on their Android phone. They already know how a switch, the back gesture or a list works. If our controls behave the same way, people do not have to learn anything new.

Default controls also come with a lot of things built in, including:

- support for TalkBack, Switch Access and Voice Access
- text that scales with the user's font size and display size settings
- dark theme and high contrast text
- touch targets that are big enough, and visual feedback when they're tapped
- the system back gesture, including predictive back
- right-to-left layouts and translation for system text

If you build a control from scratch, your team has to rebuild and test all of these. It's easy to miss one, and it's hard to keep them working as Android and Material 3 change.

![On the left, a Material 3 switch in NHS blue. It is read out by TalkBack as a switch, scales with font size, works in dark theme, has a large enough touch target with visual feedback, and improves with Material 3 updates. On the right, a similar-looking switch built from scratch is read out as an image, its layout breaks at large font sizes, its dark theme colours are set by hand, its touch target and feedback have to be rebuilt, and it falls behind Material 3 updates.](/assets/images/native/default-vs-custom-android.svg)

Default controls keep up with Android and Material 3, so nobody has to decide whether a custom control should match the old look or the new one. Parts that come from Android itself, such as the back gesture, system dialogs and permission prompts, always match the version of Android the person is using. Material 3 components come with the app, so they update when we update the Material 3 library. For example, when Google introduced Material 3 Expressive, with new shapes, sizes and motion, screens built with standard Material 3 components could take it on without being redesigned. A custom control would have looked out of place until someone rebuilt it.

## Follow Google's guidelines

[Material 3](https://m3.material.io/) and [Android Developers design guidance](https://developer.android.com/design/ui/mobile) explain how Android controls should look and behave. Treat them as the starting point for any native Android design decision. NHS app guidance builds on them, so if this site does not cover something, try to follow Google's guidance.

## How the design system follows this approach

Most of the NHS app design system for Android is not built from scratch. Our components use Material 3's own controls. They add NHS colour and typography and make small, deliberate changes, but keep the control's behaviour.

![Three stacked layers. At the bottom is Android, with Jetpack Compose and Material 3, which provide behaviour, accessibility, gestures and system settings. In the middle is the NHS app design system, which adds NHS colour, typography and small, deliberate changes. At the top is your screen, where your team adds content and the user journey.](/assets/images/native/wrapper-layers-android.svg)

In Jetpack Compose, you change how controls look mainly through the Material theme, which sets colours, typography and shapes for the whole app. The controls keep working the same way.

The design system uses 3 approaches:

1. **Set NHS colours, typography and shapes in the theme.** The NHS app theme applies these to every standard Material 3 component on the screen.
2. **Wrap a Material 3 component with NHS defaults.** For example, the NHS switch is a Material 3 switch with NHS colours, and the NHS switch row adds a label and makes the whole row tappable.
3. **Create a new component for something Material 3 does not have.** For example, the banner card and the information card.

Most components are built in the first 2 ways:

- [buttons](/android/buttons/) use Material 3 buttons with NHS colours and sizes
- switches and switch rows use the Material 3 switch
- radio groups use Material 3 radio buttons
- checkbox rows use the Material 3 checkbox
- small, medium and large top app bars use the Material 3 top app bars
- [typography](/android/typography/) uses the Material 3 type scale in the NHS font, set by the theme
- [colour](/android/colour/) uses NHS colours, set by the theme

Use checkboxes when people can choose more than one option from a list. Use a switch to turn a single setting on or off.

## The same component looks different on each platform

An NHS switch looks like a Material switch on Android and an iOS toggle on iPhone. This is intentional.

We aim for the NHS app to feel like the NHS on both platforms, not to look identical on both. We keep the brand the same: colour, typography, icons where we can, and the words we use. We let each platform keep its own controls, navigation and gestures.

![The same NHS notifications screen on iPhone, on the left, and Android, on the right, with the same NHS blue, typography and words. Both have a large 'Notifications' title, 4 settings in a white card (Appointment reminders and Prescription updates on, Messages from your GP surgery and Health campaigns off), the text 'You can change these at any time' and a green Save button. On iPhone there is a round back button with a chevron, rows separated by lines and iOS toggles. On Android there is a back arrow in the top app bar, rows separated by small gaps and Material 3 switches, with a tick on the thumb when on and a dash when off.](/assets/images/native/same-component-two-platforms.png)

Do not copy an iOS design onto Android, or the other way round. For example, on Android do not:

- add a back button with a chevron, because Android users go back with the system back gesture or the back arrow in the top app bar
- use iOS-style toggles instead of Material 3 switches
- use SF Symbols instead of Material Symbols

## What to change and what to leave alone

It's usually fine to change:

- colour, using the NHS colours in the design system
- typography, using the NHS type styles, which still scale with the user's font size
- icons, labels and content
- spacing, within what the Material 3 guidelines allow

Try not to change:

- the shape, size or touch target of a control
- how a control behaves, for example how a switch or radio button responds to a tap
- system gestures, such as going back or pulling to refresh
- system screens, such as share sheets and permission prompts
- how text scales, or the maximum size it can reach

## Before you build something custom

Work through these steps in order.

![Four steps in order: 1, use an NHS app design system component. 2, use the platform's default control. 3, adapt a default control using the platform's own options. 4, shown as a last resort, build a custom control. Most needs are met by steps 1 to 3. If you reach step 4, test with assistive technology and propose it to the design system team.](/assets/images/native/decision-order.svg)

1. Use a component from the [Android design system](/android/components/).
2. Use a standard Material 3 component, following Google's guidance.
3. Adapt a standard component with the theme or the component's own colour and size options.
4. Build a custom control only if there's a clear user need that none of these meet.

If you do build a custom control, [prototype it in code](/community/prototype-to-design-system/) and test it with real users, TalkBack, large font sizes and dark theme. Then [propose it to the design system team](/community/propose-components-or-patterns/) so other teams can use it too.

If you're not sure whether to use a default control, ask in the [#nhsapp-design-system](https://nhsdigitalcorporate.enterprise.slack.com/archives/C06GY1LRP19) Slack channel or come to the [native design and research office hours](https://nhsd-confluence.digital.nhs.uk/spaces/NO/pages/1555603192/Native+Design+and+Research+Office+Hours+Calendar).
