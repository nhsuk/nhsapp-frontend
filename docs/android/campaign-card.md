---
layout: layouts/docs.njk
title: Campaign card
section: Android
subsection: Components
theme: Components
discussionID: 721
---

The campaign card is a tappable card that helps users learn about a public health campaign.

![Screenshot of a campaign card with a photo of a girl hugging an older woman holding flowers, above a dark blue panel with the heading 'Organ donors save lives' and the text 'Take 2 minutes to confirm your organ donation decision'](/assets/images/android/campaign-card.png)

## When to use

Use a campaign card to promote prioritised public health campaigns that:

- are relevant to most NHS app users
- meet the [standards for NHS app integration](https://digital.nhs.uk/services/nhs-app/how-to-integrate-with-the-nhs-app/standards-for-nhs-app-integration) if they take users to an external campaign website

Use one campaign card per screen at most.

## When not to use

Do not use a campaign card:

- to prompt the user to complete a task, such as giving feedback – use a banner instead
- for information that does not have an onward journey

## How it works

A campaign card has:

- a photograph
- a title in bold
- a description, not in bold

The whole card is one tap target. Tapping it plays the standard Android click sound and shows the Material ripple. The text sits on a dark blue panel and never overlaps the photograph.

The layout adapts to the space the card has, not the size of the screen:

- when the card is narrower than 480dp, such as on a phone, the photograph sits above the text and is cropped to a 3:2 ratio
- when the card is 480dp or wider, such as on a tablet or in a wide pane, the photograph sits to the left of the text
- text scales with the user's font size and is never truncated: the panel grows to fit

## How to use

Use `CampaignCard` from the NHS app design system.

The card calls `onClick` when tapped. Use it to navigate to another screen, open a link, show a sheet or trigger any other action.

Add the photograph to your app as a drawable resource and pass its ID as `imageRes`. The design system does not include campaign photographs.

```kotlin { .nhsuk-code--button }
CampaignCard(
    title = "Organ donors save lives",
    description = "Take 2 minutes to confirm your organ donation decision",
    imageRes = R.drawable.campaign_organ_donation,
    onClick = { /* open the campaign journey */ }
)
```

The panel is dark blue by default. If you change it with `backgroundColor`, use a colour from the NHS app theme that has enough contrast with white text.

## Writing for this component

The title should have a persuasive tone. The wording of existing headings or slogans for the campaign can be a helpful reference point. Aim for a maximum of 23 characters including spaces, so the heading fits on one line at standard text sizes. Do not add a full stop.

The description should have an informative tone. It should help users understand what they can do if they follow the link. Aim for a maximum of 75 characters including spaces, so it fits on two lines at standard text sizes. Keep it to a single sentence and do not add a full stop.

These character counts are targets, not hard limits. Text is never cut off: at larger text sizes, or with longer text, the card grows. Always check the card at the largest font sizes.

Follow the [NHS content guide](https://service-manual.nhs.uk/content) for style, voice and tone.

## Accessibility

This component supports font scaling, dark mode, high contrast and TalkBack.

TalkBack reads the card as a single item, combining the title and description.

The photograph is treated as decorative, so it is not read out. Check the [service manual guidance on alt text](https://service-manual.nhs.uk/accessibility/content) to make sure this is right for your image.

The white text on the dark blue panel meets [WCAG AA](https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum.html) contrast. Do not include text within the image.

## Research

In usability testing of this pattern, participants noticed and engaged with the campaign card. They responded positively to the tone of the text, the use of photography, and the idea of campaigns being shown on the home screen.
