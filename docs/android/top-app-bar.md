---
layout: layouts/docs.njk
title: Top app bar
section: Android
subsection: Components
theme: Components
---

The top app bar shows the title of a screen, with a back button and actions. It is the Android equivalent of the iOS [title](/ios/title/).

![Screenshot of 2 phone screens: on the left, a back arrow with a large bold 'Prescriptions' heading below it; on the right, the same screen scrolled so the heading is smaller and next to the back arrow](/assets/images/android/top-app-bar-large.png)

## When to use

Use a top app bar on every screen, so users know where they are.

## When not to use

Do not use the top app bar title for headings within a screen. Use a section header instead.

Do not use more than one top app bar on a screen.

## How it works

There are 3 sizes, based on the [Material 3 top app bar](https://m3.material.io/components/app-bars/overview):

- [large top app bar](#large-top-app-bar), for most screens
- [small top app bar](#small-top-app-bar), for screens with a short task or a full-screen dialog
- [medium top app bar](#medium-top-app-bar)

The large top app bar shows a large heading below the back button. When the user scrolls down, the heading gets smaller and moves up next to the back button. When the user scrolls back to the top, it expands again.

## How to use

### Large top app bar

Use `NHSLargeTopAppBarScaffold` for most screens. It sets up the top app bar, the scroll behaviour and the screen background for you.

![Screenshot of 2 phone screens: on the left, a back arrow with a large bold 'Prescriptions' heading below it; on the right, the same screen scrolled so the heading is smaller and next to the back arrow](/assets/images/android/top-app-bar-large.png)

```kotlin { .nhsuk-code--button }
NHSLargeTopAppBarScaffold(
    title = "Prescriptions",
    onBackClick = { navController.popBackStack() }
) { padding ->
    LazyColumn(contentPadding = padding) {
        // the rest of the screen
    }
}
```

Pass `onBackClick` to show a back button. Leave it out on a top-level screen, such as a tab in the navigation bar, where there is nowhere to go back to.

Pass the `padding` to the screen's scrolling content, so the content starts below the top app bar.

#### With a long title

A long title wraps onto 2 lines. When it collapses, it shows on 1 line and is cut off with an ellipsis if it does not fit.

Use `collapsedTitle` to give a shorter version for the collapsed bar, so it is not cut off.

![Screenshot of a phone screen with a back arrow and the large bold heading 'Choose a pharmacy for your prescriptions' wrapping onto 2 lines below it](/assets/images/android/top-app-bar-long-title.png)

```kotlin { .nhsuk-code--button }
NHSLargeTopAppBarScaffold(
    title = "Choose a pharmacy for your prescriptions",
    collapsedTitle = "Choose a pharmacy",
    onBackClick = { navController.popBackStack() }
) { padding ->
    // the rest of the screen
}
```

#### With an icon

An icon may help users recognise a section. Only use it on the first screen the user opens from the home screen or navigation bar, not on later screens.

The icon stays next to the title when the bar collapses.

![Screenshot of 2 phone screens: on the left, a back arrow with a blue pill icon in a pale blue circle and the large bold heading 'Prescriptions' below it; on the right, the same screen scrolled so the icon and heading are smaller and next to the back arrow](/assets/images/android/top-app-bar-icon.png)

`NHSLargeTopAppBarScaffold` does not support icons, so use `NHSLargeTopAppBar` with a Material 3 `Scaffold`. Pass the scroll behaviour to both, so the bar collapses as the content scrolls.

```kotlin { .nhsuk-code--button }
val scrollBehavior = TopAppBarDefaults.exitUntilCollapsedScrollBehavior()

Scaffold(
    modifier = Modifier.nestedScroll(scrollBehavior.nestedScrollConnection),
    topBar = {
        NHSLargeTopAppBar(
            title = "Prescriptions",
            titleIcon = MaterialSymbols.PILL,
            navigationType = NHSTopAppBarNavigationType.Back,
            onBackClick = { /* go back */ },
            scrollBehavior = scrollBehavior
        )
    },
    containerColor = MaterialTheme.nhsGrey5
) { padding ->
    // the rest of the screen
}
```

`titleIcon` takes a Material Symbols icon from `MaterialSymbols`.

#### With an avatar

Use an avatar when the screen is about a person or organisation, such as a GP surgery or someone the user cares for.

The avatar gets smaller as the bar collapses.

![Screenshot of a back arrow with a pale blue circle containing the initials 'OS' next to the large bold heading 'Oakwood Surgery'](/assets/images/android/top-app-bar-avatar.png)

```kotlin { .nhsuk-code--button }
NHSLargeTopAppBarScaffold(
    title = "Oakwood Surgery",
    titleAvatar = { avatarSize ->
        NHSAvatar(name = "Oakwood Surgery", size = avatarSize)
    },
    onBackClick = { navController.popBackStack() }
) { padding ->
    // the rest of the screen
}
```

Use the `avatarSize` you are given, so the avatar scales with the bar.

#### With actions

Use the `actions` slot to add buttons to the end of the bar, such as a button to edit or share.

```kotlin { .nhsuk-code--button }
NHSLargeTopAppBarScaffold(
    title = "Messages",
    actions = {
        // app bar buttons
    }
) { padding ->
    // the rest of the screen
}
```

### Small top app bar

Use `NHSSmallTopAppBar` for screens where a large heading would take up too much space, such as a full-screen dialog or a short task.

![Screenshot of a back arrow next to the bold title 'Removed messages' on one line](/assets/images/android/top-app-bar-small.png)

```kotlin { .nhsuk-code--button }
Scaffold(
    topBar = {
        NHSSmallTopAppBar(
            title = "Removed messages",
            onBackClick = { navController.popBackStack() }
        )
    },
    containerColor = MaterialTheme.nhsGrey5
) { padding ->
    // the rest of the screen
}
```

The small top app bar does not collapse.

The title shows on 1 line and is cut off with an ellipsis if it does not fit. As the small bar is the only place the heading appears, keep the title short enough that it is not cut off, including at large text sizes.

### Medium top app bar

`NHSMediumTopAppBar` shows the title on 1 line below the back button, and collapses as the user scrolls. It takes the same parameters as the small top app bar, plus a `scrollBehavior`.

Use the large top app bar instead, unless your team has a reason to use the medium size.

### Navigation icon

The `navigationType` parameter sets what shows at the start of the bar:

- `NHSTopAppBarNavigationType.Back` shows a back arrow, which calls `onBackClick`
- `NHSTopAppBarNavigationType.NHSLogo` shows the NHS logo
- `NHSTopAppBarNavigationType.None` shows nothing

The small top app bar shows a back arrow by default. The large and medium top app bars show the NHS logo by default.

## Writing for this component

Keep the title short and in sentence case, naming what the screen is for.

Use the same words as the link or button the user tapped to get there, so they know they are in the right place.

Follow the [NHS content guide](https://service-manual.nhs.uk/content) for style, voice and tone.

## Accessibility

This component supports font scaling, dark mode, high contrast and TalkBack.

At large text sizes, the title gets bigger and can wrap onto 2 lines.

![Screenshot at 200% text size of a back arrow with the large bold heading 'Choose a pharmacy for your prescriptions' wrapping onto 2 lines](/assets/images/android/top-app-bar-large-text.png)

TalkBack announces the title as a heading, so users can jump straight to it.

When a screen opens, `NHSLargeTopAppBarScaffold` tells TalkBack the name of the new screen, using the title.

Use `accessibilityTitle` if the title needs to be read out differently, for example to expand an abbreviation.

TalkBack announces the back button as "Back".

The icon and avatar next to the title are decorative and are not read out.

## Research

If your team has tested the top app bar with users, please [share your research findings](/community/share-findings/).
