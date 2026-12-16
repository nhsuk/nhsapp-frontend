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

<figure class="nhsuk-image">
  <img class="nhsuk-image__img" src="/assets/images/native/default-vs-custom-android.png" alt="Two Reminders rows with blue switches that look almost the same. One is labelled Default control, the other Built from scratch.">
  <figcaption class="nhsuk-image__caption">They look alike, but only the default switch comes with the built-in behaviour.</figcaption>
</figure>

| What it does              | Default control                 | Built from scratch                       |
| ------------------------- | ------------------------------- | ---------------------------------------- |
| TalkBack                  | Read out as a switch            | Not read out as a switch                 |
| Font size                 | Scales with the user's settings | Switch stays the same size               |
| Dark theme                | Adapts on its own               | Colours set by hand                      |
| Touch target and feedback | Built in                        | Have to be rebuilt                       |
| Material 3 updates        | Takes on the new look           | Stays the same until someone rebuilds it |

Default controls keep up with Android and Material 3, so nobody has to decide whether a custom control should match the old look or the new one. Parts that come from Android itself, such as the back gesture, system dialogs and permission prompts, always match the version of Android the person is using. Material 3 components come with the app, so they update when we update the Material 3 library. For example, when Google introduced Material 3 Expressive, with new shapes, sizes and motion, screens built with standard Material 3 components could take it on without being redesigned. A custom control would have looked out of place until someone rebuilt it.

## Follow Google's guidelines

[Material 3](https://m3.material.io/) and [Android Developers design guidance](https://developer.android.com/design/ui/mobile) explain how Android controls should look and behave. Treat them as the starting point for any native Android design decision. NHS app guidance builds on them, so if this site does not cover something, try to follow Google's guidance.

## How the design system follows this approach

Most of the NHS app design system for Android is not built from scratch. Our components use Material 3's own controls. They add NHS colour and typography and make small, deliberate changes, but keep the control's behaviour.

<figure class="nhsuk-image">
  <img class="nhsuk-image__img" src="/assets/images/native/wrapper-layers-android.svg" alt="Three stacked layers: Android with Jetpack Compose and Material 3 at the bottom, the NHS app design system in the middle and your screen at the top.">
  <figcaption class="nhsuk-image__caption">Our components sit between Material 3 and your screen.</figcaption>
</figure>

In Jetpack Compose, you change how controls look mainly through the Material theme, which sets colours, typography and shapes for the whole app. The controls keep working the same way.

The design system uses 3 approaches:

1. **Set NHS colours, typography and shapes in the theme.** The NHS app theme applies these to every standard Material 3 component on the screen.
2. **Wrap a Material 3 component with NHS defaults.** For example, the [NHS switch](/android/switch/) is a Material 3 switch with NHS colours, and the NHS switch row adds a label and makes the whole row tappable.
3. **Create a new component for something Material 3 does not have.** For example, the banner card and the information card.

Most components are built in the first 2 ways:

- [buttons](/android/buttons/) use Material 3 buttons with NHS colours and sizes
- [switches and switch rows](/android/switch/) use the Material 3 switch
- [radio groups](/android/radios/) use Material 3 radio buttons
- checkbox rows use the Material 3 checkbox
- small, medium and large top app bars use the Material 3 top app bars
- [typography](/android/typography/) uses the Material 3 type scale in the NHS font, set by the theme
- [colour](/android/colour/) uses NHS colours, set by the theme

For example, the NHS switch only sets NHS colours on the Material 3 switch and adds a tick to the thumb. TalkBack, the touch target, the animation and the disabled state all still come from Material 3.

Use checkbox rows when people can choose more than one option from a list, and a switch to turn a single setting on or off.

## The same component looks different on each platform

An NHS switch looks like a Material switch on Android and an iOS toggle on iPhone. This is intentional.

We aim for the NHS app to feel like the NHS on both platforms, not to look identical on both. We keep the brand the same: colour, typography, icons where we can, and the words we use. We let each platform keep its own controls, navigation and gestures.

<figure class="nhsuk-image">
  <img class="nhsuk-image__img" src="/assets/images/native/same-component-two-platforms.png" alt="The same Notifications settings screen on iPhone and on Android.">
  <figcaption class="nhsuk-image__caption">Same NHS colour, type and words, with each platform's own controls.</figcaption>
</figure>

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

<figure class="nhsuk-image">
  <img class="nhsuk-image__img" src="/assets/images/native/decision-order.svg" alt="Four numbered steps. The fourth, build a custom control, is in a dashed box.">
  <figcaption class="nhsuk-image__caption">Most needs are met by steps 1 to 3. If you reach step 4, test it with assistive technology and propose it to the design system team.</figcaption>
</figure>

1. Use a component from the [Android design system](/android/components/).
2. Use a standard Material 3 component, following Google's guidance.
3. Adapt a standard component with the theme or the component's own colour and size options.
4. Build a custom control only if there's a clear user need that none of these meet.

If you do build a custom control, [prototype it in code](/community/prototype-to-design-system/) and test it with real users, TalkBack, large font sizes and dark theme. Then [propose it to the design system team](/community/propose-components-or-patterns/) so other teams can use it too.

If you're not sure whether to use a default control, ask in the [#nhsapp-design-system](https://nhsdigitalcorporate.enterprise.slack.com/archives/C06GY1LRP19) Slack channel or come to the [native design and research office hours](https://nhsd-confluence.digital.nhs.uk/spaces/NO/pages/1555603192/Native+Design+and+Research+Office+Hours+Calendar).
