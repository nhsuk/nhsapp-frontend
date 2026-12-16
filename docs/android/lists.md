---
layout: layouts/docs.njk
title: Lists
section: Android
subsection: Components
theme: Components
---

Lists show a group of tappable rows in a single column.

![Screenshot of a list with 3 rows, Amoxicillin, Atorvastatin and Cetirizine, grouped into one block with rounded outer corners](/assets/images/android/list-basic.png)

## When to use

Use a list for a collection of similar items that each lead somewhere, such as messages, appointments, medicines or settings.

You can group rows into sections, for example repeat prescriptions and one-off prescriptions.

## When not to use

Every row in a list is a button. Do not use a list to show information that the user cannot tap. Use text, or a card, instead.

Do not put a switch, checkbox or radio button inside a list row. Use the design system's switch, checkbox or radio rows instead. They are separate components that line up with list rows.

## How it works

There are 2 components:

- `NHSListItem` is a single row
- `NHSListSection` groups rows into one block, with an optional section title

The section rounds the outer corners of the block and puts a small gap between each row, so the rows look like one card split into segments.

Each row can have:

- a title
- a subtitle above the title
- supporting text below the title
- an icon at the start
- a badge, or a value, at the end

Tapping a row plays the standard Android click sound and shows the [Material ripple](https://developer.android.com/develop/ui/compose/touch-input/user-interactions/migrate-indication-ripple), clipped to the row's shape.

Rows do not show a chevron. On Android, the whole row looking tappable is enough to show that it leads somewhere.

Examples:

- [Basic list](#basic-list)
- [List with sections](#list-with-sections)
- [Rows with icons](#rows-with-icons)
- [Rows with a subtitle](#rows-with-a-subtitle)
- [Rows with a value](#rows-with-a-value)
- [Styles](#styles)

## How to use

### Basic list

Pass a list of `ListItemData` to `NHSListSection`. Give each item a unique `id`, a `title` and an `onClick` action.

![Screenshot of a list with 3 white rows, Amoxicillin, Atorvastatin and Cetirizine, grouped into one block with rounded outer corners](/assets/images/android/list-basic.png)

```kotlin { .nhsuk-code--button }
NHSListSection(
    items = listOf(
        ListItemData(id = "amoxicillin", title = "Amoxicillin", onClick = { /* open Amoxicillin */ }),
        ListItemData(id = "atorvastatin", title = "Atorvastatin", onClick = { /* open Atorvastatin */ }),
        ListItemData(id = "cetirizine", title = "Cetirizine", onClick = { /* open Cetirizine */ })
    )
)
```

### List with sections

Use one `NHSListSection` for each group of rows, and give each one a `title`. The title is shown above the block and is read out as a heading by TalkBack.

![Screenshot of 2 groups of rows. The first group has the title 'Repeat prescriptions' with rows for Atorvastatin and Levothyroxine. The second group has the title 'One-off prescriptions' with rows for Amoxicillin and Fusidic acid cream.](/assets/images/android/list-sections.png)

```kotlin { .nhsuk-code--button }
NHSListSection(
    title = "Repeat prescriptions",
    items = listOf(
        ListItemData(id = "atorvastatin", title = "Atorvastatin", onClick = { }),
        ListItemData(id = "levothyroxine", title = "Levothyroxine", onClick = { })
    )
)
NHSListSection(
    title = "One-off prescriptions",
    items = listOf(
        ListItemData(id = "amoxicillin", title = "Amoxicillin", onClick = { }),
        ListItemData(id = "fusidic-acid", title = "Fusidic acid cream", onClick = { })
    )
)
```

Write section titles in sentence case and keep them short.

### Rows with icons

Use `customIcon` to show an icon in a pale blue circle at the start of the row. Use filled [Material Symbols](https://fonts.google.com/icons), as in the NHS app's home screen.

Use `supportingText` to explain where the row leads. Use `badge` to show a count, such as the number of unread messages.

![Screenshot of 2 rows with icons. The first has a bell icon, the title 'Messages', the text 'Read messages from your GP surgery and other NHS services' and a blue badge with the number 3. The second has a cog icon, the title 'Change settings' and the text 'Manage app settings and preferences'.](/assets/images/android/list-icons.png)

```kotlin { .nhsuk-code--button }
NHSListSection(
    items = listOf(
        ListItemData(
            id = "messages",
            title = "Messages",
            supportingText = "Read messages from your GP surgery and other NHS services",
            badge = "3",
            badgeContentDescription = "3 unread",
            customIcon = {
                MaterialSymbol(MaterialSymbols.NOTIFICATIONS, null, tint = MaterialTheme.nhsBlue, weight = 300, fill = 1)
            },
            onClick = { /* open messages */ }
        ),
        ListItemData(
            id = "settings",
            title = "Change settings",
            supportingText = "Manage app settings and preferences",
            customIcon = {
                MaterialSymbol(MaterialSymbols.SETTINGS, null, tint = MaterialTheme.nhsBlue, weight = 300, fill = 1)
            },
            onClick = { /* open settings */ }
        )
    )
)
```

Always set `badgeContentDescription` when you use a badge, so TalkBack users hear what the number means. If you leave it out, TalkBack reads the number followed by "new".

Use icons on every row in a section, or on none of them.

### Rows with a subtitle

Use `subtitle` for a short label above the title, such as a status.

![Screenshot of a row with the small grey text 'Booked' above the title 'Flu vaccination', and the grey text 'Tuesday 14 October at 10:30am' below it](/assets/images/android/list-subtitle.png)

```kotlin { .nhsuk-code--button }
NHSListSection(
    items = listOf(
        ListItemData(
            id = "flu",
            subtitle = "Booked",
            title = "Flu vaccination",
            supportingText = "Tuesday 14 October at 10:30am",
            onClick = { /* open the appointment */ }
        )
    )
)
```

### Rows with a value

To show a value at the end of a row, such as the current setting, use `NHSListItem` with `trailingContent`. Pass the rows to the `content` version of `NHSListSection`, which groups any rows you give it.

![Screenshot of a section titled 'Settings' with 2 rows: 'Language' with the grey value 'English' on the right, and 'Text size' with the grey value 'Default' on the right](/assets/images/android/list-trailing.png)

```kotlin { .nhsuk-code--button }
NHSListSection(
    title = "Settings",
    content = listOf(
        {
            NHSListItem(
                title = "Language",
                onClick = { /* open language settings */ },
                trailingContent = {
                    Text("English", color = MaterialTheme.nhsGrey)
                }
            )
        },
        {
            NHSListItem(
                title = "Text size",
                onClick = { /* open text size settings */ },
                trailingContent = {
                    Text("Default", color = MaterialTheme.nhsGrey)
                }
            )
        }
    )
)
```

Only put text or a status in `trailingContent`. Do not put a button, switch or anything else the user can interact with in it.

Use `NHSListItem` directly in the same way when you need its other options, such as `onClickLabel` to change what TalkBack says the row does.

### Styles

Rows are white by default. You can change the style of a whole section.

For a group of links to further information, use the secondary background with blue text. This is how the "Information and support" section looks on the NHS app's home screen.

![Screenshot of a section titled 'Information and support' with 3 grey rows with blue text: 'Check your symptoms using 111 online', 'Find health information and advice' and 'Find NHS services near you'](/assets/images/android/list-links.png)

```kotlin { .nhsuk-code--button }
NHSListSection(
    title = "Information and support",
    backgroundColor = MaterialTheme.nhsSecondaryBackground,
    textColor = MaterialTheme.nhsBlue,
    items = listOf(
        ListItemData(id = "111", title = "Check your symptoms using 111 online", onClick = { }),
        ListItemData(id = "atoz", title = "Find health information and advice", onClick = { }),
        ListItemData(id = "services", title = "Find NHS services near you", onClick = { })
    )
)
```

Use `borderColor` to give each row an outline:

![Screenshot of 2 white rows, 'Contact details' and 'Your GP surgery', each with a blue outline](/assets/images/android/list-outlined.png)

```kotlin { .nhsuk-code--button }
NHSListSection(
    borderColor = MaterialTheme.nhsBlue,
    items = listOf(
        ListItemData(id = "contact", title = "Contact details", onClick = { }),
        ListItemData(id = "gp", title = "Your GP surgery", onClick = { })
    )
)
```

Use one style for all the sections on a screen, unless a section has a different purpose, such as links to information.

## Writing

Start each row title with a capital letter and do not end it with a full stop.

Keep titles short. Put any explanation in the supporting text.

When rows lead directly to tasks, start the title with a verb, for example "Change settings".

## Accessibility

This component supports font scaling, dark mode, high contrast and TalkBack.

TalkBack reads each row as a single button, including its subtitle, title and supporting text. Icons are decorative and are not read out.

Section titles are read out as headings, so TalkBack users can jump between sections.

At large text sizes, the icon grows and stays centred against the whole row as the text wraps.

## Research

If your team has tested lists with users, please [share your research findings](/community/share-findings/).
