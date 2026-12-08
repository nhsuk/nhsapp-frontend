---
layout: layouts/docs.njk
title: Use default controls and platform conventions
description: 
order: 1
section: Patterns
subsection: Patterns
theme: Native apps
themeOrder: 4
sectionCaption: Native apps
---

When we design native NHS app screens for iPhone and Android, we start with the platform's own controls. We change them only as much as we need to for them to feel like the NHS.

This applies to the [iOS](/ios/) and [Android](/android/) apps. It does not apply to the web-based parts of the NHS App.

## Why we use default controls

People use the NHS app alongside lots of other apps on their phone. They already know how a toggle (iOS) / switch (Android), a back button, or a list works on their device. If our controls behave the same way, people do not have to learn anything new.

Default controls also come with a lot of things built in, including:

- support for screen readers, such as VoiceOver and TalkBack
- text that scales with the user's text size setting
- dark mode and increased contrast
- haptics, gestures and system animations, and settings to reduce them
- right-to-left layouts and translation for system text

If you build a control from scratch, your team has to rebuild and test all of these. It's easy to miss one, and it's hard to keep them working as the platform changes.

![A native iOS toggle, tinted NHS blue, next to a similar-looking toggle built from scratch. The native toggle is read out as a toggle or switch, scales with text size, works in dark mode, has haptics and gestures, and improves with each OS update. The custom toggle is read out as an image, its layout breaks at large text sizes, dark mode colours are set by hand, haptics and gestures must be rebuilt, and it falls behind OS updates.](/assets/images/native/default-vs-custom.svg)

Default controls also improve when Apple and Google update them. For instance, when iOS 26 introduced a new look for toolbars and tab bars, screens built with standard SwiftUI took it on without extra work. A custom control would have looked out of place until someone rebuilt it.

## Follow the platform guidelines

Apple and Google publish detailed guidance on how their controls should look and behave:

- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) for iOS and iPadOS
- [Material 3](https://m3.material.io/) and [Android Developers design guidance](https://developer.android.com/design/ui/mobile) for Android

Treat these as the starting point for any native design decision. NHS app guidance builds on them, so if this site does not cover something, try to follow the platform guidance.

## How the design system follows this approach

Most of the NHS app design system for iOS and Android is not built from scratch. Our components wrap the platform's controls. They add NHS colour and typography and make small, deliberate changes, but keep the control's behaviour.

![Three stacked layers. At the bottom is iOS and Android, made up of SwiftUI, Jetpack Compose and Material 3, which provide behaviour, accessibility, gestures and system settings. In the middle is the NHS App design system, which adds NHS colour, typography and small, deliberate changes. At the top is your screen, where your team adds content and the user journey.](/assets/images/native/wrapper-layers.svg)

For example:

| Component       | iOS design system                                                                                          | Android design system                                                                                                                            |
| --------------- | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Buttons         | [`.nhsPrimary`, `.nhsSecondary` and other button styles](/ios/buttons/), on a SwiftUI `Button`             | [`NHSPrimaryButton`, `NHSSecondaryButton` and `NHSTertiaryButton`](/android/buttons/), on Material 3 `Button`, `OutlinedButton` and `TextButton` |
| Toggles         | [`.toggleStyle(.nhsToggle)`](/ios/toggle/), on a SwiftUI `Toggle`                                          | `NHSSwitch` and `NHSSwitchRow`, on a Material 3 `Switch`                                                                                         |
| Radio lists     | [`.pickerStyle(.inline)`](/ios/picker/) on a SwiftUI `Picker`, inside `.formStyle(.nhsForm)`               | `NHSRadioGroup`, on a Material 3 `RadioButton`                                                                                                   |
| Checkboxes      | [`.toggleStyle(.nhsToggle)`](/ios/forms/), because iOS uses toggles to choose more than one option         | `NHSCheckboxRow` to choose options from a list, or `NHSSwitchRow` to turn a setting on or off, on a Material 3 `Checkbox` or `Switch`            |
| Forms and lists | [`.formStyle(.nhsForm)`](/ios/forms/), [`.nhsListStyle()` and `.nhsListRowStyle()`](/ios/lists/)           | `NHSListSection` and `NHSListItem`                                                                                                               |
| Top bar         | [NHS toolbar items](/ios/toolbar/), such as `CloseToolbarItem` and `DoneToolbarItem`, in a SwiftUI toolbar | `NHSSmallTopAppBar`, `NHSMediumTopAppBar` and `NHSLargeTopAppBar`, on Material 3 top app bars                                                    |
| Typography      | [NHS fonts](/ios/typography/), such as `.nhsBody` and `.nhsTitle`, that scale with Dynamic Type            | The [Material 3 type scale](/android/typography/) in Frutiger, applied by `NHSAppTheme`                                                          |

Checkboxes show why the names do not always match. iOS has no checkbox control, so we use toggles when people can choose more than one option. On Android, we use checkboxes to choose options from a list, and switches to turn a setting on or off.

The [iOS toggle](/ios/toggle/) is a good example. The NHS style rebuilds the system toggle from its configuration and only changes the tint and the label font. VoiceOver, haptics and the disabled state all still come from iOS.

## The same component looks different on each platform

An NHS toggle looks like an iOS toggle on iPhone and a Material switch on Android. This is intentional.

We aim for the NHS app to feel like the NHS on both platforms, not to look identical on both. We keep the brand the same: colour, typography, icons where we can, and the words we use. We let each platform keep its own controls, navigation and gestures.

![The same notifications screen on iOS and Android, using the same NHS blue, typography and words. On iOS there is a round, translucent Liquid Glass back button with a chevron and no text, a large title, rows grouped in a rounded card, iOS toggles and a fully rounded Save button. On Android there is a back arrow on its own in the top app bar, a large title below it, rows without a card and Material 3 switches with a tick on the thumb when on.](/assets/images/native/same-component-two-platforms.svg)

Do not copy an iOS design onto Android, or the other way round. For example, do not:

- add a back button with a chevron to an Android screen, because Android users go back with the system back gesture or the top app bar arrow
- add a floating action button to an iOS screen
- use Material Symbols on iOS, or SF Symbols on Android

## What to change and what to leave alone

It's usually fine to change:

- colour, using the NHS colours in the design system
- typography, using the NHS type styles, which still scale with the user's settings
- icons, labels and content
- spacing, within what the platform guidelines allow

Try not to change:

- the shape, size or touch target of a control
- how a control behaves, for example how a switch or picker responds to a tap
- system gestures, such as swiping back or pulling to refresh
- system screens, such as date pickers, share sheets, alerts and permission prompts
- how text scales, or the maximum size it can reach

## Before you build something custom

Work through these steps in order.

![Four steps in order: 1, use an NHS app design system component. 2, use the platform's default control. 3, adapt a default control with its own styles. 4, shown as a last resort, build a custom control. Most needs are met by steps 1 to 3. If you reach step 4, test with assistive technology and propose it to the design system team.](/assets/images/native/decision-order.svg)

1. Use a component from the design system for [iOS](/ios/components/) or [Android](/android/components/).
2. Use the platform's default control, following the Apple or Material guidance.
3. Adapt a default control using the platform's own styling options, such as a SwiftUI `ButtonStyle` or `ToggleStyle`, or Material theme colours and `Modifier`.
4. Build a custom control only if there's a clear user need that none of these meet.

If you do build a custom control, [prototype it in code](/community/prototype-to-design-system/) and test it with real users, screen readers, large text sizes and dark mode. Then [propose it to the design system team](/community/propose-components-or-patterns/) so other teams can use it too.

If you're not sure whether to use a default control, ask in the [#nhsapp-design-system](https://nhsdigitalcorporate.enterprise.slack.com/archives/C06GY1LRP19) Slack channel or come to the [native design and research office hours](https://nhsd-confluence.digital.nhs.uk/spaces/NO/pages/1555603192/Native+Design+and+Research+Office+Hours+Calendar).
