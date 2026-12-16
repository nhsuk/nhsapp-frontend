---
layout: layouts/docs.njk
title: Questions
description:
order: 4
section: Patterns
subsection: Patterns
theme: Screens
sectionCaption: Screens
issueID: 451
---

For the existing web based app, follow the [question page](https://service-manual.nhs.uk/design-system/patterns/question-pages) guidance from the NHS Service manual.

The rest of this guidance applies to the iOS and Android app platforms only.

![Two iOS question sheets side by side: a contact preference question with toggles and a medicine timing question with an inline picker. Neither has an option selected, and both Continue buttons are disabled.](/assets/images/ios/question-disabled.png)

## When to use this pattern

Follow this pattern whenever you need to ask users a question.

Wherever possible, avoid asking for information that the NHS already holds. For instance, do not ask people their name or date of birth within the app.

Read more about [making sure you need each question](https://service-manual.nhs.uk/content/how-to-write-good-questions-for-forms/make-sure-you-need-each-question).

## How it works

For iOS, use the [form layout](/ios/forms/).

### Start by asking 1 question per page

Asking just 1 question per page helps users understand what you’re asking them to do, and to focus on the specific question.

### Present the questions in a focused mode

Questions that form part of a flow should be presented in a focused mode, so that the user cannot accidentally navigate away. In this app, this means displaying it as a full screen, with the visual appearance of the screen being on top of the screen it is launched from.

Use a back button to let users return to the previous question, and a close button (with optional confirmation) to let them exit the flow.

### Disable the button until the question has been answered

Unlike the pattern for web, for native apps the button should appear disabled (grey) until the question has been answered and the user can progress.

For closed questions using [toggles](/ios/toggle/) or [pickers ](/ios/picker/) (iOS), or [switches](/android/switch/) and radio groups (Android), this means that the button would be disabled until at least 1 option has been selected.

For open questions using text inputs, this means that the button would be disabled until at least 1 character has been entered.

### Do not show an error message

If a user taps the disabled button, do not show an error message.

## Research

We are doing more research on this pattern to learn whether there are any circumstances in which error messages need to be shown.
