---
layout: layouts/docs.njk
title: Banner
section: Android
subsection: Components
theme: Components
discussionID: 720
---

The banner is a highly visible, tappable card that draws attention to an important action, such as proving your identity or giving feedback.

![Screenshot of a pale green banner with the text 'Tell us what you think about the NHS app', a bold green link 'Give feedback' and a green speech bubble icon](/assets/images/android/banner-solid.png)

## When to use

Use a banner to promote a single important action that the user can choose to take, but does not have to take to continue.

For example:

- asking users to prove who they are so they can access more features
- inviting users to give feedback

Use banners sparingly. The more banners on a screen, the less attention each one gets.

Do not place banners next to each other. If you need more than one on a screen, separate them with other content and put the most important one first. For example, the home screen shows an identity banner at the top and a feedback banner at the bottom.

## When not to use

Do not use a banner:

- for information that does not have an action
- to show errors, warnings or the result of something the user just did
- for actions the user must take before they can continue – use the relevant journey or screen instead

## How it works

A banner has a short line of text explaining why the user should act, followed by a bold label describing the action. It also shows a decorative icon at the end.

The whole banner is tappable, not just the action label. This gives users a large tap target. Tapping it plays the standard Android click sound and shows the Material ripple.

The look is set with parameters, so the same component makes both banner styles:

- **solid** – a coloured background with no border, which is the default
- **outlined** – a white background with a coloured border

The text sets the height of the banner. The icon stays a fixed size and is vertically centred. When the user's font size is 150% or larger, the icon is hidden so the text has the full width of the card.

## How to use

Use `BannerCard` from the NHS app design system.

The banner calls `onClick` when tapped. Use it to navigate to another screen, open a link, show a sheet or trigger any other action.

### Solid banners

Use the solid style for less important prompts, such as inviting users to give feedback. The default colours are pale green with a dark green action label.

![Screenshot of a pale green banner with the text 'Tell us what you think about the NHS app', a bold green link 'Give feedback' and a green speech bubble icon](/assets/images/android/banner-solid.png)

```kotlin { .nhsuk-code--button }
BannerCard(
    title = "Tell us what you think about the NHS app",
    actionText = "Give feedback",
    onClick = { /* open the feedback form */ }
)
```

### Outlined banners

Use the outlined style to give a prompt more emphasis. For example, proving your identity, which unlocks more features.

If you are not sure which style to use, start with solid. Save outlined for the most important prompt on a screen.

![Screenshot of a white banner with a purple border, the text 'Prove your identity to access all NHS app features', a bold purple link 'Prove who you are' and a pale purple shield icon with a person on it](/assets/images/android/banner-outlined.png)

Set a white background, a border colour, and matching action text and icon colours:

```kotlin { .nhsuk-code--button }
BannerCard(
    title = "Prove your identity to access all NHS app features",
    actionText = "Prove who you are",
    onClick = { /* start proving your identity */ },
    backgroundColor = MaterialTheme.nhsWhite,
    borderColor = MaterialTheme.nhsPurple,
    actionTextColor = MaterialTheme.nhsPurple,
    icon = Icons.Filled.AdminPanelSettings,
    iconTint = MaterialTheme.nhsPurple.copy(alpha = 0.3f)
)
```

Use colours from the NHS app theme, such as `MaterialTheme.nhsPurple`, so the banner adapts to dark mode and high contrast.

## Writing for banners

Keep the title to a single short sentence explaining the benefit of acting. Say what the user gets, not what the system needs.

Make the action text describe what happens next, starting with a verb. For example, "Give feedback" or "Prove who you are".

Do not use "learn more" or other vague labels. Users should know what will happen before they tap.

Follow the [NHS content guide](https://service-manual.nhs.uk/content) for style, voice and tone.

## Accessibility

This component supports font scaling, dark mode, high contrast and TalkBack.

TalkBack reads a banner as a single button, combining the title and the action text. The icon is decorative and is not read out.

If you change the colours, check that the text has enough contrast against the background to meet at least [WCAG AA](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html).
