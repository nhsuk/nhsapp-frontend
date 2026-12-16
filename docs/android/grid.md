---
layout: layouts/docs.njk
title: Grid
section: Android
subsection: Components
theme: Components
---

The grid shows the main sections of the app as tappable cards.

![Screenshot of a section titled 'Health services' with a grid of 6 white cards in 2 columns. Each card has a blue icon in a pale blue circle and a label: 'Prescriptions', 'Appointments', 'Test results', 'Vaccinations', 'Health conditions' and 'Documents'.](/assets/images/android/grid.png)

## When to use

Use the grid once, on the home screen, to link to the main sections of the app.

## When not to use

Do not use the grid on any other screen. Use a list instead.

## How it works

`NHSGridSection` lays out cards in rows. Each card has an icon at the top and a short label below it.

The grid has 2 columns by default. Cards in the same row are always the same height, so they line up when one label is longer than another.

Each card is one tap target. Tapping a card plays the standard Android click sound and shows the Material ripple.

At large text sizes, show the same items as a list instead. See [large text](#large-text).

## How to use

Pass a list of `GridItemData` to `NHSGridSection`. Give each item a unique `id`, a `title`, an `icon` and an `onClick` action.

![Screenshot of a section titled 'Health services' with a grid of 6 white cards in 2 columns. Each card has a blue icon in a pale blue circle and a label: 'Prescriptions', 'Appointments', 'Test results', 'Vaccinations', 'Health conditions' and 'Documents'.](/assets/images/android/grid.png)

```kotlin { .nhsuk-code--button }
NHSGridSection(
    title = "Health services",
    items = listOf(
        GridItemData(
            id = "prescriptions",
            title = "Prescriptions",
            icon = Icons.Outlined.Medication,
            customIcon = {
                MaterialSymbol(MaterialSymbols.PILL, null, tint = MaterialTheme.nhsBlue, weight = 300, fill = 1)
            },
            onClick = { /* open prescriptions */ }
        ),
        GridItemData(
            id = "appointments",
            title = "Appointments",
            icon = Icons.Outlined.CalendarMonth,
            customIcon = {
                MaterialSymbol(MaterialSymbols.CALENDAR_MONTH, null, tint = MaterialTheme.nhsBlue, weight = 300, fill = 1)
            },
            onClick = { /* open appointments */ }
        )
        // More items
    )
)
```

Use `customIcon` to show a filled Material Symbol, as in the NHS App. `icon` is required, and is shown if you do not set `customIcon`.

The section `title` is read out as a heading by TalkBack.

### Actions

Each card calls its `onClick` action when tapped. Usually this opens the section of the app the card links to.

### Badges and subtitles

Use `badge` to show a count on the icon, such as the number of unread messages. Use `subtitle` for one short line of extra information.

![Screenshot of 2 cards. The first has a bell icon with a blue badge showing the number 3, the label 'Messages' and the grey text '3 unread'. The second has a calendar icon and the label 'Appointments'.](/assets/images/android/grid-badge.png)

```kotlin { .nhsuk-code--button }
GridItemData(
    id = "messages",
    title = "Messages",
    subtitle = "3 unread",
    badge = "3",
    badgeContentDescription = "3 unread",
    icon = Icons.Outlined.Notifications,
    customIcon = {
        MaterialSymbol(MaterialSymbols.NOTIFICATIONS, null, tint = MaterialTheme.nhsBlue, weight = 300, fill = 1)
    },
    onClick = { /* open messages */ }
)
```

Always set `badgeContentDescription` when you use a badge, so TalkBack users hear what the number means.

### Large text

Labels on grid cards are cut off after 2 lines, and the subtitle after 1 line. At large text sizes, show the same items in a list instead, so labels can wrap and nothing is cut off.

Use `isLargeTextMode()` from the design system's theme to choose between the grid and the list. It is true when the user's font size is 150% or more.

![Screenshot of the Health services section at a large text size, shown as a list of 6 full-width rows. Each row has the same blue icon in a pale blue circle at the start, followed by the label in large text.](/assets/images/android/grid-large-text.png)

```kotlin { .nhsuk-code--button }
@Composable
private fun HealthServices(services: List<GridItemData>) {
    if (isLargeTextMode()) {
        NHSListSection(
            title = "Health services",
            items = services.map { service ->
                ListItemData(
                    id = service.id,
                    title = service.title,
                    customIcon = service.customIcon,
                    onClick = service.onClick
                )
            }
        )
    } else {
        NHSGridSection(
            title = "Health services",
            items = services
        )
    }
}
```

### Columns

Use the default of 2 columns on phones. On wider screens, such as tablets, you can set `columns` to 3 or more. The grid does not change its number of columns by itself.

## Writing

Keep labels short, ideally 1 or 2 words, so they fit on 1 line.

Use the name of the section the card opens, for example "Prescriptions".

## Accessibility

This component supports font scaling, dark mode, high contrast and TalkBack.

TalkBack reads each card's label and subtitle together as one item. Icons are decorative and are not read out.

At large text sizes, switch to a list, as described in [large text](#large-text).

## Research

If your team has tested the grid with users, please [share your research findings](/community/share-findings/).
