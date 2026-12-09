---
layout: layouts/docs.njk
title: App bar button
section: Android
subsection: Components
theme: Components
---

App bar buttons let users take actions on the current screen from the [top app bar](https://m3.material.io/components/app-bars/overview). They are the Android equivalent of the iOS [toolbar](/ios/toolbar/) items.

![Screenshot of a top app bar with the large heading 'Messages' and a white rounded button on the right with a filter icon and the word 'Filter'](/assets/images/android/app-bar-button-filter.png)

## When to use

Use app bar buttons for actions that relate to the whole screen, such as:

- filtering a list
- removing or restoring an item
- sending a message

Only include the most commonly used actions, and avoid placing too many actions in the app bar.

## When not to use

Do not use app bar buttons for actions that are infrequent and significant, such as booking an appointment or referring yourself for care. Use a button within the main content area for these instead.

Do not use app bar buttons to go back. The top app bar adds the back button for you.

Do not use app bar buttons on a coloured app bar, such as a blue one. The colours are designed for the grey app bar.

## How it works

`NHSAppBarButton` goes in the `actions` slot of a top app bar, at the end of the bar.

It has 2 forms:

- [icon only](#icon-button), when no `text` is given
- [text](#text-button), with or without an icon

It has 3 levels of emphasis:

- `Default` has no fill, for most actions
- `Subtle` has a white fill, for the one action users are most likely to want on the screen
- `Primary` has a green fill, for the main action that completes a task, such as sending a message

![Screenshot of 3 bin icon buttons: one with no fill, one in a white circle and one in a green circle with a white icon](/assets/images/android/app-bar-button-emphasis.png)

Use at most one `Subtle` or `Primary` button in an app bar.

The button gets slightly smaller while it is pressed, and the phone gives a short vibration when it is tapped.

## How to use

### Icon button

Use an icon button when you are confident through research that most users can understand the icon.

![Screenshot of a top app bar with a back arrow, the title 'Message' and a bin icon on the right](/assets/images/android/app-bar-button-icon.png)

```kotlin { .nhsuk-code--button }
NHSSmallTopAppBar(
    title = "Message",
    onBackClick = { navController.popBackStack() },
    actions = {
        NHSAppBarButton(
            onClick = { /* remove message */ },
            contentDescription = "Remove",
            icon = { Icon(Icons.Outlined.Delete, contentDescription = null) }
        )
    }
)
```

An icon button must have a `contentDescription`, which TalkBack reads out. The app will crash in development if it is missing.

### Text button

If the action cannot be reliably identified using an icon, use a text button instead.

![Screenshot of a top app bar with a back arrow, the title 'Removed message' and the bold word 'Restore' on the right](/assets/images/android/app-bar-button-text.png)

```kotlin { .nhsuk-code--button }
NHSAppBarButton(
    onClick = { /* restore message */ },
    text = "Restore"
)
```

Keep the text short. It is usually a verb.

You can add an icon before the text with `icon`. Set the icon's `contentDescription` to `null`, as the text already describes the action.

### Filter button

Use a filter button on list screens, so users can filter the list or change existing filters.

![Screenshot of a top app bar with the large heading 'Messages' and a white rounded button on the right with a filter icon and the word 'Filter'](/assets/images/android/app-bar-button-filter.png)

```kotlin { .nhsuk-code--button }
NHSLargeTopAppBarScaffold(
    title = "Messages",
    actions = {
        NHSAppBarButton(
            onClick = { /* open filters */ },
            icon = {
                Icon(
                    Icons.Outlined.FilterList,
                    contentDescription = null,
                    modifier = Modifier.size(20.dp)
                )
            },
            text = "Filter",
            emphasis = NHSAppBarButtonEmphasis.Subtle
        )
    }
) { padding ->
    // the rest of the screen
}
```

Show both the icon and the word 'Filter', as research on iOS showed that not all users understand the icon.

When filters are active, show the number of active filters in brackets.

![Screenshot of the same 'Filter' button showing 'Filter (2)'](/assets/images/android/app-bar-button-filter-active.png)

```kotlin { .nhsuk-code--button }
text = if (activeFilterCount > 0) "Filter ($activeFilterCount)" else "Filter"
```

### Primary button

Use a primary app bar button for the action that completes a task on the screen, such as sending a message.

![Screenshot of a top app bar with a back arrow, the title 'New message' and a green rounded button on the right with a send icon and the white word 'Send'](/assets/images/android/app-bar-button-primary.png)

```kotlin { .nhsuk-code--button }
NHSAppBarButton(
    onClick = { /* send message */ },
    icon = {
        Icon(
            Icons.AutoMirrored.Outlined.Send,
            contentDescription = null,
            modifier = Modifier.size(20.dp)
        )
    },
    text = "Send",
    emphasis = NHSAppBarButtonEmphasis.Primary
)
```

### Disabled buttons

Set `enabled = false` to show a button that cannot be used yet, for example a 'Send' button before the user has written a message.

## Writing for this component

Keep labels short and in sentence case. Use a verb that says what will happen, such as 'Remove' or 'Restore'.

If an action cannot be undone, ask the user to confirm it first, for example with an [alert dialog](https://m3.material.io/components/dialogs/overview).

Follow the [NHS content guide](https://service-manual.nhs.uk/content) for style, voice and tone.

## Accessibility

This component supports font scaling, dark mode, high contrast and TalkBack.

TalkBack announces the button using its text, or its `contentDescription` for an icon button.

Every button has a touch target of at least 48 by 48dp.

## Research

If your team has tested app bar buttons with users, please [share your research findings](/community/share-findings/).
