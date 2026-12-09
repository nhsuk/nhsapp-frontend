---
layout: layouts/docs.njk
title: Banner and information cards
section: Android
subsection: Components
theme: Components
---

Banners and information cards both show a message in a coloured card. A banner is tappable and asks the user to do something. An information card gives the user context and has no action.

![Screenshot of a pale green banner with the text 'Tell us what you think about the NHS App', a bold green link 'Give feedback' and a green speech bubble icon](/assets/images/android/banner-solid.png)

## Banners

### When to use

Use a banner to promote a single important action that the user can choose to take, but does not have to take to continue.

For example:

- asking users to prove who they are so they can access more features
- inviting users to give feedback

Use banners sparingly. The more banners on a screen, the less attention each one gets.

Do not place banners next to each other. If you need more than one on a screen, separate them with other content and put the most important one first. For example, the home screen shows an identity banner at the top and a feedback banner at the bottom.

### When not to use

Do not use a banner:

- for information that does not have an action – use an [information card](#information-cards) instead
- to show errors, warnings or the result of something the user just did
- for actions the user must take before they can continue – use the relevant journey or screen instead

### How it works

A banner has a short line of text explaining why the user should act, followed by a bold label describing the action. It also shows a decorative icon at the end.

The whole banner is tappable, not just the action label. This gives users a large tap target. Tapping it plays the standard Android click sound and shows the Material ripple.

The look is set with parameters, so the same component makes both banner styles:

- **solid** – a coloured background with no border, which is the default
- **outlined** – a white background with a coloured border

The text sets the height of the banner. The icon stays a fixed size and is vertically centred. When the user's font size is 150% or larger, the icon is hidden so the text has the full width of the card.

### How to use

Use `BannerCard` from the NHS App design system.

The banner calls `onClick` when tapped. Use it to navigate to another screen, open a link, show a sheet or trigger any other action.

#### Solid banners

Use the solid style for less important prompts, such as inviting users to give feedback. The default colours are pale green with a dark green action label.

![Screenshot of a pale green banner with the text 'Tell us what you think about the NHS App', a bold green link 'Give feedback' and a green speech bubble icon](/assets/images/android/banner-solid.png)

```kotlin { .nhsuk-code--button }
BannerCard(
    title = "Tell us what you think about the NHS App",
    actionText = "Give feedback",
    onClick = { /* open the feedback form */ }
)
```

#### Outlined banners

Use the outlined style to give a prompt more emphasis. For example, proving your identity, which unlocks more features.

If you are not sure which style to use, start with solid. Save outlined for the most important prompt on a screen.

![Screenshot of a white banner with a purple border, the text 'Prove your identity to access all NHS App features', a bold purple link 'Prove who you are' and a pale purple shield icon with a person on it](/assets/images/android/banner-outlined.png)

Set a white background, a border colour, and matching action text and icon colours:

```kotlin { .nhsuk-code--button }
BannerCard(
    title = "Prove your identity to access all NHS App features",
    actionText = "Prove who you are",
    onClick = { /* start proving your identity */ },
    backgroundColor = MaterialTheme.nhsWhite,
    borderColor = MaterialTheme.nhsPurple,
    actionTextColor = MaterialTheme.nhsPurple,
    icon = Icons.Filled.AdminPanelSettings,
    iconTint = MaterialTheme.nhsPurple.copy(alpha = 0.3f)
)
```

Use colours from the NHS App theme, such as `MaterialTheme.nhsPurple`, so the banner adapts to dark mode and high contrast.

### Writing for banners

Keep the title to a single short sentence explaining the benefit of acting. Say what the user gets, not what the system needs.

Make the action text describe what happens next, starting with a verb. For example, "Give feedback" or "Prove who you are".

Do not use "learn more" or other vague labels. Users should know what will happen before they tap.

Follow the [NHS content guide](https://service-manual.nhs.uk/content) for style, voice and tone.

## Information cards

### When to use

Use an information card to give users context about what they are looking at, or to tell them about something they should know.

For example:

- explaining how results on a screen have been filtered
- telling users that a service is not available
- telling users that something important has changed, such as a cancelled appointment

### When not to use

Do not use an information card:

- to ask users to take an action – use a [banner](#banners) instead
- for errors in a form – show these next to the field the user needs to fix
- for long content – keep it to a title and a short sentence

### How it works

An information card has an icon, a bold title and an optional subtitle. It is not tappable.

There are 3 severities. Each one has its own colours, icon and spoken label, so the severity is not shown by colour alone.

| Component             | Colours                             | Default icon | TalkBack reads     |
| --------------------- | ----------------------------------- | ------------ | ------------------ |
| `InformationCard`     | Pale blue with a blue icon          | You choose   | "Information"      |
| `WarningCard`         | Pale yellow with a dark yellow icon | Warning      | "Warning"          |
| `CriticalWarningCard` | Pale red with dark red text         | Report       | "Critical warning" |

### How to use

Use `InformationCard`, `WarningCard` or `CriticalWarningCard` from the NHS App design system. Icons are set using codepoints from `MaterialSymbols`.

#### Information

Use `InformationCard` for neutral, helpful context. You must choose an icon that matches the message.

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

#### Warning

Use `WarningCard` for something users should be aware of that is not critical, such as a service being unavailable.

![Screenshot of a pale yellow card with a dark yellow warning triangle icon, the bold title 'This service is currently unavailable' and the text 'Try again later.'](/assets/images/android/warning-card.png)

```kotlin { .nhsuk-code--button }
WarningCard(
    title = "This service is currently unavailable",
    subtitle = "Try again later."
)
```

#### Critical warning

Use `CriticalWarningCard` only for important information that could affect the user's care, such as a cancelled appointment.

![Screenshot of a pale red card with a dark red octagon icon containing an exclamation mark, the bold title 'Your appointment has been cancelled' and the text 'Contact your GP surgery to rebook.', all in dark red](/assets/images/android/critical-warning-card.png)

```kotlin { .nhsuk-code--button }
CriticalWarningCard(
    title = "Your appointment has been cancelled",
    subtitle = "Contact your GP surgery to rebook."
)
```

### Writing for information cards

Make the title say the most important thing. Users may not read the subtitle.

Use the subtitle to explain why, or what the user can do next. Keep it to one short sentence.

Do not start with "please" or use alarming language. The colour and the spoken label already show how serious the message is.

## Accessibility

These components support font scaling, dark mode, high contrast and TalkBack.

TalkBack reads a banner as a single button, combining the title and the action text. The icon is decorative and is not read out.

TalkBack reads an information card as one item, starting with its severity, then the title and subtitle. For example, "Warning. This service is currently unavailable. Try again later." The icon is decorative and is not read out.

If you change the colours, check that the text has enough contrast against the background to meet at least [WCAG AA](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html).
