---
layout: layouts/docs.njk
title: Alert dialog
section: Android
subsection: Components
theme: Components
---

Use alert dialogs to interrupt users with important information and check how they want to proceed.

Dialogs are a standard Android component. This guidance is based on the <a href="https://m3.material.io/components/dialogs/guidelines#97ac3858-3932-4084-ae8e-73e42b7cb752">basic dialog</a> (specifically the <a href="https://developer.android.com/develop/ui/views/components/dialogs#AlertDialog">AlertDialog</a>). 

![Screenshot of 6 buttons: a green 'Primary' button, a white 'Secondary' button with a blue border, a red 'Warning' button, and a 'Tertiary' button with blue text only, followed by a white 'Reverse' button and a 'Outlined reverse' button with a white border on a blue background](/assets/images/android/alert-dialog.png)

## When to use

Use alert dialogs when there is critical information users need to know before continuing. This includes:

- when they are approaching the inactivity time-out limit for the app, to check if they want to stay logged in
- when they may need more context about an action they have chosen – for example, that their choices will not be saved if they close a journey

## When not to use

Do not use dialogs for common actions. Use them sparingly. Users are less likely to pay attention to dialogs if they show often. 

Dialogs are intentionally disruptive. Using them too frequently can make journeys harder and longer to complete.

## How to use

Alert dialogs consist of:

- a headline (optional)
- a content area for body text
- up to two actions 

Headlines should be direct and concise. They should explain what users need to know or decide in no more than two lines. They are often best phrased as a question.

Titles are optional. Using a line of text in the content area may be enough. In the content area, use a full sentence with a full stop at the end.

Affirmative actions, which confirm the user wants to go ahead, should always be placed on the right-hand side. Cancelling actions, which dismiss the alert and stay on the current screen, should be placed on the left-hand side.

## Writing confirmation dialogs

You can use confirmation dialogs to make sure users understand the consequences of taking a toolbar action before they continue.

If the user is leaving a transactional journey part way through, the confirmation dialog text could be:

- "Your request will not be saved."
- "Your appointment will not be booked."
- "Your choices will not be saved."

If the user has selected to remove a message, the confirmation dialog text could be "You can restore this message at any time from your removed messages."

The affirmative confirmation dialog button which should always match with action they originally selected. For example, "Close" or "Remove".

## Research

We tested variations of confirmation dialog content in user research.  
