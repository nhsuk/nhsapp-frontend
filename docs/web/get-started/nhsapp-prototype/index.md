---
layout: layouts/docs.njk
title: NHS Prototype kit
order: 1
help: no
section: Web
subsection: Get started
theme: Prototyping
themeOrder: 1
sectionCaption: Prototyping
---

The NHS Prototype kit lets you create interactive prototypes that look like real NHS web pages. Use it to design and test prototypes of the existing web-based NHS App, or services integrated with it.

For the upcoming native NHS apps, see the prototyping guides for [iOS](/ios/prototyping/) and [Android](/android/prototyping/) instead.

You can also [read a blog about why prototyping in code is important](https://digital.nhs.uk/blog/design-matters/2025/why-we-are-reinvesting-in-the-nhs-prototype-kit).

## Get started

### Install required tools

To use the NHS Prototype kit for the NHS App, you'll need a few tools installed. If you already have them, you can skip ahead.

You need:

- [Node.js](https://nodejs.org/en/download) version 22 or higher
- an HTML text editor, such as [Visual Studio Code (VS Code)](https://code.visualstudio.com/download)

If you're not sure whether the tools are installed – or how to install them – follow the [NHS prototype kit setup guide](https://prototype-kit.service-manual.nhs.uk/install/) to get everything you need.

### Use the template on GitHub

Create your prototype from the NHS App template and store it as a repository in the GitHub NHS Digital organisation.

1. Request access to the GitHub NHS Digital organisation. Follow the [GitHub users guidance on SharePoint](https://nhs.sharepoint.com/:u:/r/sites/X26_EngineeringCOE/SitePages/GitHub-User---how-to-request-access.aspx?csf=1&web=1&e=T1oQKj) (use your `nhs.net` email to access this link).
2. Once you have access, log in to GitHub using your `nhs.net` email.
3. Go to the [NHS App template](https://github.com/NHSDigital/nhsuk-prototype-kit-app) and select **Use this template**, then **Create a new repository**.
4. Choose the [GitHub NHS Digital organisation](https://github.com/NHSDigital) as the owner.
5. Name your prototype to avoid confusion with production services. Use the format `nhsapp-prototype-[project-name]`, such as `nhsapp-prototype-prescriptions`.
6. Select **Internal** and **Create repository**.

For help using GitHub and GitHub Desktop, see the NHS prototype kit guidance on how to [store code online](https://prototype-kit.service-manual.nhs.uk/guides/github/).

## Learn how to prototype in code

To use the NHS App prototype, you’ll need some basic knowledge of HTML, like understanding tags and attributes and how to copy and paste code.

If you're new to HTML and CSS, you can get started with online tutorials from:

- [MDN Web Docs](https://developer.mozilla.org/)
- [Codecademy](https://www.codecademy.com/)
- [W3Schools online web tutorials](https://www.w3schools.com/html/default.asp)
- or other online tutorials

The [NHS prototype kit guides](https://prototype-kit.service-manual.nhs.uk/guides) provide step-by-step instructions – from creating a simple page to building complex user journeys.

We recommend following the [build a basic prototype tutorial](https://prototype-kit.service-manual.nhs.uk/guides/build-basic-prototype/) to familiarise yourself with prototyping.

### What’s in the template

The template includes pre-installed code specific to the app, such as:

- all the [components from the NHS design system](https://service-manual.nhs.uk/design-system/components) plus the [app-specific web components](https://design-system.nhsapp.service.nhs.uk/web/components/)
- examples of the home, messages and profile screens
- a way to test proxy mode
- mocked-up versions of the native header and footer

These are available within your copy of the prototype and can be edited or extended to meet the needs of your project.

## Publish prototypes online with Heroku

You can host your NHS App prototype using Heroku and connect it directly to your GitHub repository.

1. Go to [heroku.com](https://www.heroku.com/) and sign up for a free account using your `nhs.net` email.
2. See the [Access Heroku guidance (on SharePoint)](https://nhs.sharepoint.com/:u:/r/sites/X26_URPG/SitePages/tools/Heroku-cloud-platform.aspx?csf=1&web=1&e=geWbJC) to join the **nhs-heroku**.
3. Log in to [dashboard.heroku.com](https://dashboard.heroku.com).
4. Select **nhs-heroku > nhs-app > New > Create new app**, choose a name `nhsapp-prototype-[project-name]`, and select region **Europe**.
5. In the **Deploy** tab of your app, choose **GitHub** as your deployment method. You'll be prompted to log in to GitHub: make sure you use your `hscic.gov.uk` email address to do this.
6. Search and connect to your GitHub repo.
7. Choose a branch (usually `main`).
8. Enable **Automatic deploys** to publish changes every time you push to GitHub.
9. Select **Deploy Branch**.
10. In **Settings > Config Vars > Reveal Config Vars** you need to set a password - [see NHS prototype kit guidance for setting a password](https://prototype-kit.service-manual.nhs.uk/guides/publish-your-prototype-online/).
11. Select **Open app** to view your prototype.

## Support

For troubleshooting or support, you can ask the design Slack community at:

- [#prototype-kit](https://nhsdigitalcorporate.enterprise.slack.com/archives/C042J3MTJG2)
- [#help-with-heroku](https://nhsdigitalcorporate.enterprise.slack.com/archives/C089RQPDZ9V)
- [#nhsapp-design-system](https://nhsdigitalcorporate.enterprise.slack.com/archives/C06GY1LRP19)

## Help improve the prototype kit

We welcome feedback and suggestions to help improve the NHS Prototype kit.

If you have any ideas, feature requests, or issues to report, please [submit an issue on GitHub](https://github.com/nhsuk/nhsuk-prototype-kit-package/issues).
