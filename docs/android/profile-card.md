---
layout: layouts/docs.njk
title: Profile card
section: Android
subsection: Components
theme: Components
---

The profile card is a tappable card showing whose profile the user is currently viewing.

![Screenshot of a pale blue card with a blue person icon in a white circle, the bold name 'Kevin Francis' and the text 'NHS number: 485 777 3456'](/assets/images/android/profile-card.png)

## When to use

Use a profile card to show the user whose profile they are in.

On the home screen, add the profile card to show either the user's own profile or the profile they have switched to.

On every other screen, show the compact "Acting for" card whenever the user has switched to someone else's profile. This means it is always clear whose information they are looking at, not only on the home screen.

Do not show a card for the user's own profile on screens other than the home screen.

## How it works

There are 2 versions of the card:

- [your own profile](#your-own-profile)
- [acting for someone else](#acting-for-someone-else)

Each card has an icon, the name and a line of supporting text. The whole card is one tap target. Tapping it plays the standard Android click sound and shows the Material ripple.

What happens when the user taps the card depends on the version:

- on the user's own profile, the card calls `onOpenProfile`
- when acting for someone else, the card asks the user to confirm before calling `onSwitchBack`

## How to use

Use `NHSProfileCard` from the NHS app design system. Set `isProxy` to choose the version.

### Your own profile

A pale blue card showing the user's name and NHS number:

![Screenshot of a pale blue card with a blue person icon in a white circle, the bold name 'Kevin Francis' and the text 'NHS number: 485 777 3456'](/assets/images/android/profile-card.png)

```kotlin { .nhsuk-code--button }
NHSProfileCard(
    name = "Kevin Francis",
    nhsNumber = "485 777 3456",
    isProxy = false,
    onOpenProfile = { /* open the user's profile */ },
    onSwitchBack = { }
)
```

Format the NHS number in 3 groups of digits, as this is easier to read out and check.

Users can press and hold the card to copy their NHS number. A menu appears with a "Copy NHS number" option. When they choose it, the number is copied to the clipboard and a message confirms it.

![Screenshot of the pale blue profile card for Kevin Francis with a menu below the NHS number containing a copy icon and the option 'Copy NHS number'](/assets/images/android/profile-card-copy.png)

### Acting for someone else

Set `isProxy = true` when the user has switched to another person's profile. This shows a warm yellow card with "Acting for" above the person's name, and the text "Switch back to your profile". Their NHS number is not shown and cannot be copied.

![Screenshot of a yellow card with a people icon in a white circle, the text 'Acting for' above the bold name 'Sharon Francis-Williams', and the text 'Switch back to your profile'](/assets/images/android/profile-card-acting-for.png)

```kotlin { .nhsuk-code--button }
NHSProfileCard(
    name = "Sharon Francis-Williams",
    nhsNumber = "943 476 5919",
    isProxy = true,
    onOpenProfile = { },
    onSwitchBack = { /* switch back to the user's own profile */ }
)
```

When the user taps the card, a dialog asks "Leave Sharon's profile?" with the options "Switch back" and "Stay". The card only calls `onSwitchBack` if the user chooses "Switch back". You do not need to add your own confirmation.

The colour change is the main signal that the user has switched profile, so the 2 versions always look different from each other.

The warm yellow card keeps the same colours in both light and dark mode, so it stays visually distinct.

### The compact card

Set `compact = true` for the acting for card on screens other than the home screen. It has a smaller icon, smaller text and less padding, so it takes up less room above the screen's own content. "Acting for" and the name are shown together on one line.

![Screenshot of a compact yellow card with a people icon in a white circle, the bold text 'Acting for Sharon Francis-Williams' on one line, and the text 'Switch back to your profile'](/assets/images/android/profile-card-compact.png)

```kotlin { .nhsuk-code--button }
NHSProfileCard(
    name = "Sharon Francis-Williams",
    nhsNumber = "943 476 5919",
    isProxy = true,
    compact = true,
    onOpenProfile = { },
    onSwitchBack = { /* switch back to the user's own profile */ }
)
```

Place it below the screen's heading, above the screen's content, so it is seen before the information it applies to.

Only use the compact size with the acting for card. Do not use it for the user's own profile.

## Accessibility

This component supports font scaling, dark mode, high contrast and TalkBack.

TalkBack reads the card as a single button:

- on the user's own profile, it reads "Profile", the name and the NHS number, with the NHS number read out digit by digit, and the action "Open profile"
- when acting for someone else, it reads "Acting for" and the name, and the action "Switch back to your profile"

On the user's own profile, TalkBack users can copy the NHS number from the card's actions menu, without needing to touch and hold.

The icon is decorative and is not read out.

Do not rely on colour alone to show that the user has switched profile. The acting for card includes "Acting for" with the name, and the supporting text reads "Switch back to your profile", so the change is not only visual.

Both colour pairings meet [WCAG AA](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html) contrast.

## Research

If your team has tested the profile card with users, please [share your research findings](/community/share-findings/).
