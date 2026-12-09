---
layout: layouts/docs.njk
title: Use default controls
description: When we design native NHS app screens for iPhone, we start with the controls that come with iOS. We change them only as much as we need to for them to feel like the NHS.
order: 5
section: iOS
subsection: Get started
theme: Get started
---

This applies to the native iOS app. It does not apply to the web-based parts of the NHS app. There's also [guidance on using default controls on Android](/android/use-default-controls/).

## Why we use default controls

People use the NHS app alongside lots of other apps on their iPhone. They already know how a toggle, a back button or a list works. If our controls behave the same way, people do not have to learn anything new.

Default controls also come with a lot of things built in, including:

- support for VoiceOver, Voice Control and Switch Control
- text that scales with the user's Dynamic Type setting
- dark mode and increased contrast
- accessibility settings, such as On/Off Labels on toggles and Reduce Motion
- haptics, gestures and system animations
- right-to-left layouts and translation for system text

If you build a control from scratch, your team has to rebuild and test all of these. It's easy to miss one, and it's hard to keep them working as iOS changes.

<figure class="nhsuk-image">
  <img class="nhsuk-image__img" src="/assets/images/native/default-vs-custom-ios.png" alt="Two Reminders rows with blue toggles that look almost the same. One is labelled Default control, the other Built from scratch.">
  <figcaption class="nhsuk-image__caption">They look alike, but only the default toggle comes with the built-in behaviour.</figcaption>
</figure>

| What it does         | Default control                   | Built from scratch                       |
| -------------------- | --------------------------------- | ---------------------------------------- |
| VoiceOver            | Read out as a switch              | Not read out as a switch                 |
| Text size            | Scales with Dynamic Type          | Switch stays the same size               |
| Dark mode            | Adapts on its own                 | Colours set by hand                      |
| On/Off Labels        | Shows them when the setting is on | Ignores the setting                      |
| Haptics and gestures | Built in                          | Have to be rebuilt                       |
| iOS updates          | Takes on the new look             | Stays the same until someone rebuilds it |

Default controls always match the version of iOS the person is using. Nobody has to decide whether a custom control should match the old look or the new one. For example, when iOS 26 introduced Liquid Glass, with a new look for toolbars, tab bars and buttons, screens built with standard SwiftUI took it on without extra work. People still on an older version of iOS kept the look they were used to. A custom control would have looked out of place on one version or the other until someone rebuilt it.

## Follow Apple's guidelines

Apple's [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) explain how iOS controls should look and behave. Treat them as the starting point for any native iOS design decision. NHS app guidance builds on them, so if this site does not cover something, try to follow Apple's guidance.

## How the design system follows this approach

Most of the NHS app design system for iOS is not built from scratch. Our components use SwiftUI's own controls. They add NHS colour and typography and make small, deliberate changes, but keep the control's behaviour.

<figure class="nhsuk-image">
  <img class="nhsuk-image__img" src="/assets/images/native/wrapper-layers-ios.svg" alt="Three stacked layers: iOS and SwiftUI at the bottom, the NHS app design system in the middle and your screen at the top.">
  <figcaption class="nhsuk-image__caption">Our components sit between SwiftUI and your screen.</figcaption>
</figure>

In SwiftUI, you change how a control looks by giving it a style, such as a button style or a toggle style. The control keeps working the same way.

The design system uses 4 approaches, in this order:

1. **Apply an NHS style to a SwiftUI control.** Apple lets you write your own styles for some controls, such as buttons, toggles and forms. For example, `.toggleStyle(.nhsToggle)` makes a standard SwiftUI toggle NHS blue.
2. **Change a SwiftUI control with a modifier.** Some controls, such as lists, cannot have a style of their own, but can still be changed with modifiers. For example, `.nhsListStyle()` sets the NHS font, colours and spacing on a standard list.
3. **Replace a SwiftUI control that cannot be changed enough.** These components take an NHS prefix so they do not clash with the SwiftUI name. For example, `NHSDivider()` replaces SwiftUI's divider, because its colour and thickness cannot be changed.
4. **Create a new component for something iOS does not have.** For example, the `Banner()` component.

Most components are built in the first 2 ways:

- [buttons](/ios/buttons/) use a SwiftUI button with an NHS button style
- [toggles](/ios/toggle/) use a SwiftUI toggle with the NHS toggle style
- [pickers](/ios/picker/) use a SwiftUI picker inside an NHS form
- [forms](/ios/forms/) use a SwiftUI form with the NHS form style
- [lists](/ios/lists/) use a SwiftUI list with NHS list modifiers
- [toolbar items](/ios/toolbar/), such as close and done, go in the standard SwiftUI toolbar
- [typography](/ios/typography/) uses NHS fonts that still scale with Dynamic Type

iOS has no checkbox. When people can choose more than one option, use toggles in a [form](/ios/forms/).

The [toggle](/ios/toggle/) is a good example. The NHS style tints the native toggle NHS blue and changes the label font. VoiceOver, haptics, the On/Off Labels setting and the disabled state all still come from iOS.

## The same component looks different on each platform

An NHS toggle looks like an iOS toggle on iPhone and a Material switch on Android. This is intentional.

We aim for the NHS app to feel like the NHS on both platforms, not to look identical on both. We keep the brand the same: colour, typography, icons where we can, and the words we use. We let each platform keep its own controls, navigation and gestures.

<figure class="nhsuk-image">
  <img class="nhsuk-image__img" src="/assets/images/native/same-component-two-platforms.png" alt="The same Notifications settings screen on iPhone and on Android.">
  <figcaption class="nhsuk-image__caption">Same NHS colour, type and words, with each platform's own controls.</figcaption>
</figure>

Do not copy an iOS design onto Android, or the other way round. For example, on iOS do not:

- add a floating action button
- use Material Symbols instead of SF Symbols
- add a back arrow instead of the standard back button

## What to change and what to leave alone

It's usually fine to change:

- colour, using the NHS colours in the design system
- typography, using the NHS type styles, which still scale with Dynamic Type
- icons, labels and content
- spacing, within what Apple's guidelines allow

Try not to change:

- the shape, size or touch target of a control
- how a control behaves, for example how a toggle or picker responds to a tap
- system gestures, such as swiping back or pulling to refresh
- system screens, such as date pickers, share sheets, alerts and permission prompts
- how text scales, or the maximum size it can reach

## Before you build something custom

Work through these steps in order.

<figure class="nhsuk-image">
  <img class="nhsuk-image__img" src="/assets/images/native/decision-order.svg" alt="Four numbered steps. The fourth, build a custom control, is in a dashed box.">
  <figcaption class="nhsuk-image__caption">Most needs are met by steps 1 to 3. If you reach step 4, test it with assistive technology and propose it to the design system team.</figcaption>
</figure>

1. Use a component from the [iOS design system](/ios/components/).
2. Use a standard SwiftUI control, following Apple's guidance.
3. Adapt a standard control with its own style, such as a button style or toggle style, or with a modifier.
4. Build a custom control only if there's a clear user need that none of these meet.

If you do build a custom control, [prototype it in code](/community/prototype-to-design-system/) and test it with real users, VoiceOver, large text sizes and dark mode. Then [propose it to the design system team](/community/propose-components-or-patterns/) so other teams can use it too.

When a proposed component is added to the design system, we use the same order as the design system: an NHS style if the SwiftUI control has one, then a modifier, then a replacement with an NHS prefix, and only then a new component.

If you're not sure whether to use a default control, ask in the [#nhsapp-design-system](https://nhsdigitalcorporate.enterprise.slack.com/archives/C06GY1LRP19) Slack channel or come to the [native design and research office hours](https://nhsd-confluence.digital.nhs.uk/spaces/NO/pages/1555603192/Native+Design+and+Research+Office+Hours+Calendar).
