<!-- prettier-ignore-file -->

| Option                        | Description                                                                                                                               |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `.nhsPrimary`                 | A solid green button for the main action on a screen                                                                                      |
| `.nhsSecondary`               | An outlined blue button for supporting actions                                                                                            |
| `.nhsPrimaryReverse`          | A solid white button with blue text, for use on dark backgrounds                                                                          |
| `.nhsWarning`                 | A solid red button for destructive actions                                                                                                |
| `.nhsPlain`                   | A text button with no background or border: NHS blue by default, NHS red with `role: .destructive`                                        |
| `.fitted`                     | Chain onto any preset to size the button to its label instead of filling the container width                                              |
| `.nhsButtonLoading(_:title:)` | Shows a spinner and "Loading", or custom text, in place of the label while an action is in progress. The button is disabled while loading |
