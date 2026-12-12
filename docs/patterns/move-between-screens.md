---
layout: layouts/docs.njk
title: Move between screens in the native NHS App
description: How to use hierarchical navigation, full-screen presentations and sheets so users can find information and complete tasks in the native NHS App.
order: 6
section: Patterns
subsection: Patterns
theme: Help users to
themeOrder: 3
sectionCaption: Help users to
---

<strong class="nhsapp-tag nhsapp-tag--blue nhsuk-u-margin-bottom-1">
  Work in progress
</strong>

<div class="nhsuk-inset-text">
  <span class="nhsuk-u-visually-hidden">Information: </span>
  <p>This guidance is part of our work to prepare for <a href="https://design-history.nhsapp.service.nhs.uk/native/2026/10/native-nutshell/">building a more native version of the NHS App</a>.</p>
</div>

Users need to be able to move between screens, find information and complete tasks easily in the NHS App.

Using consistent navigation patterns helps users understand where they are, what they are doing and how to return to where they started.

This guidance applies to native screens in the NHS App on iOS and Android.

Use this guidance alongside:

- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) and [Material Design](https://m3.material.io/) guidance for each platform
- [the structure of the NHS App](/patterns/the-structure-of-the-nhsapp/)
- [move between areas of the NHS App](/patterns/navigate-the-nhs-app/)
- [access web journeys in the native NHS App](/patterns/access-web-journeys/)

## Choosing a navigation pattern

There are 3 main ways to present screens in the native NHS App.

| Pattern                                                | Use it to                                                   | iOS                         | Android                                          |
| ------------------------------------------------------ | ----------------------------------------------------------- | --------------------------- | ------------------------------------------------ |
| [Hierarchical navigation](#hierarchical-navigation)    | move through the structure of the app and into more detail  | Push navigation             | Navigating to a destination                      |
| [Full-screen presentation](#full-screen-presentations) | focus on a distinct task or piece of content                | Full-screen cover           | Full-screen dialog or a separate navigation flow |
| [Sheet](#sheets)                                       | show related information or actions over the current screen | Sheet (half or full height) | Modal bottom sheet                               |

Choose which to use based on what the user is trying to do and how the screen relates to their current journey.

The appearance and behaviour of these patterns may differ between iOS and Android. Follow the conventions of each platform while providing a consistent experience for users.

## Hierarchical navigation

Hierarchical navigation allows users to move between areas of the app and navigate deeper into its structure.

On iOS, this is known as push navigation.

### When to use

Use hierarchical navigation when users are:

- moving from a [hub](/patterns/hub-page/) to a [sub-hub](/patterns/sub-hub-page/)
- accessing health information or services
- selecting an item from a list to view its details
- moving between steps within a journey

For example, when a user selects Prescriptions from the home screen, or selects a message from their list of messages.

### When not to use

Consider using a full-screen presentation when a user is starting a distinct task that benefits from being separate from the main navigation of the app.

Use a sheet when a user needs to access related information or make a choice without navigating away from their current screen.

### How to use

Help users understand where they are by giving each screen a clear title.

Allow users to return to the previous screen using the navigation controls and behaviours of their device.

When users return to a screen, keep their previous position and any relevant filters or selections.

### iOS

Use push navigation to present the next screen.

Use the native [back button](/ios/toolbar/#back-button) in the toolbar and support the system gesture for going back.

### Android

Navigate to the next destination using the native navigation structure.

Use the Up navigation control in the top app bar where appropriate.

Support the Android system Back button and gesture, including predictive Back on supported devices.

## Full-screen presentations

A full-screen presentation allows users to focus on a distinct task or piece of content, separate from the main navigation of the NHS App.

### When to use

Use a full-screen presentation when users are completing a task that benefits from having a dedicated journey.

For example:

- requesting a repeat prescription
- booking a GP appointment
- completing a questionnaire
- submitting information to a healthcare provider

Full-screen presentations can also be used to view content that benefits from a dedicated viewing experience, such as a hospital letter or other document.

### When not to use

Do not use a full-screen presentation simply because there is a lot of information on a screen.

Use hierarchical navigation when users are exploring the main structure of the app or viewing existing healthcare records.

Consider using a sheet for a task that relates directly to the user's current screen. Read more about [choosing between a full-height sheet and a full-screen presentation](#full-height-sheets).

### How to use

Present the journey when the user chooses to start the task.

Allow users to leave the journey and return to the screen they started from.

A journey can contain multiple screens. Use hierarchical navigation to allow users to move between steps within the journey.

If the journey asks users questions, follow the [questions pattern](/patterns/questions/).

Going back and closing a journey have different purposes:

- going back returns the user to the previous step
- closing exits the whole journey

Keep information users have entered when they move back and forward between steps.

### iOS

Use a full-screen cover to present the journey.

Use the [close button](/ios/toolbar/#close-button) in the toolbar to allow users to leave the journey.

Use push navigation to move between screens within the full-screen cover.

Where users can go back to a previous step, show the back button alongside the close button.

### Android

Use a full-screen dialog for a single screen, such as viewing a document.

For a journey with more than 1 step, use a separate navigation flow within the native navigation structure.

Provide a control in the top app bar to allow users to leave the journey.

Support the system Back button and gesture to allow users to return to previous steps.

When the user goes back from the first screen of a journey, allow them to leave the journey and return to the screen they started from.

Do not replicate iOS presentation animations or navigation controls where these differ from Android conventions.

### Leaving a journey

If leaving a journey means users will lose information they have entered, ask them to confirm before leaving.

Explain what will happen if they leave and give them the opportunity to continue with their task. Follow the guidance on [writing confirmation dialogs](/ios/toolbar/#writing-confirmation-dialogs).

For example, when leaving a repeat prescription request, tell users that their selections will not be saved and their request will not be sent to their GP surgery.

Apply this behaviour consistently, regardless of how the user attempts to leave the journey.

Do not ask users to confirm leaving if there is no progress to lose or other meaningful consequence.

### Completing a journey

Make it clear when users have completed a task.

Show a confirmation screen where appropriate.

Provide a way for users to finish the journey and return to a relevant screen in the app.

On iOS, use the [done button](/ios/toolbar/#done-button) in the toolbar where appropriate.

On Android, use an action that follows Android conventions to finish the journey.

Make sure any information affected by the completed task is updated.

For example, after booking an appointment, users should be able to see their new appointment in their list of upcoming appointments.

## Sheets

A sheet presents information or actions over the user's current screen.

Sheets help users access more information or complete related tasks without losing their place in the app.

### When to use

Use a sheet when users need to:

- access information that supports their current task
- filter or sort a list
- make a choice related to their current screen
- view a summary of information
- perform a contextual action

For example, when a user wants to read booking tips from their GP surgery, filter their messages or confirm whether they need a paper copy of a hospital letter.

### When not to use

Do not use a sheet as an alternative to navigating through the main structure of the app.

Use hierarchical navigation when users select an item from a list to view its full details.

Do not use sheets to hide information that users need to read to complete their task safely.

Avoid [presenting a sheet on top of another sheet](#presenting-a-sheet-on-top-of-another-sheet).

### How to use

Give the sheet a title that describes its purpose.

Choose a height that suits the content and the user's needs.

A sheet can take up part of the screen or extend to near the full height of the screen.

Provide a visible way to dismiss the sheet without requiring users to perform a gesture.

Support native dismissal behaviours where appropriate.

When the sheet is dismissed, return users to their previous screen without losing their place.

### Full-height sheets

A sheet that extends to near the full height of the screen can look similar to a full-screen presentation. The difference is in how users leave them and what happens when they do.

Use a full-screen presentation when:

- the task has more than 1 step
- users need to focus on the task without distractions
- leaving by accident would mean users lose information they have entered

Use a sheet, even if it needs to be full height, when:

- the content is self-contained and relates to the screen underneath
- users are likely to look at it briefly and then return to what they were doing
- dismissing it by accident would not have a meaningful consequence

If you find you need to stop users from swiping a sheet away so that they do not lose their progress, use a full-screen presentation instead.

### iOS

Use the native sheet presentation.

Allow the sheet to expand where more space is needed to display its content.

Use the [close button](/ios/toolbar/#close-button) to allow users to dismiss the sheet without completing an action.

### Android

Use a modal bottom sheet.

Support the native behaviours for expanding and dismissing the sheet, including the system Back button and gesture.

Use controls and actions that follow Android conventions.

### Making changes in a sheet

If users can make changes or selections within a sheet, make it clear how to apply or confirm them.

For example, when filtering messages, users can select the filters they want to use and select **Apply filters** to return to their list of messages.

If users dismiss the sheet without applying their changes, keep the filters they applied before.

Where dismissing a sheet has a consequence, make this clear to the user.

### Presenting a sheet on top of another sheet

Avoid presenting a sheet on top of another sheet wherever possible. Stacked sheets make it harder for users to understand where they are and how to get back to where they started.

Before stacking sheets, consider whether you can:

- show the content within the existing sheet
- use a full-screen presentation instead, with hierarchical navigation between steps
- dismiss the first sheet before presenting the next one

Only stack sheets if there is no other way to meet the user's need. If you do:

- do not stack more than 2 sheets
- make it clear how to dismiss each sheet and where the user will return to

## Using navigation patterns together

A journey can use more than one navigation pattern.

For example, when booking a GP appointment:

1. The user navigates from the home screen to GP appointments using hierarchical navigation.
2. They select **Book GP appointment** to start a full-screen journey.
3. They select **Booking tips from your GP** to read more information in a sheet.
4. They dismiss the sheet to return to their booking journey.
5. They navigate through the steps of the journey to book their appointment.
6. They complete the journey and return to GP appointments.

Each presentation should have a clear purpose and users should be able to understand how to return to their previous context.

## Maintaining consistency across platforms

Users should be able to complete the same tasks on iOS and Android, even where the navigation controls, transitions and gestures differ.

Use native components and behaviours where possible.

Make sure that users on both platforms:

- can understand where they are in the app
- can return to their previous screen
- can leave a task without accidentally submitting information
- understand the consequences of leaving a task
- get confirmation when they have completed a task

Use the same navigation pattern for similar interactions across NHS App services unless there is a clear user need to do something differently.

## Accessibility

Make sure navigation patterns work with the accessibility features available on iOS and Android.

This includes:

- VoiceOver on iOS and TalkBack on Android
- larger text and display sizes
- reduced motion settings
- switch access and alternative input methods
- portrait and landscape orientations, where supported

Make sure that:

- navigation and dismissal controls have accessible names
- users do not need to rely on gestures alone to navigate within the app or dismiss a presentation
- focus moves to an appropriate element when a screen is presented
- focus returns to a relevant element when a presentation is dismissed
- users can scroll to access content and actions that do not fit on the screen
- navigation does not result in an unexpected loss of information

Test navigation patterns on real iOS and Android devices with different accessibility settings.

## Research

Further research is needed to understand how users navigate between screens and complete tasks in the native NHS App.

This includes understanding whether users:

- recognise the difference between going back and leaving a journey
- understand when they are starting or completing a healthcare task
- can dismiss sheets and return to their previous screen
- understand what happens to their information when they leave a journey
- can navigate consistently across different NHS App services

[Share research findings](/community/share-findings/) and any changes to these patterns with the NHS App design system team.
