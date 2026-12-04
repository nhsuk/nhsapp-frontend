---
layout: layouts/docs.njk
title: Switch
section: Android
subsection: Components
theme: Components
---

Switches let users turn a single option on or off. They are built on the [Material 3 switch](https://m3.material.io/components/switch).

Use a switch for a setting that takes effect straight away, without a separate save step. If the user confirms their choice later, for example by submitting a form, use a checkbox instead. If users need to choose one answer from a small list, use [radio buttons](/android/radios/).

![Screenshot of 2 switches in a white card: a switch labelled 'On' with a blue track and a tick on the thumb, and a switch labelled 'Off' with a grey track and a dash on the thumb](/assets/images/android/switch.png)

## How it works

There is one style. It uses the Material 3 `Switch`, so it keeps the standard Android behaviour, ripple and animation.

- When on, the track is NHS blue and the thumb shows a tick.
- When off, the track is grey and the thumb shows a dash.
- When disabled, the switch and its label are faded.

The tick and dash show the state without relying on colour alone. Switching on and switching off also give different haptic feedback.

## How to use

Use `NHSSwitchRow` from the NHS App design system. It places a label at the start and the switch at the end, and the whole row can be tapped to change the switch.

Do not use the Material `Switch` directly, as it will not have the NHS colours, haptics or accessibility built in.

```kotlin { .nhsuk-code--button }
var isOn by remember { mutableStateOf(true) }
var isOff by remember { mutableStateOf(false) }

NHSSwitchRow(
    label = "On",
    checked = isOn,
    onCheckedChange = { isOn = it }
)

NHSSwitchRow(
    label = "Off",
    checked = isOff,
    onCheckedChange = { isOff = it }
)
```

### In a list section

![Screenshot of a white card containing the label 'Face ID' and a blue switch turned on](/assets/images/android/switch-row.png)

Place switch rows inside an `NHSListSection` to show them in a white card. Rows have the same spacing as list items, so they can sit alongside them in the same section.

```kotlin { .nhsuk-code--button }
var faceId by remember { mutableStateOf(true) }

NHSListSection(
    content = listOf(
        {
            NHSSwitchRow(
                label = "Face ID",
                checked = faceId,
                onCheckedChange = { faceId = it }
            )
        }
    )
)
```

### More than one answer to a question

When users can select more than one answer to a question, give each option its own switch. Use the question as the screen title.

![A screen asking 'Which symptoms do you have?', with Cough and Runny nose switched on, Sore throat and Headache switched off, and a green Continue button at the bottom](/assets/images/android/switch-multiple-selection.png)

```kotlin { .nhsuk-code--button }
var hasCough by remember { mutableStateOf(false) }
var hasSoreThroat by remember { mutableStateOf(false) }
var hasRunnyNose by remember { mutableStateOf(false) }
var hasHeadache by remember { mutableStateOf(false) }

Column(verticalArrangement = Arrangement.spacedBy(16.dp)) {
    Text(
        text = "Which symptoms do you have?",
        style = MaterialTheme.typography.headlineSmall
    )

    NHSListSection(
        content = listOf(
            { NHSSwitchRow(label = "Cough", checked = hasCough, onCheckedChange = { hasCough = it }) },
            { NHSSwitchRow(label = "Sore throat", checked = hasSoreThroat, onCheckedChange = { hasSoreThroat = it }) },
            { NHSSwitchRow(label = "Runny nose", checked = hasRunnyNose, onCheckedChange = { hasRunnyNose = it }) },
            { NHSSwitchRow(label = "Headache", checked = hasHeadache, onCheckedChange = { hasHeadache = it }) }
        )
    )

    NHSPrimaryButton(
        text = "Continue",
        onClick = { /* navigate to the next screen */ },
        modifier = Modifier.fillMaxWidth()
    )
}
```

### Switch with a subtitle

![Screenshot of a white card with the label 'Allow optional analytic cookies', the grey supporting text 'I accept the use of optional analytic cookies used to improve the performance of the NHS App' and a blue switch turned on](/assets/images/android/switch-subtitle.png)

When a switch needs supporting text, pass a `title` and a `subtitle`.

```kotlin { .nhsuk-code--button }
var acceptsCookies by remember { mutableStateOf(true) }

NHSSwitchRow(
    title = "Allow optional analytic cookies",
    subtitle = "I accept the use of optional analytic cookies used to improve the performance of the NHS App",
    checked = acceptsCookies,
    onCheckedChange = { acceptsCookies = it }
)
```

Keep the title short and put the detail in the subtitle, so the on or off state is clear at a glance.

### Disabled

![Screenshot of 2 faded switch rows in a white card: 'Face ID' with a pale blue switch turned on, and 'Fingerprint' with a pale grey switch turned off](/assets/images/android/switch-disabled.png)

Set `enabled = false` when the option is not available. The switch and the label text are both faded.

```kotlin { .nhsuk-code--button }
NHSSwitchRow(
    label = "Face ID",
    checked = true,
    onCheckedChange = { },
    enabled = false
)
```

### Switch on its own

![Screenshot of 2 switches without labels: a blue switch turned on with a tick on the thumb, and a grey switch turned off with a dash on the thumb](/assets/images/android/switch-bare.png)

Only use `NHSSwitch` without a row when the switch sits in a custom layout. It needs a `contentDescription`, so that TalkBack can say what the switch controls.

```kotlin { .nhsuk-code--button }
var appointmentReminders by remember { mutableStateOf(false) }

NHSSwitch(
    checked = appointmentReminders,
    onCheckedChange = { appointmentReminders = it },
    contentDescription = "Appointment reminders"
)
```

Do not put a switch inside a list item that also opens another screen when tapped. This gives 2 actions in the same place, which is confusing for users and for TalkBack.

## Accessibility

This component supports font scaling, dark mode, high contrast and TalkBack.

`NHSSwitchRow` combines the label and the switch, so TalkBack reads them together as one item, for example "Face ID, switch, on". The whole row is at least 48dp high, so it is easy to tap.

The state is shown in more than one way: by the track colour, the thumb position, the tick or dash on the thumb, and different haptic feedback for on and off.

Disabled switches are faded but are still read out by TalkBack, so users know the option exists even when it is not available.
