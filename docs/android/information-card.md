---
layout: layouts/docs.njk
title: Information card
section: Android
subsection: Components
theme: Components
---

Use information cards to highlight important details.

Information cards are only for giving information and cannot be selected. Use the variation that reflects how critical the details are.

![Screenshot of a pale yellow card with a dark yellow warning triangle icon, the bold title 'If you share this device' and the text 'Anyone else with a saved face or fingerprint can log in to your NHS App.'](/assets/images/android/warning-card.png)

## When to use

Use an information card when there is extra context or an important detail users need to know about.

For example:

- explaining how results on a screen have been filtered
- highlighting important information users should not skip before continuing, such as a warning before turning on a setting
- telling users that part of a screen is not available
- telling users that something important has changed, such as a cancelled appointment on an appointment details screen

## When not to use

Do not use an information card:

- to ask users to take an action
- for errors
- for long content – keep it to a title and a short sentence

## How it works

An information card has an icon, a bold title and an optional subtitle. It is not tappable.

There are 3 severities. Each one has its own colours, icon and spoken label, so the severity is not shown by colour alone.

| Component             | Colours                             | Default icon | TalkBack reads   |
| --------------------- | ----------------------------------- | ------------ | ---------------- |
| `InformationCard`     | Pale blue with a blue icon          | You choose   | "Information"    |
| `WarningCard`         | Pale yellow with a dark yellow icon | Warning      | "Important"      |
| `CriticalWarningCard` | Pale red with dark red text         | Report       | "Very important" |

## How to use

Use `InformationCard`, `WarningCard` or `CriticalWarningCard` from the NHS app design system. Icons are set using codepoints from `MaterialSymbols`.

### Information

Use `InformationCard` to help users identify and understand important content. Choose an icon that matches the message.

![Screenshot of a pale blue card with a blue location pin icon, the bold title 'Showing pharmacies near you' and the text 'Based on your registered address'](/assets/images/android/information-card.png)

```kotlin { .nhsuk-code--button }
InformationCard(
    icon = MaterialSymbols.LOCATION_ON,
    title = "Showing pharmacies near you",
    subtitle = "Based on your registered address"
)
```

Leave out the `subtitle` if the title says everything the user needs to know.

![Screenshot of a pale blue card with a blue information icon and the bold title 'You have 2 pending requests'](/assets/images/android/information-card-title-only.png)

```kotlin { .nhsuk-code--button }
InformationCard(
    icon = MaterialSymbols.INFO,
    title = "You have 2 pending requests"
)
```

### Warning

Use `WarningCard` for important information users should not skip, such as a warning before turning on a setting.

![Screenshot of a pale yellow card with a dark yellow warning triangle icon, the bold title 'If you share this device' and the text 'Anyone else with a saved face or fingerprint can log in to your NHS App.'](/assets/images/android/warning-card.png)

```kotlin { .nhsuk-code--button }
WarningCard(
    title = "If you share this device",
    subtitle = "Anyone else with a saved face or fingerprint can log in to your NHS App."
)
```

### Critical warning

Use `CriticalWarningCard` only for important information that could affect the user's care, such as a cancelled appointment.

![Screenshot of a pale red card with a dark red octagon icon containing an exclamation mark, the bold title 'Your appointment has been cancelled' and the text 'Contact your GP surgery to rebook.', all in dark red](/assets/images/android/critical-warning-card.png)

```kotlin { .nhsuk-code--button }
CriticalWarningCard(
    title = "Your appointment has been cancelled",
    subtitle = "Contact your GP surgery to rebook."
)
```

## Writing for information cards

Include the most important details in the title. Users may not read the subtitle.

Use the subtitle to explain what the user can do next. Keep it to one short sentence.

Do not start with "please" or use alarming language. The colour and the spoken label already show how serious the message is.

## Accessibility

This component supports font scaling, dark mode, high contrast and TalkBack.

TalkBack reads an information card as one item, starting with its severity, then the title and subtitle. For example, "Important. If you share this device. Anyone else with a saved face or fingerprint can log in to your NHS App." The icon is decorative and is not read out.

If you change the colours, check that the text has enough contrast against the background to meet at least [WCAG AA](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html).

## Research

If your team has tested information cards with users, please [share your research findings](/community/share-findings/).
