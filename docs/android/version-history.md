---
layout: layouts/docs.njk
title: Version history
order: 5
section: Android
subsection: Get started
theme: Get started
---

A list of changes in each release of the Android design system.

## 0.1.0 - 1 December 2026

### New features

#### Components

- Switch — the Material 3 switch in NHS blue, with an icon in the thumb and a vibration when it is turned on or off, plus a row with a label
- Radios — radio buttons in NHS blue, grouped so TalkBack announces them together, plus a row with a label
- Link text — links within text are underlined and the same colour as the text, and links on their own are blue with an icon. Both open in an in-app browser tab
- App bar button — a button for the top app bar, with default, subtle and primary emphasis. Icon-only buttons must have a content description
- Avatar ring, avatar stack and avatar ring progress — consolidated so they all work out initials in the same way

#### Tokens

- Motion — springs and timings for animations, based on Material 3 Expressive
- Shapes — corner shapes for components

### Changes

- [Tertiary button](/android/buttons/) — added an option to line the button up with the content around it
- List item — added a slot at the end of the row for a value, count or status
- [Buttons](/android/buttons/) — now at least 56dp tall, with the same press animation and vibration across all buttons
- The `nhsBackground` colour now comes from the Material `background` colour role. It looks the same in every colour scheme
- External link list item — by default, it no longer shows the icon or the link address, and the text is now blue. Pass `showIcon = true` and `showUrl = true` to show the icon and address again

### Fixes

- Primary button, warning button and primary app bar button — text contrast is now high enough in dark mode and high contrast dark mode
- Switch — the thumb can now be seen in high contrast dark mode
- Radios — the outline of an unselected radio now has enough contrast
- [Reverse button](/android/buttons/) — now at least 56dp tall, like the other filled buttons
- Link text — links now show a yellow highlight when they have keyboard focus
- Avatar stack — TalkBack now reads only the description of the whole stack, not the "+N" count on its own
- Avatar stack — the overlap now works correctly in right-to-left languages

## 0.0.1 - 7 September 2026

First release of the Android design system.
