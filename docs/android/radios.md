---
layout: layouts/docs.njk
title: Radios
section: Android
subsection: Components
theme: Components
discussionID: 719
---

Use radios when users need to choose 1 answer from a list.

![Screenshot of a screen titled 'When are you next due to take your medicine?' with 4 radio options in a white card. 'In 6 to 12 hours' is selected and shows a filled blue radio. The other options are 'In less than 6 hours', 'More than 12 hours' and 'I’m not sure'. A green 'Continue' button is at the bottom of the screen.](/assets/images/android/radio-full-page.png)

Radios work in the same way as [radios on the web](https://service-manual.nhs.uk/design-system/components/radios). The iOS equivalent is the [picker](/ios/picker).

## When to use

Use radios when users can only choose 1 option from a short list, and all the options should be visible.

## When not to use

Do not use radios:

- for a setting that takes effect straight away, such as turning notifications on or off – use a [switch](/android/switch/) instead
- if users can choose more than 1 option – use checkboxes instead
- to filter or sort a list

## How it works

Radios are built on the [Material 3 radio button](https://developer.android.com/develop/ui/compose/components/radio-button). They keep its standard behaviour and animation, with NHS App colours.

![Screenshot of 3 radio options with grey rings and no option selected: 'By text message', 'By email' and 'By phone call'.](/assets/images/android/radio-unselected.png)

The radio shows whether an option is selected:

- a selected option has a blue ring with a filled blue dot
- an unselected option has a grey ring

There is 1 style, which is applied automatically.

The whole row can be tapped, not just the radio. Each row is at least 48dp high. When the selected option changes, the phone gives a short haptic confirmation.

Each row includes 16dp padding at the start. In a white card, this sets the options in from the edge of the card.

## How to use

Use `NHSRadioGroup` from the NHS App design system. Radios only make sense as a set, so there is no component for a single radio on its own.

Pass the list of `options`, the `selected` option (or `null` if nothing has been chosen yet) and an `onSelect` function. The trailing `label` lambda sets the text for each option.

`options` can be a list of any type, such as strings or an enum. Options are shown in the order of the list.

### If you're asking 1 question on the screen

If a question and its options take up the whole screen, use the question as the screen title. `NHSLargeTopAppBarScaffold` shows the title as a heading, so TalkBack users hear the question before the options.

Place the group inside an `NHSListSection` to show the options in a white card. This is how radios should appear on form pages, and matches how [switches](/android/switch/) and list items are shown. Pass the whole `NHSRadioGroup` as a single item, so TalkBack still reads the options as one group.

Do not select an option by default. This makes sure users actively choose an answer. Disable the continue button until an option is selected, following the [questions pattern](/patterns/questions/).

```kotlin { .nhsuk-code--button }
val options = listOf(
    "In less than 6 hours",
    "In 6 to 12 hours",
    "More than 12 hours",
    "I’m not sure"
)
var selected by remember { mutableStateOf<String?>(null) }

NHSLargeTopAppBarScaffold(
    title = "When are you next due to take your medicine?",
    onBackClick = { /* navigate back */ },
    bottomBar = {
        NHSPrimaryButton(
            text = "Continue",
            onClick = { /* handle continue */ },
            enabled = selected != null,
            modifier = Modifier
                .fillMaxWidth()
                .navigationBarsPadding()
                .padding(16.dp)
        )
    }
) { padding ->
    NHSListSection(
        content = listOf(
            {
                NHSRadioGroup(
                    options = options,
                    selected = selected,
                    onSelect = { selected = it }
                ) { it }
            }
        ),
        modifier = Modifier
            .padding(padding)
            .padding(horizontal = 16.dp)
    )
}
```

### If you're asking more than 1 question on the screen

![Screenshot of a radio group with the question 'How would you like to be contacted?' above 3 options: 'By text message', 'By email' and 'By phone call'. 'By email' is selected.](/assets/images/android/radio-question.png)

Show the question above the radios and mark it as a heading, so TalkBack users know what the options are for:

```kotlin { .nhsuk-code--button }
var contactMethod by remember { mutableStateOf<String?>(null) }

Text(
    text = "How would you like to be contacted?",
    style = MaterialTheme.typography.titleMedium,
    modifier = Modifier
        .padding(horizontal = 16.dp)
        .semantics { heading() }
)
NHSRadioGroup(
    options = listOf("By text message", "By email", "By phone call"),
    selected = contactMethod,
    onSelect = { contactMethod = it }
) { it }
```

### Radios with hint text

![Screenshot of 2 radio options, each with grey hint text below the label. 'By text message' is selected and has the hint 'We’ll send a code to your mobile phone'. 'By email' has the hint 'We’ll send a code to your email address'.](/assets/images/android/radio-subtitle.png)

Use `subtitle` to add hint text to an option. Return `null` for options that do not need it.

Keep labels short and put supporting detail in the hint.

```kotlin { .nhsuk-code--button }
NHSRadioGroup(
    options = listOf("By text message", "By email"),
    selected = codeMethod,
    onSelect = { codeMethod = it },
    subtitle = {
        when (it) {
            "By text message" -> "We’ll send a code to your mobile phone"
            else -> "We’ll send a code to your email address"
        }
    }
) { it }
```

### Using an enum

Use the `label` lambda to map each option to its text:

```kotlin { .nhsuk-code--button }
enum class ContactMethod(val label: String) {
    Sms("By text message"),
    Email("By email"),
    Phone("By phone call")
}

var contactMethod by remember { mutableStateOf<ContactMethod?>(null) }

NHSRadioGroup(
    options = ContactMethod.entries,
    selected = contactMethod,
    onSelect = { contactMethod = it }
) { it.label }
```

### Unavailable options

![Screenshot of 3 radio options shown in pale grey to indicate they cannot be selected. 'By email' is selected with a pale blue radio.](/assets/images/android/radio-disabled.png)

Set `enabled = false` to show a group that cannot be changed. The radios and their labels are dimmed.

Avoid this if you can. It's often better to remove options users cannot choose, or explain why they are not available.

```kotlin { .nhsuk-code--button }
NHSRadioGroup(
    options = listOf("By text message", "By email", "By phone call"),
    selected = "By email",
    onSelect = { },
    enabled = false
) { it }
```

## Error messages

`NHSRadioGroup` does not have an error state yet. If you need to show an error, for example because the user has not chosen an option, [get in touch with the NHS App design system team](/community/help-and-feedback/).

## Accessibility

`NHSRadioGroup` groups the options together for TalkBack. Each row is read out as a single item, with its label, hint and whether it is selected.

The group does not have its own label, so always make the question visible as a heading directly before the radios.

Labels wrap onto more lines when the text size is increased, so they are not cut off.

Follow the [NHS service manual guidance on radios](https://service-manual.nhs.uk/design-system/components/radios) for how to write questions and options.
