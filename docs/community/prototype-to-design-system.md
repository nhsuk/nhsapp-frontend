---
layout: layouts/docs.njk
title: From prototype to design system
order: 0
description: How a new component, variant or pattern goes from a team's prototype to the NHS App design system.
help: no
section: Community
subsection: Community
theme: Contributing
themeOrder: 1
sectionCaption: Contributing
---

Use this when you've explored a new component, variant or pattern and think other teams could use it.

You can talk to the NHS App design system team at any step. Ask questions in the [#nhsapp-design-system](https://nhsdigitalcorporate.enterprise.slack.com/archives/C06GY1LRP19) Slack channel or come to the [native design and research office hours](https://nhsd-confluence.digital.nhs.uk/spaces/NO/pages/1555603192/Native+Design+and+Research+Office+Hours+Calendar).

## Prototype

### 1. Design it in a prototype

Explore and test the idea with users. Use existing design system components and styles where possible.

If you need a new style or component, create it in your prototype first. If it works well, it can move into the design system later.

Find out how to prototype for:

- [web, using the NHS App prototype](/web/get-started/nhsapp-prototype/)
- [iOS, using Swift and SwiftUI](/ios/prototyping/)

There is no Android prototyping guidance yet. Talk to the design system team if you need help.

Share your progress with other teams, for example in Slack, huddles or office hours.

### 2. Record what you've learned

[Write a design history post](/community/design-history/) describing what you did, why you did it and what you found out.

[Share your findings](/community/share-findings/) with other teams. Remove any personal or sensitive information before you share research on GitHub.

### 3. Propose it to the design system team

[Propose a component or pattern](/community/propose-components-or-patterns/) on GitHub. Say why you need it, what it's for and when you need it by. Link to your design history post and prototype.

The design system team will decide with you whether it should:

- stay as a team-specific solution for now
- become a variant of an existing component
- become a new component

They will also check whether it's needed on iOS, Android and web.

## Design system

### 4. Plan and prioritise

The design system team creates a GitHub issue for the build work and link it to the original proposal. You can follow its progress on the [NHS App design system backlog](https://github.com/orgs/nhsuk/projects/8).

They agree with you who will build it and when. This depends on how urgently your team needs it and how much capacity the design system team has.

- **The design system team has capacity:** they build it, prioritised around when you need it.
- **Not urgent, and the design system team does not have capacity right now:** they add it to their roadmap and plan it in with you.
- **Urgent, and the design system team does not have capacity:** your team builds it and the design system team reviews it.

### 5. Build and document it

Whoever is building it writes the code and the usage guidance for the design system website. Both go into pull requests linked to the issue. Find out how to [propose a content change to this website](/community/propose-change/).

[Check accessibility](/accessibility/) as you go, including text resizing, screen readers and dark mode.

### 6. Review and release

The design system team reviews the pull requests, merges them and releases the update for all teams.

They tell teams about the release in Slack and in the version history for [web](/web/version-history/) and [iOS](/ios/version-history/). If your team built a draft version, switch to the released component.

## Get help

- [Community](/community/)
- [Help and feedback](/community/help-and-feedback/)
- [Native design and research office hours](https://nhsd-confluence.digital.nhs.uk/spaces/NO/pages/1555603192/Native+Design+and+Research+Office+Hours+Calendar)
